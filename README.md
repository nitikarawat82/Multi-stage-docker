# 🐳 Multi-Stage Docker Build — Python Flask Application

## 📌 Introduction

Containerization is an important part of modern DevOps because it allows applications to run consistently across different environments.

In this project, I have containerized a simple **Python Flask application** using Docker and implemented a **Multi-Stage Docker Build**.

The main goal is to **reduce the final Docker image size** by separating the build environment from the production runtime environment and copying only the required dependencies and application files into the final image.

This approach helps create a **smaller, cleaner, and more efficient production container**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Containerize a Python Flask application using Docker
- Understand how Docker builds images
- Understand Docker build stages
- Implement a Multi-Stage Dockerfile
- Separate build-time and runtime dependencies
- Reduce unnecessary files from the final image
- Understand the `COPY --from` instruction
- Build and run the application inside a Docker container
- Compare Single-Stage and Multi-Stage Docker builds
- Understand Docker image layers and optimization

---

## 🚨 Problem Statement

In a traditional **Single-Stage Docker Build**, the same image is used for installing dependencies and running the application.

The workflow generally looks like this:

```text
┌─────────────────────────┐
│     Build Environment   │
│                         │
│  Dependencies           │
│  Build Tools            │
│  Application Code       │
│  Runtime                │
└────────────┬────────────┘
             │
             ▼
      Final Docker Image
```
This can result in unnecessary build dependencies and files being included in the final image.

### Problems with Single-Stage Builds

- Larger container images
- Unnecessary packages in the production image
- Increased attack surface
- More data to transfer during deployment
- Less efficient production containers
- Build and runtime environments are not separated


The Question:
How can we separate the build environment from the production runtime environment?

Solution

The solution is Docker Multi-Stage Builds.

## 💡 Solution — Multi-Stage Docker Build

A Multi-Stage Dockerfile allows us to use multiple FROM statements in a single Dockerfile. Each FROM instruction creates a separate build stage.

In this project, we use two stages:


```text
                    Docker Build
                       │
                       ▼
          ┌────────────────────────┐
          │     Builder Stage      │
          │                        │
          │  Install Dependencies  │
          │  Prepare Application   │
          └────────────┬───────────┘
                       │
                       │ COPY --from=builder
                       ▼
          ┌────────────────────────┐
          │   Production Stage     │
          │                        │
          │  Python Runtime        │
          │  Application Code      │
          │  Required Dependencies │
          └────────────┬───────────┘
                       │
                       ▼
                Final Docker Image
                       │
                       ▼
                Running Container

```
The Builder Stage prepares the application, while the Production Stage contains only the files required to run it.


##🐍 Step 1 — Create the Python Application

First, create an app directory:

```text

```




```text

```











