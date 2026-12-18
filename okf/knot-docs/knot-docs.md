---
description: Getting started and working with knot for the management of cloud based development environments.
generated:
    by: knot-website/okf.py
resource: https://getknot.dev/docs/
sources:
    - resource: https://getknot.dev/docs/
status: stable
tags:
    - spaces
    - templates
    - configuration
    - deployment
title: Documentation
type: Overview
---
# Documentation

Knot is a lightweight, single-binary tool that simplifies managing development environments. Whether you need a single local setup or a globally distributed cluster, knot provides consistent, on-demand environments for your team.

## The Problem knot Solves

Development teams face common challenges:

- Developers waste time configuring local environments
- "Works on my machine" issues slow down collaboration
- Remote teams experience high latency to centralized resources
- QA teams need quick, self-contained test environments
- Onboarding new developers takes days instead of minutes

Knot solves these by providing instant, consistent environments that can run anywhere.

---

## Deployment Options

knot offers flexible deployment options to match your infrastructure needs:

### Local Containers (Recommended)
- **Single Server**: Quick setup on one machine with Docker, Podman, or Apple Containers
- **Multi-Server**: Scale across multiple servers with automatic node selection—no Nomad required
- **No orchestrator needed**: Just your container runtime and knot

### Nomad Integration
- **Enterprise Scale**: Leverage existing Nomad infrastructure
- **Advanced Features**: CSI storage, ingress controllers, job constraints

### Leaf Mode
- **Hybrid Setup**: Local development with centralized template management
- **Bandwidth Optimized**: Run containers locally, sync metadata only

Choose your path: [Local Containers](quick-start/local-containers.md) | [Nomad](quick-start/nomad.md) | [Quick Start](quick-start.md)

---

## How It Works

Environments are defined using templates that specify everything needed: container images, storage, resources, and features. Users create spaces from templates with a single click. Each space is self-contained, persistent, and accessible via web terminal, SSH, or IDE integrations.

knot runs spaces on Docker, Podman, or Apple Containers, or as KVM virtual machines—either as a single server or scaling across multiple servers with a leaderless architecture for high availability. For enterprise deployments, integrate with Nomad clusters.

## Key Benefits

- **Local Container Orchestration**:
  Deploy across multiple servers using Docker, Podman, or Apple Containers with automatic load balancing and node selection. No Nomad or other orchestrator required.

- **Distributed Architecture**:
  Knot supports a leaderless distributed cluster, allowing servers to be placed closer to developers. This reduces network latency while maintaining centralized management of templates and users. It's an ideal solution for globally distributed development teams.

- **Local and Cluster Modes**:
  In addition to cluster mode, Knot supports a hybrid setup where a local instance connects to a cluster member using a personal token. This allows templates to be managed centrally while running environments locally for maximum performance.

- **Versatility Across Teams**:
  While originally designed for developers, Knot has become a valuable tool for quality assurance teams. Its ability to quickly spawn and destroy test environments enables efficient testing workflows, including destructive testing without risk to production systems.

## Core Features

- Unified management for users and environments
- Flexible tunneling options:
  - From a cloud environment to a local machine
  - From a local machine to a cloud environment
  - From the public web to a cloud or local environment
- SSH support for seamless integration with tools like VSCode
- Local-like experience for cloud environments
- Self-hosted for full control over data and infrastructure
- Role-based access control (RBAC) with permissions and groups
- Web-based terminal for easy access
- Spaces as containers on Docker, Podman, Apple Containers or Nomad, or as KVM virtual machines
- Runs on a single machine or scales across multiple servers, with no orchestrator needed for local containers
- Replicated [file storage](file-storage.md) with sharing and sync 
- Data stored in BadgerDB, MySQL / MariaDB, PostgreSQL or Redis / Valkey
- [Scripting](scripting.md), an [MCP server](ai/mcp.md) and an [AI assistant](ai/ai-assistant.md) for automating the platform
- Open-source under the Apache 2.0 License

## What's Next

- [Quick Start](quick-start.md)
- [Reference](../knot-reference/knot-reference.md) — CLI, architecture, scripting libraries, events, API tokens, and glossary
