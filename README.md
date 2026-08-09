# Aman AI

> Turn ideas into full-stack React applications — prompt, preview, iterate, and deploy from one AI-powered workspace.

Aman AI helps developers move from natural-language product ideas to working web applications without losing control of the implementation. Describe what you want to build, choose the model that fits the task, inspect the generated app in a live sandbox, refine it through conversation, and deploy with confidence.

Built for developers who want the speed of AI-assisted creation with the visibility and flexibility of a real React codebase.

## Why Aman AI?

Building an application often starts with repeated setup work: translating an idea into a UI, selecting a stack, wiring components together, validating the result, and preparing it for deployment. Aman AI shortens that loop.

It provides a unified workspace for generating and iterating on full-stack React applications using multiple AI providers and isolated sandbox environments. Instead of treating AI output as a black box, Aman AI keeps the creation process interactive, inspectable, and developer-focused.

## Features

- **Multi-LLM generation** — Work with Claude, OpenAI, Gemini, and Groq to choose the model that best fits your workflow.
- **Live sandbox previews** — Run generated applications in secure sandbox environments powered by Vercel or E2B, then review working output as you build.
- **Interactive prompt editing** — Refine requirements conversationally and make targeted changes to layout, functionality, styling, or behavior without restarting from scratch.
- **Automated web context processing** — Use Firecrawl-powered web context processing to bring relevant information into your application-generation workflow.
- **Full-stack React output** — Generate modern React applications with a practical, production-minded developer experience.
- **Deploy-ready workflow** — Move smoothly from idea to preview to deployment using modern sandbox infrastructure.

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Firecrawl-FF5A1F?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firecrawl" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/E2B-6C47FF?style=for-the-badge&logoColor=white" alt="E2B" />
</p>

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Web context:** Firecrawl
- **AI providers:** Anthropic Claude, OpenAI, Google Gemini, Groq
- **Sandbox providers:** Vercel Sandbox and E2B

## Getting Started

### Prerequisites

- Node.js 18 or newer
- [pnpm](https://pnpm.io/)
- API keys for the services you plan to use
- A Vercel or E2B account, depending on your selected sandbox provider

### 1. Clone the repository

```bash
git clone https://github.com/amanzz/aman-ai.git
cd aman-ai
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```bash
cp .env.example .env.local
```

Then add your credentials:

```env
# =============================================================================
# Web context processing
# =============================================================================

# Required: API key for crawling and processing web context.
# Get one at https://firecrawl.dev
FIRECRAWL_API_KEY=your_firecrawl_api_key

# =============================================================================
# AI providers
# Add the key(s) for the providers you intend to use.
# =============================================================================

# Anthropic Claude — https://console.anthropic.com
ANTHROPIC_API_KEY=your_anthropic_api_key

# OpenAI — https://platform.openai.com
OPENAI_API_KEY=your_openai_api_key

# Google Gemini — https://aistudio.google.com/app/apikey
GEMINI_API_KEY=your_gemini_api_key

# Groq — https://console.groq.com
GROQ_API_KEY=your_groq_api_key

# =============================================================================
# Sandbox provider
# Choose one: vercel or e2b
# =============================================================================

SANDBOX_PROVIDER=vercel

# =============================================================================
# Vercel Sandbox configuration
# Required when SANDBOX_PROVIDER=vercel.
# =============================================================================

# Recommended for local development:
# Run `vercel link` followed by `vercel env pull` to obtain this value.
VERCEL_OIDC_TOKEN=your_vercel_oidc_token

# Alternatively, use a personal access token setup:
# VERCEL_TEAM_ID=team_xxxxxxxxx
# VERCEL_PROJECT_ID=prj_xxxxxxxxx
# VERCEL_TOKEN=vercel_xxxxxxxxx

# =============================================================================
# E2B Sandbox configuration
# Required when SANDBOX_PROVIDER=e2b.
# Get one at https://e2b.dev
# =============================================================================

# E2B_API_KEY=your_e2b_api_key
```

> Keep `.env.local` private. Never commit API keys, tokens, or other credentials.

### 4. Start the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Development Workflow

1. Describe the application you want to build.
2. Select an available AI provider.
3. Review the generated application in a live sandbox.
4. Continue the conversation to refine the design and behavior.
5. Validate the result and deploy when it is ready.

## Contributing

Contributions are welcome. Whether you are fixing a bug, improving documentation, adding a provider integration, or proposing a new workflow, your help makes Aman AI better.

1. Fork this repository.
2. Create a feature branch.

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make focused, well-tested changes.
4. Commit using a clear message.

   ```bash
   git commit -m "feat: add your feature"
   ```

5. Push your branch.

   ```bash
   git push origin feature/your-feature-name
   ```

6. Open a pull request describing what changed, why it is useful, how you tested it, and any relevant screenshots or examples.

Please keep pull requests focused, respect existing project conventions, and avoid including secrets or generated credentials.

## Roadmap

Aman AI is evolving toward a more capable open-source workspace for AI-assisted application development. Areas of ongoing exploration include stronger generation workflows, improved preview experiences, richer provider support, and more developer control over generated applications.

## License

Aman AI is released under the [MIT License](LICENSE).

---

Built for developers who want to turn ideas into working software — without giving up the ability to inspect, iterate, and own the result.
