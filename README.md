# AI Healthcare Chatbot using AG2 (AutoGen)

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![AG2](https://img.shields.io/badge/Framework-AG2-orange)
![AI](https://img.shields.io/badge/AI-Multi--Agent-purple)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

## Overview

An experimental multi-agent healthcare chatbot developed using
AG2 (AutoGen) that demonstrates how specialized AI agents can
collaborate through structured conversations.

The project explores two healthcare applications — symptom-based
consultation and mental health support. Each application uses
dedicated conversational agents coordinated through a centralized
GroupChatManager.

The primary objective is to explore multi-agent orchestration,
context-aware communication, task delegation, and responsible
AI development in healthcare scenarios.

> This project is an educational prototype. It is not clinically
> validated and should not be used for medical diagnosis,
> prescriptions, treatment decisions, or emergency assistance.

## Key Features

- Multi-agent conversational architecture
- Natural language interaction
- Symptom-based consultation simulation
- Medication-related information
- Emotional context analysis
- Mental health support simulation
- Specialized agent coordination
- Group conversation management
- Context-aware response generation
- Interactive Jupyter Notebook execution

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| AG2 (AutoGen) | Multi-agent development |
| Large Language Models | Natural language understanding |
| GroupChat | Multi-agent conversation management |
| GroupChatManager | Conversation orchestration |
| Jupyter Notebook | Interactive development |
| IBM Skills Network | Cloud-based lab environment |

## System Architecture

The architecture illustrates how specialized agents participate
in two healthcare-related conversational workflows.

![System Architecture](assets/AG2-Healthcare-Architecture.png)

## Agent Roles and Responsibilities

| Agent | Responsibility |
|---|---|
| Patient Agent | Captures user input and initiates conversations |
| Diagnosis Agent | Reviews reported symptoms |
| Pharmacy Agent | Handles medication-related questions |
| Consultation Agent | Summarizes the consultation |
| Emotion Analysis Agent | Identifies emotional expressions |
| Therapy Recommendation Agent | Suggests general support strategies |
| GroupChatManager | Coordinates conversations between agents |

## Application Modules

### 1. AI Healthcare Consultation System

This module demonstrates how multiple AI agents collaborate
to process fictional symptom descriptions and generate
informational responses.

#### Capabilities

- Symptom collection
- Contextual symptom analysis
- Medication-related discussions
- Consultation summaries
- Multi-agent communication

### 2. AI Mental Health Chatbot

This module explores conversational AI for emotional support
through specialized agents.

#### Capabilities

- Emotional expression analysis
- Stress-related conversation
- Supportive response generation
- General coping suggestions
- Context-aware interactions

## Workflow

```mermaid
flowchart TD
    A[User Input] --> B[Patient Agent]
    B --> C[GroupChatManager]
    C --> D{Selected Exercise}

    D -->|Healthcare| E[Healthcare GroupChat]
    E --> F[Diagnosis Agent]
    E --> G[Pharmacy Agent]
    E --> H[Consultation Agent]

    D -->|Mental Health| I[Mental Health GroupChat]
    I --> J[Emotion Analysis Agent]
    I --> K[Therapy Recommendation Agent]

    F --> L[Conversation Output]
    G --> L
    H --> L
    J --> L
    K --> L

    L --> M[User Response]
```

## Project Structure

Suggested repository organization

```text
AI-Healthcare-Chatbot-AG2/
├── assets/
│   ├── AG2-Healthcare-Architecture.png
│   └── AG2-Healthcare-Output.png
├── notebooks/
│   └── Healthcare_Chatbot.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Environment Setup

### Prerequisites

- Python 3.11 recommended
- Git
- Pip
- Jupyter Notebook
- Compatible LLM provider credentials

### Clone the Repository

```bash
git clone https://github.com/ANUKSHA2004/AI-Healthcare-Chatbot-AG2.git
cd AI-Healthcare-Chatbot-AG2
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

### Activate the Environment

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Environment Configuration

Configure the credentials required by the LLM provider
used in the notebook.

Example for an OpenAI-based configuration

```env
OPENAI_API_KEY=your_api_key_here
```

Ensure the notebook loads the required environment variables.
Never commit credentials or private configuration files.

### Launch the Application

```bash
jupyter notebook
```

Open the healthcare chatbot notebook and execute the
cells sequentially.

## Sample Inputs and Outputs

### Scenario 1 — Healthcare Consultation

**Sample Input**

> A mild headache and a runny nose for the past two days.

**Illustrative Response**

The system captures the reported symptoms, requests
additional context, and summarizes the conversation.

### Scenario 2 — Mental Health Support

**Sample Input**

> I feel overwhelmed by academic deadlines and have
> difficulty concentrating.

**Illustrative Response**

The system acknowledges the user's feelings and provides
a supportive conversational response.

### Output Preview

![Sample Output](assets/AG2-Healthcare-Output.png)

The examples above are fictional demonstrations.
Actual generated responses and agent speaking order may vary.

## Core Concepts

### Multi-Agent Collaboration

Specialized agents contribute to a shared conversation
according to their assigned responsibilities.

### Agent Orchestration

GroupChatManager coordinates interaction between
participating agents.

### Context Management

Conversation history provides context for subsequent
agent responses.

### Role-Based Specialization

Each agent focuses on a particular responsibility,
supporting modular workflow design.

## Responsible AI and Privacy

- Use fictional information during demonstrations.
- Avoid submitting identifiable patient information.
- Keep API credentials outside version control.
- Review generated responses for inaccuracies.
- Maintain human oversight for healthcare applications.
- Avoid using generated responses for clinical decisions.

## Learning Outcomes

- Understanding AG2 multi-agent architecture
- Designing specialized conversational agents
- Implementing GroupChat and GroupChatManager
- Managing conversational context
- Developing modular AI workflows
- Exploring healthcare applications of generative AI
- Understanding responsible AI development

## Future Enhancements

- Gradio-based interactive dashboard
- Multilingual conversational support
- Voice-enabled interaction
- Retrieval-Augmented Generation using reviewed sources
- Human review and escalation mechanisms
- Response quality evaluation
- Privacy-preserving data management
- Automated conversation testing
- Docker-based deployment

## Acknowledgements

This project is based on the hands-on lab
**Build Multi-Agent Chatbot with AG2 (AutoGen) for Healthcare**
provided through IBM Skills Network.

## References

- [AG2 Documentation](https://docs.ag2.ai/)
- [AG2 GitHub Repository](https://github.com/ag2ai/ag2)
- [Python Documentation](https://docs.python.org/3/)
- [Jupyter Notebook](https://jupyter.org/)
- [IBM Skills Network](https://skills.network/)

## Author

**Anuksha Karthikesan**
M.tech Data Science 

Artificial Intelligence | Generative AI | Agentic AI | Healthcare AI
