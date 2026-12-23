# Testing Java & Spring Boot Memory Limits on alwaysdata (Ubuntu)

This guide provides step-by-step instructions to verify that your JVM memory flags prevent Ubuntu/alwaysdata from killing your application (`SIGKILL`) on the **256 MB RAM** Free tier, and explains how to optimize **Spring Data JPA** and **Spring Security** to stay within budget.

---

## 1. Stress-Test JVM Limits via SSH (`MemoryEater.java`)

Use this standalone Java program on your alwaysdata Ubuntu server to confirm that your `-Xmx` limit triggers a clean `OutOfMemoryError` before the OS kills the process at 256 MB.

### Step A: Create and Compile the Program
Connect to your server via SSH and run:

```bash
mkdir -p ~/ram-test && cd ~/ram-test

cat << 'EOF' > MemoryEater.java
import java.util.ArrayList;
import java.util.List;

public class MemoryEater {
    public static void main(String[] args) throws InterruptedException {
        List<byte[]> memoryChunks = new ArrayList<>();
        int allocatedMB = 0;

        System.out.println("Starting memory allocation test...");
        System.out.println("Max JVM Heap (-Xmx): " + (Runtime.getRuntime().maxMemory() / (1024 * 1024)) + " MB");

        try {
            while (true) {
                // Allocate 10 MB of real data per second
                byte[] chunk = new byte[10 * 1024 * 1024];
                // Touch every page so the Linux kernel assigns physical RAM (RSS)
                for (int i = 0; i < chunk.length; i += 4096) {
                    chunk[i] = 1;
                }
                memoryChunks.add(chunk);
                allocatedMB += 10;

                long usedHeap = (Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory()) / (1024 * 1024);
                System.out.println("Allocated: " + allocatedMB + " MB | JVM Heap Used: " + usedHeap + " MB");

                Thread.sleep(1000);
            }
        } catch (OutOfMemoryError e) {
            System.out.println("SUCCESS: JVM -Xmx limit stopped allocation cleanly with OutOfMemoryError at ~" + allocatedMB + " MB!");
        }
    }
}
EOF

javac MemoryEater.java
```

### Step B: Run Verification Tests

1. **Test OS Hard Limit (Unrestricted JVM):**
   ```bash
   java MemoryEater
   ```
   * **Expected Result:** Around `180 MB` – `210 MB` of allocated arrays (256 MB total process RSS), Ubuntu terminates the process immediately with **`Killed`** (Exit code `137`).

2. **Test Capped JVM Limit (`-Xmx110m`):**
   ```bash
   java -Xms64m -Xmx110m -XX:MaxMetaspaceSize=64m -XX:ReservedCodeCacheSize=32m -Xss256k -XX:+UseSerialGC MemoryEater
   ```
   * **Expected Result:** Around `90 MB` – `100 MB`, the JVM catches the limit cleanly and prints `SUCCESS: JVM -Xmx limit stopped allocation cleanly...` without being killed by the OS.

### Step C: Cleanup
Remove the temporary directory afterward to preserve your 1 GB disk quota:
```bash
rm -rf ~/ram-test
```

---

## 2. Monitoring Live Spring Boot RAM Usage on Ubuntu

Open a second SSH session while your Spring Boot app is running and sending HTTP requests:

```bash
watch -n 1 "ps -o pid,rss,vsz,comm -C java"
```

* **`RSS` (Resident Set Size):** Actual physical RAM used in kilobytes (KB).
* **Safe Threshold:** Keep `RSS` strictly below **`262144` KB** (256 MB). Divide `RSS` by `1024` to get megabytes.

### Local Simulation (Linux / WSL2)
Before uploading your `.jar`, you can enforce an identical 256 MB kernel cap locally:

```bash
systemd-run --scope -p MemoryMax=256M --user java -Xms48m -Xmx90m -XX:MaxMetaspaceSize=76m -XX:ReservedCodeCacheSize=24m -Xss256k -XX:+UseSerialGC -jar target/your-app.jar
```

---

## 3. Automated JUnit 5 Memory & Context Test

Add this test to `src/test/java/...` to verify that your Spring Boot context initializes within a safe Heap budget:

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.ApplicationContext;

import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;

@SpringBootTest
class MemoryAndContextTest {

    @Autowired
    private ApplicationContext context;

    @Test
    void contextLoadsWithinMemoryBudget() {
        assertNotNull(context, "Spring ApplicationContext should load successfully");

        Runtime runtime = Runtime.getRuntime();
        runtime.gc();
        long usedMemoryMB = (runtime.totalMemory() - runtime.freeMemory()) / (1024 * 1024);

        System.out.println("Used Heap Memory after startup: " + usedMemoryMB + " MB");

        // Ensure Heap stays under 100 MB to leave room for Metaspace & Native memory
        assertTrue(usedMemoryMB < 100, "Heap memory exceeded safe threshold for 256MB container: " + usedMemoryMB + " MB");
    }
}
```

---

## 4. Making Spring Data JPA & Spring Security Fit in 256 MB

By default, Hibernate (JPA) and Spring Security consume **220 MB – 320 MB** of total RAM. Apply both configurations below to make them fit under 256 MB.

### A. `application.properties` Optimizations

```properties
# --- SPRING BOOT CORE ---
# Defer bean creation until first request (major startup RAM reduction)
spring.main.lazy-initialization=true
# Disable JMX monitoring (~10-15 MB saved)
spring.jmx.enabled=false

# --- TOMCAT SERVER ---
server.tomcat.threads.max=8
server.tomcat.threads.min-spare=1
server.tomcat.accept-count=10

# --- HIBERNATE / JPA ---
# Prevent holding DB sessions open across web requests
spring.jpa.open-in-view=false
# Disable caches and shrink query plan cache
spring.jpa.properties.hibernate.cache.use_second_level_cache=false
spring.jpa.properties.hibernate.cache.use_query_cache=false
spring.jpa.properties.hibernate.query.plan_cache_max_size=16
spring.jpa.properties.hibernate.query.plan_parameter_metadata_max_size=16

# --- HIKARICP CONNECTION POOL ---
spring.datasource.hikari.maximum-pool-size=2
spring.datasource.hikari.minimum-idle=1
```

### B. Adjusted alwaysdata Startup Command (JPA + Security)
Because JPA and Security generate extra proxy classes, shift slightly more memory from Heap (`-Xmx`) to Metaspace (`-XX:MaxMetaspaceSize`):

```bash
java -Xms48m -Xmx90m -XX:MaxMetaspaceSize=76m -XX:ReservedCodeCacheSize=24m -Xss256k -XX:+UseSerialGC -jar /home/[your-account]/www/your-app.jar --server.address=:: --server.port=$PORT
```

> **Tip:** If Hibernate still causes `SIGKILL` under load, replace `spring-boot-starter-data-jpa` with **`spring-boot-starter-data-jdbc`** to save **40–60 MB** of RAM immediately.
