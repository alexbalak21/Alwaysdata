# Deploying Spring Boot on alwaysdata (Free Tier - 256 MB RAM)

This guide explains how to configure and deploy a **Spring Boot** application (`.jar`) on an **alwaysdata** hosting plan with limited resources (**256 MB RAM** and **0.25 CPU**).

---

## 1. Prerequisites on alwaysdata

### A. Java Version
1. Log in to your alwaysdata administration panel.
2. Go to **Environment > Java**.
3. Select the LTS version matching your project (e.g., Java 17 or Java 21).

### B. Uploading the Application
1. Build your project locally to generate the executable `.jar` file:
   ```bash
   # Using Maven
   mvn clean package -DskipTests

   # Using Gradle
   ./gradlew bootJar
   ```
2. Upload the generated `.jar` file to your alwaysdata storage (via SFTP, SSH, or Git), for example to `/home/[your-account]/www/app.jar`.

---

## 2. Spring Boot Configuration (RAM Optimization)

With a strict **256 MB RAM** limit, reducing Spring Boot's memory footprint before deployment is essential.

Add the following properties to your `src/main/resources/application.properties` (or `application-prod.properties`) file:

```properties
# Reduce the embedded Tomcat server thread count (defaults to 200)
server.tomcat.threads.max=10
server.tomcat.threads.min-spare=2

# Reduce the database connection pool size (if using Spring Data JPA / HikariCP)
spring.datasource.hikari.maximum-pool-size=3
spring.datasource.hikari.minimum-idle=1

# Optional: Enable global lazy initialization to reduce startup memory spikes (trades off slightly slower first requests)
# spring.main.lazy-initialization=true
```

> **Database Note:** If you are using an alwaysdata MariaDB or PostgreSQL database, replace `localhost` with the exact host provided in your admin panel (e.g., `mysql-[account].alwaysdata.net` or `postgresql-[account].alwaysdata.net`).

---

## 3. Site Configuration on alwaysdata

1. In the administration panel, go to **Web > Sites**.
2. Click **Add a site** (or edit your existing default site).
3. Configure the following settings:
   * **Addresses:** Your domain (e.g., `[your-account].alwaysdata.net`).
   * **Type:** Select **User Program**.
     *(Do not use the "Java" type, which is strictly reserved for `.war` files deployed on an external Tomcat server).*

### Startup Command (JVM Capped Under 256 MB)
In the **Command** field, enter the following line, adjusting the path to match your `.jar` location:

```bash
java -Xms64m -Xmx110m -XX:MaxMetaspaceSize=64m -XX:ReservedCodeCacheSize=32m -Xss256k -XX:+UseSerialGC -jar /home/[your-account]/www/your-application.jar --server.address=:: --server.port=\$PORT
```

#### Breakdown of JVM & Spring Options:

| Option | Purpose |
| :--- | :--- |
| `-Xms64m -Xmx110m` | Caps the *Heap* memory (Java objects) at 110 MB to leave enough headroom for native JVM memory. |
| `-XX:MaxMetaspaceSize=64m` | Limits memory allocated for class loading (unlimited by default). |
| `-XX:ReservedCodeCacheSize=32m` | Shrinks the JIT compiler code cache (defaults to 240 MB on modern Java versions). |
| `-Xss256k` | Reduces the stack size per thread from 1 MB down to 256 KB. |
| `-XX:+UseSerialGC` | Enables the lowest-memory *Garbage Collector*, ideal for single-core / 0.25 CPU environments. |
| `--server.address=::` | Forces Spring Boot to listen on IPv6 (required by alwaysdata's reverse proxy). |
| `--server.port=$PORT` | Binds the application to the dynamic port automatically assigned by alwaysdata. |

---

## 4. Common Troubleshooting

* **502 Bad Gateway / Process Killed (`SIGKILL`):** Total memory usage (Heap + Metaspace + native memory) exceeded the 256 MB limit. Try lowering `-Xmx110m` to `-Xmx96m`, enabling `spring.main.lazy-initialization=true`, or removing heavy dependencies (such as Hibernate or Spring Security) if not strictly needed.
* **Checking Logs:** Standard output (`System.out` / Spring Boot logs) can be viewed via SSH or directly in your admin panel under **Web > Sites > [Your Site] > Logs** (or inside `/home/[your-account]/admin/logs/`).
