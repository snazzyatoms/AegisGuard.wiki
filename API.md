# 💻 Developer API

AegisGuard exposes a robust API that allows developers to integrate land protection, plots, and zones directly into their own plugins.

---

## 🔧 Dependency Setup

Add **AegisGuard** to your project.  
Use `provided` (Maven) or `compileOnly` (Gradle), as the plugin is already loaded by the server.

---

### 🟦 Maven (pom.xml)

```xml
<dependency>
    <groupId>com.aegisguard</groupId>
    <artifactId>AegisGuard</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>



***

***

***
🟩 Gradle (Kotlin DSL)
repositories {
    mavenLocal() // Or your specific repo URL
}

dependencies {
    compileOnly("com.aegisguard:AegisGuard:1.1.0")
}
