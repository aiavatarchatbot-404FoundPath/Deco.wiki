# Deployments

## Overview

**Vercel** is the deployment platform for Deco. Every push or pull request automatically triggers a deployment pipeline using Vercel’s CI/CD, handling both frontend and API routes—no manual server needed.

***

## Deployment Workflow

1. **Connect GitHub Repository**
   - In Vercel → “Add Project” → Select your Deco GitHub repo.
2. **Set Environment Variables**
   - Go to Your Project → Settings → Environment Variables.
   - Add all values from your `.env.local` file (Supabase, OpenAI, NextAuth, etc.).
   - Never hardcode secrets in the repo.
3. **Automatic Deployments**
   - **Feature Branch/PR:** Triggers a Preview Deployment, with a unique live preview link.
   - **Push/Merge to main:** Triggers a Production Deployment (main live site).
4. **View Deploy Status & Previews**
   - See every build status and logs in Vercel’s dashboard (and in your GitHub PRs).
   - Open Preview/Production links directly from Vercel or GitHub.
5. **Rollback Unwanted Deploys**
   - Use the Vercel UI to roll back to a previous deployment in a single click.

***

## Environments & Best Practices

- **Preview Deploys:** For every branch or PR for testing/QA.
- **Production Deploy:** Only when merged to main branch (live domain).
- **Custom Domain:** Add and verify via Vercel (e.g., `yourproject.vercel.app`).
- **API Runtime:** Use Node.js for Next.js API routes for most compatibility.
- **Never expose secrets** in your codebase—always use Vercel environment settings.
- **Monitor bandwidth/quota:** Use Vercel “Usage” tab for requests, functions, and traffic.

***

## Common Deployment Troubleshooting

- **Build Fails:**  
  Double-check Node version, install steps, or missing environment variables.
- **Missing ENV Vars:**  
  App fails to start or shows config errors—check Vercel’s Environment page.
- **Cold Starts:**  
  First request after new build can be slow; normal for serverless.
- **Quota/Limits:**  
  Check Usage tab for bandwidth or execution quotas.
- **502/504/Access Denied:**  
  Review logs, check secrets, review Integration/API permissions.
- **Rollbacks:**  
  Use the Vercel dashboard’s “Rollback” feature if production build misbehaves.

***

## Tips & Advanced Usage

- **Manual Deploy:**  
    Use “Deploy” button in the Vercel dashboard for immediate deploys.
- **Custom Domain Setup:**  
    Add via Vercel UI, SSL auto-handled.
- **Use Vercel CLI for advanced/developer scripting:**
    ```bash
    npm i -g vercel
    vercel deploy
    vercel env pull .env.local
    ```
- **Sync ENV Vars to Local:**
    ```bash
    vercel env pull .env.local
    ```

***

## Quick Deployment Mermaid Diagram

```mermaid
graph TD
    A[GitHub Push/PR] --> B[Vercel CI/CD]
    B --> C[Build & Deploy]
    C -->|Preview Deploy| D[Preview URL/QA]
    C -->|Main Branch| E[Production Live Site]
    E --> F[Custom Domain (.vercel.app or yourdomain.com)]
    C --> G[Rollback via Dashboard]
```

***

## Cross-links

- [[Environments & Secrets](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Environments-and-Secrets)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Environments-and-Secrets)
- [[Troubleshooting](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Troubleshooting)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Troubleshooting)
- [[Quickstart](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Quickstart)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Quickstart)
- [[Vercel Docs](https://vercel.com/docs)](https://vercel.com/docs)

***

**Best Practices:**  
Always review your .env variables, leverage preview deployments for QA, never commit secrets, and use the Vercel dashboard or CLI for all advanced deploy tasks.
