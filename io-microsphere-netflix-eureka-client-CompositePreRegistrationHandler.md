# CompositePreRegistrationHandler

**Type:** `Class` | **Module:** `microsphere-netflix-eureka-client-core` | **Package:** `io.microsphere.netflix.eureka.client` | **Since:** `1.0.0`

> **Source:** [`microsphere-netflix-eureka-client-core/src/main/java/io/microsphere/netflix/eureka/client/CompositePreRegistrationHandler.java`](https://github.com/microsphere-projects/microsphere-netflix/blob/main/microsphere-netflix-eureka-client-core/src/main/java/io/microsphere/netflix/eureka/client/CompositePreRegistrationHandler.java)

## Overview

The Composite class of `PreRegistrationHandler`, the element of which can implement `Prioritized`.

### Declaration

```java
public class CompositePreRegistrationHandler implements PreRegistrationHandler
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.0-SNAPSHOT`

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
    <artifactId>microsphere-netflix-eureka-client-core</artifactId>
    <version>${microsphere-netflix.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-netflix-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-netflix#getting-started) guide.

### Import

```java
import io.microsphere.netflix.eureka.client.CompositePreRegistrationHandler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `add` | Add the specified `PreRegistrationHandler` element |
| `beforeRegistration` |  |
| `getPreRegistrationHandlers` | Return all `PreRegistrationHandler` elements |

### Method Details

#### `add`

```java
public CompositePreRegistrationHandler add(PreRegistrationHandler preRegistrationHandler)
```

Add the specified `PreRegistrationHandler` element

## See Also

- `PreRegistrationHandler`
- `DiscoveryClient`
- `Prioritized`

---

*This documentation was auto-generated from the source code of [microsphere-netflix](https://github.com/microsphere-projects/microsphere-netflix).*
