# Project Nightingale – AI Launch Command Center

## Overview

Project Nightingale is a multi-agent, voice-enabled AI assistant built using ElevenLabs Conversational AI.

It acts as a centralized launch command center, helping stakeholders retrieve information about engineering readiness, go-to-market execution, and executive reporting through natural voice conversations.

Follow the instructions below to download the project, configure it in ElevenLabs, and run the AI assistant.

---

## Prerequisites

Before getting started, make sure you have:

- A GitHub account.
- An ElevenLabs account: https://elevenlabs.io/
- Node.js and npm installed (for the ElevenLabs CLI workflow).
- Access to the project repository.

## Step 1: Download the Project from GitHub

1. Open the Project Nightingale GitHub repository.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to a folder on your computer.
5. Open the extracted project folder.

Alternatively, clone the repository using Git:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the repository URL.

## Step 2: Install the ElevenLabs CLI

ElevenLabs provides a Command Line Interface (CLI) to create, manage, and synchronize conversational AI agents.

Open your terminal and run:

```bash
npm install -g @elevenlabs/cli
```

Verify the installation:

```bash
elevenlabs --version
```

Official documentation: https://elevenlabs.io/docs/eleven-agents/operate/cli

## Step 3: Connect Your ElevenLabs Account

Authenticate the CLI with your ElevenLabs account:

```bash
elevenlabs auth login
```

Follow the authentication instructions in your browser.

Once authenticated, the CLI can communicate with your ElevenLabs account.

## Step 4: Import the Project Configuration

Navigate to the extracted Project Nightingale folder in your terminal:

```bash
cd path/to/project-nightingale
```

If the repository contains an ElevenLabs Agents-as-Code project structure (`agents.json`, `tools.json`, and the associated configuration folders), synchronize the project with ElevenLabs using:

```bash
elevenlabs agents push
```

To preview the changes before uploading:

```bash
elevenlabs agents push --dry-run
```

**Important:** The repository must contain a valid ElevenLabs Agents-as-Code configuration for this command to work. A standalone JSON configuration or architecture document is not automatically an importable agent project.

## Step 5: Configure the AI Agents

Once the configurations are available in ElevenLabs, review the agent settings and ensure the required models, voices, prompts, tools, and knowledge sources are configured.

Project Nightingale consists of four specialized agents:

1. **Greeter Agent** – Understands the user's query and routes it to the appropriate specialist.
2. **Technical Readiness Specialist** – Handles engineering progress, QA status, bugs, architecture, and deployment readiness.
3. **GTM & Marketing Specialist** – Handles marketing campaigns, sales enablement, and go-to-market strategy.
4. **Executive Briefing Specialist** – Provides launch summaries, milestones, risks, dependencies, and executive updates.

The current intended model configuration is:

- Voice AI: ElevenLabs
- Conversational LLM: DeepSeek V4.1 Flash
- Analysis LLM: Gemini 2.5 Flash
- Knowledge Retrieval: RAG

Model availability and configuration should be verified in your ElevenLabs account.

## Step 6: Run and Test Project Nightingale

1. Open the ElevenLabs dashboard.
2. Navigate to Conversational AI / Agents.
3. Open the Project Nightingale agent or workflow.
4. Review the configuration and confirm that all required agents and connections are available.
5. Use the dashboard's testing interface to start a conversation.
6. Allow microphone access if prompted.
7. Ask questions relating to engineering readiness, marketing execution, or overall launch status.

### Sample Questions

- What is the current engineering readiness status?
- Are there any critical bugs blocking the launch?
- What are the outstanding dependencies?
- What is the current go-to-market strategy?
- Can you provide an executive summary of launch readiness?

---

## Expected Workflow

User Voice Query → Greeter Agent → Intent Classification → Specialist Agent → Contextual Voice Response

## Troubleshooting

- **Authentication issues:** Run `elevenlabs auth status` and verify your account connection.
- **Configuration errors:** Verify that the project contains the required agent registry and configuration files.
- **Missing models:** Check model availability and update the configuration to a supported model.
- **Agent execution issues:** Verify that all required tools, knowledge bases, and agent connections are configured.

## Project Status

Project Nightingale demonstrates a multi-agent conversational AI architecture for product launch management. The repository provides the project configuration and setup instructions required to bring the assistant into the ElevenLabs environment.
