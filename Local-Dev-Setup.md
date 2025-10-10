# Local Dev Setup

This guide covers how to set up, run, and debug the Deco app locally on your development machine.

## Prerequisites

Before you begin, ensure you have the following installed and configured:

- **Node.js** (version 18.x or higher recommended)
- **npm** or **pnpm** (package manager)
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

Install all required npm packages using your preferred package manager:

**Using npm:**
```bash
npm install
```

**Using pnpm:**
```bash
pnpm install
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

**Note:** The Supabase backend is preconfigured in the project. You don't need to set up a local database - just ensure your `.env.local` points to the correct Supabase instance.

For detailed information about environment variables, see the [Environments & Secrets](./Environments-&-Secrets) page.

## 4. Running the Local Dev Server

Start the development server:

**Using npm:**
```bash
npm run dev
```

**Using pnpm:**
```bash
pnpm dev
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

## 5. Hot Reloading & Development Workflow

The development server supports **hot module replacement (HMR)**, which means:

- Changes to your code are automatically reflected in the browser
- No need to manually refresh the page
- State is often preserved during updates

### Typical Modification Flow

1. Make changes to your source files (`.js`, `.jsx`, `.ts`, `.tsx`, `.css`, etc.)
2. Save the file
3. The browser will automatically reload with your changes

### Stopping the Server

To stop the development server:
- Press `Ctrl+C` in the terminal where the server is running

### Restarting the Server

If you need to restart the server (e.g., after changing `.env.local`):
1. Stop the server with `Ctrl+C`
2. Run `npm run dev` or `pnpm dev` again

## 6. Recommended VS Code Extensions

For the best development experience with the Deco stack, we recommend installing these VS Code extensions:

- **ESLint** (`dbaeumer.vscode-eslint`) - JavaScript/TypeScript linting
- **Prettier - Code formatter** (`esbenp.prettier-vscode`) - Consistent code formatting
- **Tailwind CSS IntelliSense** (`bradlc.vscode-tailwindcss`) - Autocomplete for Tailwind classes
- **JavaScript and TypeScript Nightly** (`ms-vscode.vscode-typescript-next`) - Enhanced JS/TS support
- **Path Intellisense** (`christian-kohler.path-intellisense`) - Autocomplete for file paths
- **GitLens** (`eamodio.gitlens`) - Enhanced Git integration
- **Auto Rename Tag** (`formulahendry.auto-rename-tag`) - Automatically rename paired HTML/JSX tags

## 7. Common Troubleshooting Tips

### Module Issues

**Problem:** `Cannot find module` errors

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules
npm install  # or pnpm install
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

## Debugging Tips (Optional)

### VS Code Debugger

For advanced debugging, set up the VS Code debugger:

1. Create `.vscode/launch.json`:
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "name": "Next.js: debug server-side",
         "type": "node-terminal",
         "request": "launch",
         "command": "npm run dev"
       },
       {
         "name": "Next.js: debug client-side",
         "type": "chrome",
         "request": "launch",
         "url": "http://localhost:3000"
       }
     ]
   }
   ```

2. Set breakpoints in your code
3. Use the Debug panel (F5) to start debugging

### Console Logging

For quick debugging:
- **Client-side:** `console.log()` - appears in browser DevTools
- **Server-side:** `console.log()` - appears in terminal where dev server is running

### Browser DevTools

- **Chrome/Edge:** F12 or Ctrl+Shift+I (Cmd+Option+I on Mac)
- **Network tab:** Inspect API calls
- **Console tab:** View logs and errors
- **React DevTools:** Install the browser extension for React component inspection

## Backend & Database Setup

**The Supabase backend is preconfigured** - you don't need to set up a local database. The application connects to a hosted Supabase instance using the credentials in your `.env.local` file. This means:

- No local PostgreSQL installation required
- No database migrations to run locally
- Shared development database accessible to all team members

If you need to work with database schemas or migrations, see the [Database Setup](./Database-Setup) page (if available).

## Next Steps

Once your local development environment is running successfully:

- **[Environments & Secrets](./Environments-&-Secrets)** - Learn about environment configuration across different deployment stages
- **[Deployments](./Deployments)** - Understand how to deploy your changes to staging and production
- **[Troubleshooting](./Troubleshooting)** - Deep dive into more complex issues and solutions

---

If you encounter issues not covered here, check the [Troubleshooting](./Troubleshooting) page or reach out to the team for assistance.