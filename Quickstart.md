# Quickstart Guide

> **Important**: This guide helps you set up and run **this specific Deco project**. You are working with the existing Deco codebase and infrastructure, not creating a new independent project.

## Prerequisites

Before you begin, ensure you have the following:

- **Node.js 18+** with npm or pnpm installed
- **Supabase project** with tables and Row Level Security (RLS) configured
- **OpenAI API key** for AI functionality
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

### 3. Setup Supabase Tables & RLS

Create the required tables in your Supabase project:

```sql
-- Example table structure (adjust based on your needs)
CREATE TABLE profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id),
  username TEXT UNIQUE,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = user_id);
```

### 4. Configure Environment Variables for Deco

Create a `.env.local` file in the project root:

```bash
cp .env.example .env.local
```

Update the environment variables with your credentials:

| Variable | Description | Example |
|----------|-------------|---------|  
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL | `https://your-project.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` |
| `OPENAI_API_KEY` | Your OpenAI API key | `sk-...` |
| `NEXTAUTH_SECRET` | Random string for NextAuth | `your-secret-key` |
| `NEXTAUTH_URL` | Your app URL | `http://localhost:3000` |

### 5. Start the Deco Development Server

```bash
# Using npm
npm run dev

# Using pnpm
pnpm dev
```

The Deco app will be available at `http://localhost:3000`

### 6. Optional: Deploy Deco to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from the Deco project directory
vercel

# Follow the prompts to configure your deployment
```

## Deco Setup Flowchart

```mermaid
flowchart TD
    A[Start] --> B[Clone Deco Repository]
    B --> C[Install Dependencies]
    C --> D[Setup Supabase Tables & RLS]
    D --> E[Configure Environment Variables]
    E --> F[Start Deco Dev Server]
    F --> G{Ready to deploy?}
    G -->|Yes| H[Deploy Deco to Vercel]
    G -->|No| I[Continue Local Development]
    H --> J[Deco Running in Production!]
    I --> J
```

## Troubleshooting

### Common npm/pnpm Errors

- **"Module not found" errors**: Try deleting `node_modules` and `package-lock.json`, then reinstall
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

- **Permission errors on macOS/Linux**: Use `sudo` or configure npm to use a different directory
  ```bash
  npm config set prefix ~/.npm-global
  ```

- **Node version conflicts**: Use nvm to manage Node.js versions
  ```bash
  nvm install 18
  nvm use 18
  ```

### Supabase Authentication & Setup Issues

- **RLS policies not working**: Ensure you've enabled RLS on all tables and created appropriate policies
- **Connection refused**: Check your Supabase URL and API keys in `.env.local`
- **Authentication errors**: Verify your JWT secret matches between Supabase and your app
- **Missing tables**: Run the SQL commands from step 3 in your Supabase SQL editor

### Environment Variable Issues

- **Variables not loading**: Ensure `.env.local` is in the project root and restart your dev server
- **API key errors**: Double-check your OpenAI API key has sufficient credits and permissions
- **CORS errors**: Verify your Supabase project settings allow requests from your domain

## Next Steps

Once you have Deco running locally, explore these guides for advanced configuration:

- **[Local Dev Setup](./Local-Dev-Setup)** - Advanced development environment configuration
- **[Environments & Secrets](./Environments-and-Secrets)** - Managing different deployment environments  
- **[Deployments](./Deployments)** - Detailed deployment strategies and CI/CD setup