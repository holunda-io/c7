
# C7 - holunda.io extensions

> One-stop monorepo for all holunda libraries in Camunda 7 context.

[![Build Status](https://github.com/holunda-io/c7/workflows/Development%20branches/badge.svg)](https://github.com/holunda-io/c7/actions)
[![sponsored](https://img.shields.io/badge/sponsoredBy-Holisticon-RED.svg)](https://holisticon.de/)
[![Maven Central Version](https://img.shields.io/maven-central/v/io.holunda.c7._/c7-root)](https://central.sonatype.com/artifact/io.holunda.c7._/c7-root)
![Compatible with: Camunda Platform 7](https://img.shields.io/badge/Compatible%20with-Camunda%20Platform%207-26d07c)
[![codecov](https://codecov.io/gh/holunda-io/c7/branch/develop/graph/badge.svg?token=imlMg9vhLZ)](https://codecov.io/gh/holunda-io/c7)
[![Codacy Badge](https://app.codacy.com/project/badge/Grade/8f4d11e919354d9eaa9be3be7b1a4232)](https://app.codacy.com/gh/holunda-io/c7/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
[![Codacy Badge](https://app.codacy.com/project/badge/Coverage/8f4d11e919354d9eaa9be3be7b1a4232)](https://app.codacy.com/gh/holunda-io/c7/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_coverage)

## What is it?

In the past decade we developed a lot of libraries and extensions for Camunda 7 process engine. In doing so we improved the overall
usability of the engine as a **developer**, **tester** or as an **operator** of the process application. This mono-repo now contains all these libraries
and is the new source for all those libraries. The old repositories are already archived or will be archived soon and the entire development
will be continued from this repository. We will support these libraries further but will release them using a single version from this 
repository.

## Java requirements

Starting with version **2026.12.1**, all C7 libraries require **Java 21 or newer** to build and run.
Java 17 applications must upgrade their build JDK and runtime before updating to this version.
The Java and Kotlin bytecode targets are Java 21.

To build the project, select JDK 21 (see `.java-version`), set `JAVA_HOME` accordingly, and use the Maven wrapper:

```sh
./mvnw clean install
```

## Where are the docs?

Looking for documentation, please check the following website: [http://www.holunda.io/c7/snapshot/](http://www.holunda.io/c7/snapshot/) for the latest documentation. We don't believe on short README files, but rather rely on comprehensive detailed user guide.

## Modules

### Support

Includes libraries built as improvements to Camunda 7 engine itself.

- camunda-bpm-correlate: [![incubating](https://img.shields.io/badge/lifecycle-INCUBATING-orange.svg)](https://github.com/holisticon#open-source-lifecycle)
- camunda-bpm-data [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- camunda-bpm-spring-boot-deployment [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- c7-custom-batch [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)

### Operations

Includes extensions used for improved operations of Camunda 7.

- camunda-api [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- c7-commons-immutables [![incubating](https://img.shields.io/badge/lifecycle-INCUBATING-orange.svg)](https://github.com/holisticon#open-source-lifecycle)
- camunda-platform-7-autologin [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- camunda-admin-process-registry [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- c7-rest-client-spring-boot [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- [c7-rest-clock-util](docs/getting-started/c7-rest-clock-util.md): JAX-RS endpoints for controlling the Camunda engine clock.

### Testing

Includes features for testing.

- camunda-bpm-jgiven [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- c7-mockito [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
- c7-process-test-coverage [![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)


## Built for Camunda CE and Camunda EE

Currently, the libs are built using camunda-ce artifacts, but after October 2025, at the EOL of Camunda CE we will switch
to Camunda EE. From then on, as we rely on the camunda-ee artifacts, that's why we have the `camunda-bpm-ee` repository 
defined in the root pom.xml. When building with `mvn` you will have to provide your camunda credentials.

This can be done via `.m2/settings.xml` or a local `.mvn/settings.xml` file, in which case you have to run the maven
build with the `-s .mvn/settings.xml` option.


## License

[![Apache License 2](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

This library is developed under Apache 2.0 License.

