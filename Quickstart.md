# Quickstart Guide

> **Important**: Full backend setup is already handled. This guide helps you quickly run this project locally and optionally deploy to Vercel.

## Prerequisites

Before you begin, ensure you have:

- **Node.js 18+** with npm or pnpm installed
- **Vercel account** (optional, for deployment)

## Set Up and Run Deco

### 1. Clone the Deco Repository

```bash
git clone https://github.com/aiavatarchatbot-404FoundPath/Deco.git
cd Deco
```

### 2. Install Dependencies

Choose your preferred package manager:

```bash
# Using npm
npm install

# Or using pnpm (recommended for faster installs)
pnpm install
```

### 3. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Update `.env.local` with your keys:
- Supabase URL and API keys
- OpenAI API key
- NextAuth secret and URL

Refer to `.env.example` for all required variables.

### 4. Start the Development Server

```bash
# Using npm
npm run dev

# Using pnpm
pnpm dev
```

The app will be available at `http://localhost:3000`

### 5. Optional: Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project directory
vercel

# Follow the prompts to configure your deployment
```

Remember to add your environment variables in Vercel's project settings.

## Setup Flowchart

```mermaid
flowchart TD
    A[Start] --> B[Clone Repository]
    B --> C[Install Dependencies]
    C --> D[Copy & Update .env File]
    D --> E[Run Locally: npm run dev]
    E --> F{Deploy to Vercel?}
    F -->|Yes| G[vercel deploy]
    F -->|No| H[Continue Local Development]
    G --> I[App Running!]
    H --> I
```

## Troubleshooting

### npm/pnpm Install Issues

- **"Module not found" errors**: Delete `node_modules` and reinstall
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

- **Permission errors on macOS/Linux**: Configure npm prefix
  ```bash
  npm config set prefix ~/.npm-global
  ```

- **Node version conflicts**: Use nvm to manage versions
  ```bash
  nvm install 18
  nvm use 18
  ```

### Dev Server Issues

- **Port already in use**: Kill the process using port 3000 or specify a different port
  ```bash
  npm run dev -- -p 3001
  ```

- **Environment variables not loading**: Ensure `.env.local` is in the project root and restart the dev server

- **Build errors**: Check Node.js version compatibility and ensure all dependencies are installed

## Next Steps

Once Deco is running locally, explore these guides:

- **[Local Dev Setup](./Local-Dev-Setup)** - Advanced development environment configuration
- **[Environments & Secrets](./Environments-and-Secrets)** - Managing deployment environments
- **[Deployments](./Deployments)** - Detailed deployment strategies