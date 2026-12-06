# LionEagle Private AI Helpdesk & Server Setup

A local, self-hosted IT helpdesk assistant built for **LionEagle Managed Services**, running on an Ubuntu virtual machine inside Oracle VirtualBox with Docker, **Ollama** (`phi4-mini`), and **n8n**.

## Overview

This project sets up a private, locally hosted IT helpdesk workflow that routes incoming support queries and operational requests without relying on external cloud AI APIs.

- **Server Environment:** Ubuntu Linux running inside Oracle VirtualBox with Docker containers.
- **Local LLM:** Ollama running `phi4-mini` for local inference.
- **Workflow Automation:** n8n workflow (`Lion Eagle n8n workflow.json`) orchestrating request handling and routing.
- **Routing Logic:** JavaScript router handling:
  - **SOP-001:** Windows 11 reimaging procedures
  - **SOP-002:** Client data backup procedures
  - **Concept Definitions:** Direct answers for explicit terms (such as defining *"Windows"* as *"a proprietary operating system developed by Microsoft that manages computer hardware and lets users run software, store files, and browse the internet through a visual interface."*)

## Repository Contents

- `Lion Eagle n8n workflow.json` — Exported n8n helpdesk workflow and JavaScript routing logic.
- `docker-compose.yml` — Docker service definitions for the local AI server stack.
- `.gitignore` — Excludes sensitive files, local environment configs, and large disk/image artifacts.
- `README.md` — Project documentation and setup notes.

## Setup & Usage

1. **Start the VirtualBox VM & Docker Services**
   Ensure your Ubuntu VM is running and bring up the Docker stack (such as n8n and Ollama with `phi4-mini`).

2. **Import the n8n Workflow**
   Open n8n and import `Lion Eagle n8n workflow.json` into your workspace.

3. **Test Routing & Queries**
   Send test prompts to verify routing across Windows 11 reimaging (`SOP-001`), data backups (`SOP-002`), and direct concept definitions like `"what is windows"`.