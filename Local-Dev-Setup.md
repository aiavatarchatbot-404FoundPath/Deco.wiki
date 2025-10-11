# Local Dev Setup

This guide covers how to set up, run and debug the AI Avatar chatbot app locally on your development machine.

## Prerequisites

Before you begin, make sure you have the following installed and configured:

- **Node.js** (version 18.x or higher recommended)
- **npm** (package manager)
- **Git** (for cloning the repository)
- **Internet access** (for installing dependencies and connecting to services)
- **`.env.local`** file (created from `.env.example` - see [Setting up .env file](#setting-up-env-file) below)

## 1. Cloning the Repository

First, clone the Deco repository to your local machine:

```bash
git clone https://github.com/aiavatarchatbot-404FoundPath/Deco.git
cd Deco
```

## 2. Installing Dependencies

Install all required npm packages:

**Using npm:**
```bash
npm install
```

This will download and install all dependencies listed in `package.json`.

## 3. Setting up .env File

The application requires environment variables to run properly:

1. Copy the example environment file:
   ```bash
   cp .env.example .env.local
   ```

2. Open `.env.local` in your text editor and update the fields as needed:
   - Database connection strings (Supabase)
   - API keys
   - Authentication secrets
   - Other service credentials

**Note:** The Supabase backend is preconfigured in the project. You don't need to set up a local database - just make sure your `.env.local` points to the correct Supabase instance.

For detailed information about environment variables, see the [Environments & Secrets](./Environments-&-Secrets) page.

## 4. Running the Local Dev Server

Start the development server:

**Using npm:**
```bash
npm run dev
```

### Expected Output

You should see output similar to:

```
  ▲ Next.js 14.x.x
  - Local:        http://localhost:3000
  - Network:      http://192.168.x.x:3000

✓ Ready in 2.5s
```

### Accessing the Application

Once the server is running, open your browser and navigate to:

```
http://localhost:3000
```

## 7. Common Troubleshooting Tips

### Module Issues

**Problem:** `Cannot find module` errors

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules
npm install 
```

### Missing .env File

**Problem:** Application crashes on startup with environment variable errors

**Solution:**
- Ensure `.env.local` exists and is properly configured
- Check that all required variables from `.env.example` are present
- Restart the dev server after making changes to `.env.local`

### Node Version Issues

**Problem:** Incompatibility errors or unexpected behavior

**Solution:**
- Check your Node.js version: `node --version`
- Ensure you're using Node 18.x or higher
- Consider using [nvm](https://github.com/nvm-sh/nvm) to manage Node versions:
  ```bash
  nvm install 18
  nvm use 18
  ```

### Port Already in Use

**Problem:** `Port 3000 is already in use`

**Solution:**
- Kill the process using port 3000, or
- Run on a different port: `PORT=3001 npm run dev`

### Build Errors After Pulling Latest Changes

**Problem:** App fails to build after `git pull`

**Solution:**
```bash
# Reinstall dependencies
npm install  # or pnpm install
# Clear Next.js cache
rm -rf .next
npm run dev
```

## Backend & Database Setup

**The Supabase backend is preconfigured** - you don't need to set up a local database. The application connects to a hosted Supabase instance using the credentials in your `.env.local` file. This means:

- No local PostgreSQL installation required
- No database migrations to run locally
- Shared development database accessible to all team members

If you need to work with database schemas or migrations, see the [Database Setup](./Database-Setup) page.

## Next Steps

Once your local development environment is running successfully:

- **[Environments & Secrets](./Environments-&-Secrets)** - Learn about environment configuration across different deployment stages
- **[Deployments](./Deployments)** - Understand how to deploy your changes to staging and production
- **[Troubleshooting](./Troubleshooting)** - Deep dive into more complex issues and solutions