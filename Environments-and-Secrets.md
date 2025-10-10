# Environments and Secrets

## Introduction

This page provides guidance on managing environment variables and secrets for the Deco project. Proper configuration of environment variables is essential for both local development and production deployments. This guide covers how to securely store API keys, database credentials, and other sensitive configuration data while keeping your application secure across different environments.

## Environment Variables Overview

The following table lists the key environment variables used in the Deco project:

| Variable Name | Required | Description | Example |
|---------------|----------|-------------|----------|
| `DATABASE_URL` | Yes | PostgreSQL database connection string | `postgresql://user@localhost:5432/deco` |
| `NEXTAUTH_URL` | Yes | Base URL for authentication callbacks | `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Yes | Secret key for NextAuth.js session encryption | `your-secret-here` |
| `OPENAI_API_KEY` | Yes | API key for OpenAI services | `sk-...` |
| `GOOGLE_CLIENT_ID` | No | OAuth client ID for Google authentication | `123456789.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | No | OAuth client secret for Google authentication | `GOCSPX-...` |
| `STRIPE_SECRET_KEY` | No | Stripe API key for payment processing | `sk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | No | Stripe webhook signing secret | `whsec_...` |
| `NODE_ENV` | Yes | Application environment mode | `development`, `production`, `test` |
| `PORT` | No | Server port (defaults to 3000) | `3000` |

## Local Development Setup

### Using `.env.local`

For local development, environment variables should be stored in a `.env.local` file at the root of your project:

1. **Copy from the example file:**
   ```bash
   cp .env.example .env.local
   ```

2. **Edit `.env.local` with your actual values:**
   ```bash
   # Database
   DATABASE_URL="postgresql://user:password@localhost:5432/deco_dev"
   
   # Authentication
   NEXTAUTH_URL="http://localhost:3000"
   NEXTAUTH_SECRET="generate-a-random-secret-here"
   
   # API Keys
   OPENAI_API_KEY="your-openai-api-key"
   
   # Optional OAuth
   GOOGLE_CLIENT_ID="your-google-client-id"
   GOOGLE_CLIENT_SECRET="your-google-client-secret"
   ```

3. **Important:** The `.env.local` file should **never** be committed to version control. It is automatically excluded via `.gitignore`.

### Environment File Priority

Next.js loads environment variables in the following priority order:
- `.env.local` (highest priority, loaded in all environments except test)
- `.env.development` (loaded in development mode)
- `.env.production` (loaded in production mode)
- `.env` (loaded in all environments)

## Deployment: Setting Secrets in Vercel

For production deployments on Vercel, follow these steps to configure environment variables:

1. **Navigate to your project** on the Vercel dashboard
2. Go to **Settings** > **Environment Variables**
3. **Add each environment variable:**
   - Enter the variable name (e.g., `DATABASE_URL`)
   - Enter the variable value
   - Select the environments where it should be available:
     - **Production** - for production deployments
     - **Preview** - for preview deployments (pull requests)
     - **Development** - for local development with Vercel CLI
4. Click **Save**
5. **Redeploy** your application to apply the new environment variables

### Vercel CLI

You can also manage environment variables using the Vercel CLI:

```bash
# Add a new environment variable
vercel env add DATABASE_URL production

# Pull environment variables to local .env file
vercel env pull .env.local

# List all environment variables
vercel env ls
```

## Security Best Practices

Follow these security guidelines to protect sensitive information:

### Never Commit Secrets
- ✅ **DO:** Keep `.env.local` and all files containing secrets out of version control
- ✅ **DO:** Use `.env.example` with placeholder values to document required variables
- ❌ **DON'T:** Commit files like `.env.local`, `.env.production`, or any file with actual secrets
- ❌ **DON'T:** Hardcode API keys or secrets directly in your source code

### Rotate Keys Regularly
- Change API keys and secrets periodically
- Immediately rotate any keys that may have been exposed
- Use different keys for development, staging, and production environments

### Limit Access
- Only share environment variables and secrets with trusted team members
- Use role-based access control in deployment platforms
- Consider using secret management services (e.g., AWS Secrets Manager, HashiCorp Vault) for large teams

### Additional Security Measures
- Use strong, randomly generated secrets (at least 32 characters)
- Enable two-factor authentication on all service accounts
- Regularly audit who has access to secrets
- Monitor logs for unauthorized access attempts
- Use environment-specific keys (never reuse production keys in development)

## Troubleshooting

### Common Issues

**Problem: Environment variables are undefined in the application**

- **Solution:** 
  - Ensure `.env.local` exists in the project root
  - Restart your development server after adding new variables
  - Check that variable names match exactly (case-sensitive)
  - For client-side variables in Next.js, prefix with `NEXT_PUBLIC_`

**Problem: Changes to environment variables don't take effect**

- **Solution:**
  - Restart the development server: `npm run dev`
  - For Vercel deployments, trigger a new deployment after updating variables
  - Clear Next.js cache: `rm -rf .next`

**Problem: Database connection fails**

- **Solution:**
  - Verify `DATABASE_URL` format is correct
  - Check database server is running
  - Ensure database credentials are valid
  - Test connection string independently

**Problem: Authentication errors**

- **Solution:**
  - Verify `NEXTAUTH_URL` matches your actual URL
  - Ensure `NEXTAUTH_SECRET` is set and properly generated
  - Check OAuth redirect URIs match in provider settings

**Problem: "Module not found" or build errors after adding env variables**

- **Solution:**
  - Ensure no syntax errors in `.env.local`
  - Don't use quotes around multi-word values unless necessary
  - Avoid spaces around the `=` sign
  - Each variable should be on its own line

### Debugging Tips

```javascript
// Check if environment variables are loaded (server-side only)
console.log('Environment check:', {
  nodeEnv: process.env.NODE_ENV,
  hasDatabase: !!process.env.DATABASE_URL,
  hasOpenAI: !!process.env.OPENAI_API_KEY,
});
```

**Warning:** Never log actual secret values, only check their presence using `!!`.

## Further Reading

For more information on related topics, see:

- **[Quickstart](Quickstart)** - Get started with Deco quickly
- **[Local Dev Setup](Local-Dev-Setup)** - Complete guide to setting up your local development environment
- **[Deployments](Deployments)** - Deploy Deco to production environments
- **[Contributing](Contributing)** - Guidelines for contributing to the project

---

**Need help?** If you encounter issues not covered here, please open an issue on GitHub or reach out to the team.