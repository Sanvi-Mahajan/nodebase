# NODEBASE

### AI-Powered Workflow Orchestration Platform

NODEBASE is an AI-powered workflow orchestration platform designed to build, manage, and execute multi-step workflows. It provides a structured execution environment for coordinating tasks, integrating LLM-powered operations, managing credentials, and tracking workflow execution.

Built with Next.js, TypeScript, tRPC, Prisma, and Inngest, NODEBASE combines type-safe backend architecture with asynchronous workflow execution and persistent execution tracking.

## ✨ Features

- **DAG-Based Workflow Execution:** Model workflows as Directed Acyclic Graphs (DAGs), enabling structured execution of interconnected tasks.
- **Multi-Step LLM Pipelines:** Integrate AI-powered operations into workflows using Google's Gemini models and the Vercel AI SDK.
- **Asynchronous Execution:** Leverage Inngest for managing background execution and coordinating multi-step workflow operations.
- **Template Variable Resolution:** Support dynamic template variables to pass contextual data between workflow steps.
- **Secure Credential Management:** Implement AES-256 encryption for protecting sensitive credentials used in workflow integrations.
- **Execution History:** Persist workflow execution metadata and maintain execution history for tracking and debugging.
- **Type-Safe Backend:** Use tRPC and Prisma to provide strongly typed API interactions and database operations.
- **Error Monitoring:** Integrate Sentry for application monitoring and error tracking.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| UI | Tailwind CSS, shadcn/ui |
| Backend | tRPC, Node.js |
| Database | PostgreSQL, Prisma ORM |
| Workflow Engine | Inngest |
| AI Integration | Google Gemini, Vercel AI SDK |
| Authentication | Better Auth |
| Monitoring | Sentry |
| Code Quality | Biome |

## 🏗️ Architecture

NODEBASE follows a modular architecture in which workflow definitions, execution orchestration, AI integrations, and persistence are handled by dedicated components.

### Workflow Execution

1. A workflow is defined as a collection of interconnected nodes.
2. Dependencies between nodes determine the execution order through a DAG structure.
3. Template variables resolve contextual inputs required by individual nodes.
4. Inngest coordinates asynchronous workflow execution.
5. AI-powered nodes invoke integrated LLM services where required.
6. Execution metadata and results are persisted for subsequent inspection.

### Core Components

- **Workflow Management:** Handles workflow definitions and configurations.
- **Execution Engine:** Coordinates workflow execution and node dependencies.
- **AI Integration Layer:** Handles LLM-powered operations and multi-step AI pipelines.
- **Credential Management:** Protects sensitive integration credentials using AES-256 encryption.
- **Persistence Layer:** Stores workflow configurations, execution metadata, and execution history.

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL database
- Google AI API key

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd nodebase
```

Install dependencies:

```bash
npm install
```

### Environment Configuration

Create a `.env` file in the project root and configure the environment variables required by the application.

```env
DATABASE_URL=your_database_url
GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_key
```

Additional authentication, encryption, and monitoring variables may be required depending on your configuration.

### Database Setup

Configure your PostgreSQL database and apply the Prisma schema and migrations.

```bash
npx prisma generate
npx prisma migrate dev
```

### Run the Development Server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server with Turbopack |
| `npm run build` | Build the application |
| `npm start` | Start the production server |
| `npm run lint` | Run Biome checks |
| `npm run format` | Format code using Biome |

## 🔐 Security and Reliability

NODEBASE incorporates security and reliability considerations through:

- AES-256 encryption for sensitive credentials.
- Type-safe API contracts using tRPC.
- Persistent workflow execution metadata.
- Background execution orchestration through Inngest.
- Application error monitoring through Sentry.

## 📌 Project Status

NODEBASE is an evolving workflow orchestration platform focused on simplifying the development and execution of AI-powered, multi-step workflows.

---

**Built with TypeScript, Next.js, and a passion for building reliable AI infrastructure.**
