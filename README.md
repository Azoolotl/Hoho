# Hoho

Java 21 project configured to compile source code and package it as a JAR with Gradle.

## Project layout

Put Java source files in `src/main/java/` and runtime resources in `src/main/resources/`.

## Build locally

Requirements:
- JDK 21
- Gradle 8.10.2 or newer

Run:

```bash
gradle clean build
```

The compiled JAR is written to:

```
build/libs/Hoho-1.0.0.jar
```

A sources JAR is also generated at `build/libs/Hoho-1.0.0-sources.jar`.

## GitHub Actions

Every push and pull request runs the build workflow. You can also start it manually from the **Actions** tab using **Build JAR**.

After a successful run, open the workflow run and download the **Hoho-JAR** artifact.

> This repository started empty. The build configuration is ready, but the JAR will not contain project classes until Java source files are added under `src/main/java/`.
