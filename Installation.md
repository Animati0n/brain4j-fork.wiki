## Installing Brain4J

This guide will walk you through installing Brain4J in your Java project.

### 📦 Requirements

Before installing Brain4J, make sure you have:

- **Java 21+** installed on your system.
- **Gradle** or **Maven** for dependency management.

### ⚙️ Installation Methods

### 1️⃣ **Using Gradle**

Add the following to your `build.gradle` file:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.xEcho1337:brain4j:latest-version'
}
```

### 2️⃣ **Using Maven**

Add this to your pom.xml:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.xEcho1337</groupId>
        <artifactId>brain4j</artifactId>
        <version>latest-version</version>
    </dependency>
</dependencies>
```

Replace latest-version with the most recent release (2.5.3-pre3 as of 09/02/25)

### 📚 Next Steps

- Learn the Basics: Follow the [Getting Started Guide](https://github.com/xEcho1337/brain4j/wiki/Getting-Started).
- Explore Features: Check out [Advanced Usage](https://github.com/xEcho1337/brain4j/wiki/Advanced-Usage).