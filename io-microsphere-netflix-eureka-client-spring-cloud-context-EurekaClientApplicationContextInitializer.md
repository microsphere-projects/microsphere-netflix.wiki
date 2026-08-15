# EurekaClientApplicationContextInitializer

**Type:** `Class` | **Module:** `microsphere-netflix-eureka-client-spring-cloud` | **Package:** `io.microsphere.netflix.eureka.client.spring.cloud.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-netflix-eureka-client-spring-cloud/src/main/java/io/microsphere/netflix/eureka/client/spring/cloud/context/EurekaClientApplicationContextInitializer.java`](https://github.com/microsphere-projects/microsphere-netflix/blob/main/microsphere-netflix-eureka-client-spring-cloud/src/main/java/io/microsphere/netflix/eureka/client/spring/cloud/context/EurekaClientApplicationContextInitializer.java)

## Overview

`ConfigurableApplicationContextInitializer` for `EurekaClient`

### Declaration

```java
public class EurekaClientApplicationContextInitializer extends ConfigurableApplicationContextInitializer
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.0-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-netflix-eureka-client-spring-cloud</artifactId>
    <version>${microsphere-netflix.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-netflix-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-netflix#getting-started) guide.

### Import

```java
import io.microsphere.netflix.eureka.client.spring.cloud.context.EurekaClientApplicationContextInitializer;
```

## See Also

- `ConfigurableApplicationContextInitializer`
- `AbstractDiscoveryClientOptionalArgsBeanPostProcessor`
- `EurekaClient`

---

*This documentation was auto-generated from the source code of [microsphere-netflix](https://github.com/microsphere-projects/microsphere-netflix).*
