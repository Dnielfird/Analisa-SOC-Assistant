# Analisa: AI-Powered SOC Assistant

> ⚠️ **Disclaimer:** This project was developed during my tenure at CyberSecurity Malaysia (MyCERT). To respect Non-Disclosure Agreements (NDAs) and Private & Confidential (P&C) restrictions, **no source code, infrastructure details, or live organisational data are included in this repository.** This README serves strictly as a conceptual and architectural overview.

## Overview
"Analisa" is a standalone Large Language Model (LLM) integration built to assist the Threat Hunting Unit in their daily security operations. By bridging the gap between raw Elasticsearch telemetry and natural language processing, the tool empowers analysts to rapidly triage alerts and contextualize threat intelligence.

## User Interface & Workflow
*(Insert a description of what the user is looking at in the screenshot below)*

![Analisa Interface](analisa-ui.png) 
*Note: Sensitive data in the above screenshot has been redacted for OPSEC purposes.*

## Core Technologies Used
* **Backend:** Python, Django Framework
* **Data Integration:** Elasticsearch APIs
* **AI/ML:** Standalone LLM integration for log parsing and summarization

## Key Achievements
* **Reduced Triage Time:** Allowed analysts to query complex security logs using natural language.
* **Streamlined Workflows:** Consolidated fragmented threat intelligence into a single, chat-based interface.
* **Secure Deployment:** Maintained strict data privacy by utilizing a standalone/local LLM architecture, ensuring sensitive log data never left the internal network.
