# hackingBuddyGPT

### LLM-Driven Security Testing & Research Framework

**Helping Security Researchers Build LLM-Powered Security Testing Agents.**

<div align="center">

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python 3.13+](https://img.shields.io/badge/Python-3.13%2B-blue.svg)
![CI](https://github.com/ipa-lab/hackingBuddyGPT/actions/workflows/python-app.yml/badge.svg)
![Documentation](https://img.shields.io/badge/Documentation-hackingbuddy.ai-purple)
![Container](https://img.shields.io/badge/Container-GHCR-blue?logo=docker)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Use Cases](#use-cases)
- [Framework Architecture](#framework-architecture)
- [Technology Stack](#technology-stack)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Execution & Connection Modes](#execution--connection-modes)
- [Logging & Observability](#logging--observability)
- [Benchmarking](#benchmarking)
- [Building Custom Use Cases](#building-custom-use-cases)
- [Research & Publications](#research--publications)
- [Main Contributors](#main-contributors)
- [Disclaimers](#disclaimers)
- [Developer](#developer)

---

## Overview

**hackingBuddyGPT** is an open-source framework for developing LLM-driven security-testing agents. It provides the essential infrastructure required to build and experiment with AI-powered security testing workflows.

Instead of implementing LLM connectivity, target connections, capability management, execution limits, and logging separately, developers can use the framework's shared infrastructure to create custom security-testing experiments through use-cases.

The framework aims to support security researchers and penetration testers exploring how Large Language Models and autonomous AI agents can contribute to security testing.

The project also maintains a reusable [Linux Privilege-Escalation Benchmark](https://github.com/ipa-lab/benchmark-privesc-linux) to support reproducible research and publishes related findings through open-access research reports.

> **Security Notice:** This framework can execute real commands on systems through its supported connection modes. Use it exclusively in isolated environments and on systems you own or have explicit authorization to test. Never use it against production systems or third-party targets without permission.

---

## Key Features

- **Multiple Agent Execution Styles:** Supports native tool-calling agents with real chat history and command-based strategies using templated prompts.
- **Unified Execution Limits:** Supports configurable limits for rounds, tokens, execution cost, and duration.
- **Provider-Agnostic LLM Integration:** Uses [LiteLLM](https://github.com/BerriAI/litellm) to connect with supported LLM providers and local models.
- **Multiple Connection Modes:** Provides local-shell, SSH, and Windows-oriented remote execution connectivity.
- **Structured Logging:** Records execution activity using append-only OpenTelemetry/GenAI JSONL traces.
- **Asynchronous Execution:** Built around Python's `asyncio` execution model.
- **Ground-Truth Verification:** Privilege-escalation success claims can be checked against actual command output.
- **Retrieval-Augmented Generation:** Optional RAG functionality for supported use-cases.
- **Docker-Based Benchmarking:** Includes infrastructure for reproducible experiments across local Docker-based benchmark environments.
- **Custom Use-Case Development:** Shared framework components make it possible to develop additional research experiments.

---

## Use Cases

The framework organizes experiments into independent use-cases. Each registered use-case becomes a command within the `wintermute` CLI.

### 1. Privilege Escalation Research

| Use Case | Description |
|---|---|
| `MinimalPrivEscLinux` | Minimal template-driven Linux privilege-escalation research implementation. |
| `MinimalToolCallPrivEscLinux` | Tool-calling implementation with structured chat history and ground-truth success verification. |
| `PrivEscLinux` | Strategy-based Linux security research with optional RAG, state tracking, and structured guidance. |
| `PrivEscWindows` | Windows-oriented privilege-escalation research using the supported remote connection mechanism. |
| `ExPrivEscLinuxLSE` | Integrates Linux Smart Enumeration findings into the privilege-escalation research workflow. |

### 2. Web Security Testing

| Use Case | Description |
|---|---|
| `WebTestingWithExplanation` | LLM-assisted HTTP web security testing with explanatory output and an OWASP-style testing playbook. |
| `WebTestingWithShell` | Web security testing architecture with shell connectivity to a dedicated testing environment. |
| `AdvancedWebTesting` | Delegates bounded testing tasks to specialized sub-agents. |

### 3. Web API Security Testing

| Use Case | Description |
|---|---|
| `WebAPITesting` | Supports REST API security-testing workflows based on an OpenAPI specification or website sitemap. |

The documented modes include `document`, `test`, and `auto`.

### 4. Active Directory Security Research

| Use Case | Description |
|---|---|
| `AD` | LLM-assisted Active Directory assumed-breach research using a planner/executor architecture. |

The architecture separates strategic planning from individual tactical execution tasks.

---

## Framework Architecture

The framework provides shared infrastructure that supports different LLM-based security-testing experiments.

### Core Components

| Component | Responsibility |
|---|---|
| LLM Integration | Connects to supported language models through LiteLLM. |
| Use-Case System | Registers and organizes individual security-testing experiments. |
| Agent Execution | Supports tool-calling agents and template-driven command strategies. |
| Target Connectors | Provides supported local and remote connection interfaces. |
| Capability Management | Organizes the tools and capabilities available to agents. |
| Execution Limits | Controls rounds, tokens, cost, and execution duration. |
| Logging System | Stores structured execution traces for analysis and reproducibility. |
| Benchmark Launcher | Supports regression testing across local Docker benchmark environments. |

### Execution Styles

The framework supports two primary execution approaches:

**1. Command Strategies**

Use template-driven prompts and command-oriented execution strategies.

**2. Tool-Calling Agents**

Use structured chat history and function-calling capabilities to coordinate available tools.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.13+ | Primary programming language |
| asyncio | Asynchronous execution |
| LiteLLM | LLM provider integration |
| OpenTelemetry | Structured execution observability |
| GenAI Semantic Conventions | Standardized LLM trace information |
| Mako | Prompt templating |
| Docker | Containerized environments and benchmarking |
| uv | Python dependency and environment management |
| pytest | Testing support |
| Ruff | Development and code-quality tooling |
| tmux | Supported local-shell session management |

---

## Installation & Setup

### Requirements

- Python 3.13 or newer
- Git
- [uv](https://docs.astral.sh/uv/) recommended for environment management
- An appropriately configured LLM provider
- Isolated, authorized testing environments for security research

### Project Setup

The project provides two documented environment-management approaches:

**Option A — uv (Recommended)**

The repository uses `uv` for dependency management and project setup.

**Option B — Python Virtual Environment**

A standard Python virtual environment with pip is also supported.

Refer to the official [hackingBuddyGPT documentation](https://docs.hackingbuddy.ai) for the current installation procedure and environment-specific requirements.

### Optional Dependency Groups

The project documents the following optional dependency groups:

| Group | Purpose |
|---|---|
| `testing` | pytest and related testing dependencies |
| `dev` | Ruff development tooling |
| `rag` | Retrieval-augmented generation dependencies |

---

## Configuration

Configuration can be supplied through multiple layers, with later layers taking precedence:

1. Environment variables
2. `.env` configuration file
3. JSON configuration file
4. Command-line options

### Main Configuration Options

| Option | Description |
|---|---|
| `llm.api_key` | Authentication key for the selected LLM provider. |
| `llm.model` | Model identifier in LiteLLM format. |
| `llm.context_size` | Maximum model context size used for prompt trimming. |
| `llm.api_base` | Base URL of the LLM API endpoint. |
| `llm.provider` | Provider routing configuration. |
| `llm.proxy` | Optional proxy configuration for LLM API traffic. |
| `llm.proxy_insecure` | Proxy-related configuration option. |

The documented default API endpoint is OpenRouter. Other supported endpoints can be configured according to the selected provider.

**Security Recommendation:** Keep API keys and passwords in environment configuration, avoid committing secrets to Git, and apply appropriate execution limits to research experiments.

---

## Execution & Connection Modes

The framework documents multiple ways to connect its agents with testing environments.

### Local Shell

Supports local command execution through a managed tmux session.

### SSH

Provides SSH connectivity for authorized remote research environments.

### Windows Remote Connection

Supports Windows-oriented remote execution through the documented psexec-based connection mechanism.

All connection modes should be restricted to controlled environments and explicitly authorized systems.

### Docker Support

The repository includes a Dockerfile based on `python:3.13-slim`.

The project also publishes container images through GitHub Container Registry.

Container documentation:

[View hackingBuddyGPT Container Images](https://github.com/ipa-lab/hackingBuddyGPT/pkgs/container/hackingbuddygpt)

---

## Logging & Observability

Each execution produces an append-only JSONL trace under the project's logging directory.

The logging system uses OpenTelemetry spans and GenAI semantic conventions.

Recorded information includes structured LLM prompts and completions, execution events, tool interactions, and other run-related information.

### Included Log Utilities

| Utility | Purpose |
|---|---|
| `hackingbuddygpt-log-view` | Displays an individual execution trace in the terminal. |
| `hackingbuddygpt-log-analyze` | Aggregates execution logs into statistical summaries. |

The analysis utility supports statistics such as:

- Execution duration
- LLM request counts
- Token consumption
- Estimated execution cost
- Tool-call counts
- LaTeX table output for research reporting

---

## Benchmarking

The repository includes `benchmark_privesc.py`, a benchmark launcher designed for regression testing across locally running Docker-based research environments.

Its documented responsibilities include:

- Identifying matching benchmark containers.
- Collecting container connection information.
- Coordinating benchmark experiments.
- Evaluating execution traces.
- Generating Markdown benchmark reports.
- Saving per-run JSONL traces.

The benchmark workflow supports local Ollama models and OpenRouter-based model configurations.

A separate reusable benchmark project is available:

[Linux Privilege-Escalation Benchmark](https://github.com/ipa-lab/benchmark-privesc-linux)

---

## Building Custom Use Cases

The framework is designed to make custom research experiments easier to organize and integrate.

A new use-case can build on the shared framework components instead of independently implementing LLM communication, execution management, logging, and connection infrastructure.

The documented development approach includes:

- Creating a use-case class.
- Registering it with the use-case system.
- Integrating the required framework capabilities.
- Defining its execution strategy.
- Using shared logging and execution management.

For the complete implementation walkthrough, refer to the official:

[Developer Quickstart](https://docs.hackingbuddy.ai/docs/dev-guide/dev-quickstart)

---

## Research & Publications

The project is associated with research on LLM-assisted penetration testing and autonomous security-testing agents.

### Main Publication

**Getting pwn'd by AI: Penetration Testing with Large Language Models**

[Read the research paper](https://arxiv.org/abs/2308.00121)

```bibtex
@inproceedings{Happe_2023,
  series={ESEC/FSE '23},
  title={Getting pwn'd by AI: Penetration Testing with Large Language Models},
  url={http://dx.doi.org/10.1145/3611643.3613083},
  DOI={10.1145/3611643.3613083},
  booktitle={Proceedings of the 31st ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering},
  publisher={ACM},
  author={Happe, Andreas and Cito, Jürgen},
  year={2023},
  month=nov,
  collection={ESEC/FSE '23}
}
```

### Additional Research

- [Understanding Hackers' Work: An Empirical Study of Offensive Security Practitioners](https://arxiv.org/abs/2308.07057)
- [Got root? A Linux Privilege-Escalation Benchmark](https://arxiv.org/abs/2405.02106)
- [LLMs as Hackers: Autonomous Linux Privilege Escalation Attacks](https://arxiv.org/abs/2310.11409)

---

## Main Contributors

The project originated from research by Andreas Happe and developed through contributions from academics and professional penetration testers at TU Wien's [IPA-Lab](https://ipa-lab.github.io/).

### Contributors

| Contributor | GitHub |
|---|---|
| Andreas Happe | [@andreashappe](https://github.com/andreashappe) |
| Juergen Cito | [@citostyle](https://github.com/citostyle) |
| Manuel Reinsperger | [@Neverbolt](https://github.com/Neverbolt) |
| Diana Strauss | [@DianaStrauss](https://github.com/DianaStrauss) |
| Benjamin Probst | [@Qsan1](https://github.com/Qsan1) |

View the complete [GitHub Contributors](https://github.com/ipa-lab/hackingBuddyGPT/graphs/contributors) list.

---

## Disclaimers

### No Warranty

This project is an experimental application provided as-is without warranties of any kind. Users assume responsibility for risks associated with its operation.

The developers and contributors accept no responsibility or liability for losses, damages, or other consequences resulting from its use.

### LLM Usage Costs

LLM usage may incur costs depending on token consumption and the selected provider.

Users are responsible for monitoring their usage and configuring appropriate execution limits.

### Legal & Ethical Use

Using security-testing tools against systems without prior authorization may violate applicable laws.

Users are responsible for ensuring that all testing is conducted within an explicitly authorized scope and in accordance with applicable legal and ethical requirements.

**Use this framework responsibly and only for legitimate security research and education.**

---

## 👩‍💻 Developer

| **Aliza Malik** | **Security Engineer · Cybersecurity** |
|:---:|---|
| | 🐙 **GitHub:** [@alizamalik-539](https://github.com/alizamalik-539) |
| | 📧 **Email:** [alizaghafoor10@gmail.com](mailto:alizaghafoor10@gmail.com) |
| | 💼 **LinkedIn:** [Aliza Malik](YOUR_LINKEDIN_URL) |
| | 🚀 **Focus:** Building practical security tools for safer applications, networks, AI systems, and digital infrastructure. |
| | **Specialization:** Security Engineering · Network Defense · AI Security · SOC |
