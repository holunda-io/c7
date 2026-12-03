# C7 Process Test Coverage

This Camunda Platform 7 and Platform 8 community extension **visualises** test process **paths** and **checks** your process model **coverage** ratio. Running  typical JUnit tests now leaves **html** files in your build output. Just open one and check yourself what your test did:

![Coverage report](../../assets/img/testing/process-test-coverage/flowcov_coverage_report.png)

## Highlights

* **Visually verify** the paths covered by individual tests **methods** and whole test **classes**
* Visually check gateway **expressions** and transaction borders (**save points**) used by your process
* Calculate and **verify** the nodes (_and_ sequence flow) **coverage** ratio reached by tests methods and classes.

## Just use it

* Integrates with all versions of Camunda Platform 7 starting with 7.20.0 and upwards as well as Camunda Platform 8
* Is continuously checked against the latest Camunda Platform 7 releases (check out our compatibility CI/CD pipeline)
* Requires Java 21 or newer starting with C7 version 2026.12.1.
* Supports **JUnit 4.13.1+** (4.11 does not work) or **JUnit 5** for Camunda 7
* Supports **JUnit 5** for Camunda 8 (uses Zeebe Process Test)
* Can be used inside Spring Tests

> [!IMPORTANT]
> Starting with C7 version 2026.12.1, Java 21 or newer is required. Upgrade your build JDK and test runtime before updating.
> For Java versions prior to 17, use the legacy standalone version 2.x (latest 2.8.0).

## Documentation

If you are interested in further documentation, please check our [Documentation Page](https://camunda-community-hub.github.io/camunda-process-test-coverage/snapshot/index.html)

## Installation

Add a **Maven test dependency** to your project <a href="https://maven-badges.herokuapp.com/maven-central/org.camunda.community.process_test_coverage/camunda-process-test-coverage-bom"><img src="https://maven-badges.herokuapp.com/maven-central/org.camunda.community.process_test_coverage/camunda-process-test-coverage-bom/badge.svg" align="right" /></a>

### JUnit5 (Platform 7)

```xml
<dependency>
  <groupId>org.camunda.community.process_test_coverage</groupId>
  <artifactId>camunda-process-test-coverage-junit5-platform-7</artifactId>
  <!-- <artifactId>camunda-process-test-coverage-junit5-platform-8</artifactId> -->
  <version>${camunda-process-test-coverage.version}</version>
  <scope>test</scope>
</dependency>
```

## Configuration

For JUnit 5 on Platform 7, no `camunda.cfg.xml` is needed for the default in-memory engine.
For custom XML configuration, use a subclass of **ProcessEngineConfigurationImpl**, such as **StandaloneInMemProcessEngineConfiguration**:

```xml
<bean id="processEngineConfiguration"
   class="org.camunda.bpm.engine.impl.cfg.StandaloneInMemProcessEngineConfiguration">
   ...
</bean>
```

Use the **ProcessEngineCoverageExtension** as your process engine JUnit extension (available for Platform 7 and Platform 8)

Either use `@ExtendWith`

Java
```java
@ExtendWith(ProcessEngineCoverageExtension.class)
public class MyProcessTest {}
```

Kotlin
```kotlin
@ExtendWith(ProcessEngineCoverageExtension::class)
class MyProcessTest
```
or `@RegisterExtension`

If you register the extension on a non-static field, no class coverage and therefore no report will be generated. This is due to the fact, that an instance of the extension will be created per test method.

The extension provides a Builder for programmatic creation, which takes either a path to a configuration resource or a process engine configuration.
With no arguments, it loads `camunda.cfg.xml` if present. Otherwise, it creates an isolated in-memory H2 engine with automatic schema creation,
the job executor disabled, and a history time to live of one day (`P1D`). Add H2 as a test dependency when using the in-memory engine.
A missing custom configuration resource still causes an error.

The process engine configuration will to be configured for test coverage.

If you use Java:
```java
@RegisterExtension
static ProcessEngineCoverageExtension extension = ProcessEngineCoverageExtension
        .builder().assertClassCoverageAtLeast(0.9).build();
```

If you prefer Kotlin:
```kotlin
companion object {
    @JvmField
    @RegisterExtension
    var extension: ProcessEngineCoverageExtension = ProcessEngineCoverageExtension
            .builder(StandaloneInMemProcessEngineConfiguration())
            .assertClassCoverageAtLeast(1.0).build()
}
```

## Quick Start

If you just want to start using the library, please consult our [Getting Started](../../getting-started/c7-process-test-coverage.md) guide.

## User Guide

The user guide consists of several sections.

## Configuration

* [Configure report directory](configuration.md)

## Plugins

* [Sonarqube plugin](sonarqube.md)

## Running the tests

Running your JUnit tests now leaves **html** files for individual test methods as well as whole test classes in your project's `target/process-test-coverage` folder. Just open one, check yourself - and have fun with your process tests! :smile:

