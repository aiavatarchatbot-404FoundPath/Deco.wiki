## Overview

**Vercel** is the deployment platform for Deco. Every push or pull request automatically triggers a deployment pipeline using Vercel’s CI/CD, handling both frontend and API routes, no manual server needed.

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

## Quick Deployment Mermaid Diagram

```mermaid
graph TD
    A[GitHub Push/PR] --> B[Vercel CI/CD]
    B --> C[Build & Deploy]
    C -->|Preview Deploy| D[Preview URL/QA]
    C -->|Main Branch| E[Production Live Site]
    C --> G[Rollback via Dashboard]
```