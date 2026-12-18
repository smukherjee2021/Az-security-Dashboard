# Tenant Security Assessment - demo dashboard

Static page with sample data only (Contoso Manufacturing Ltd.). No backend, no build step, no real tenant data.

## Files
- `index.html` - the dashboard (self-contained, no external requests)
- `staticwebapp.config.json` - routing and security headers
- `.github/workflows/azure-static-web-apps.yml` - optional GitHub Actions deploy

## Deploy option 1 - SWA CLI (fastest, no repo needed)
```bash
npm install -g @azure/static-web-apps-cli
az login
az group create -n rg-tsa-demo -l westeurope
az staticwebapp create -n swa-tsa-demo -g rg-tsa-demo -l westeurope --sku Free
TOKEN=$(az staticwebapp secrets list -n swa-tsa-demo -g rg-tsa-demo --query "properties.apiKey" -o tsv)
swa deploy . --deployment-token "$TOKEN" --env production
```
The default URL is shown by: `az staticwebapp show -n swa-tsa-demo -g rg-tsa-demo --query defaultHostname -o tsv`

## Deploy option 2 - GitHub Actions
1. Push this folder to a GitHub repo (branch `main`).
2. Create the Static Web App with `az staticwebapp create ... --source <repo-url> --branch main --login-with-github`, or copy the deployment token into the repo secret `AZURE_STATIC_WEB_APPS_API_TOKEN`.
3. Every push to `main` redeploys.

## Test locally
`swa start .` then open http://localhost:4280

## Notes for the demo
- Everything on the page is sample data. Do not present it as a real customer result.
- Because the site is public by default, restrict access if needed: add an `allowedRoles` rule in `staticwebapp.config.json` and configure Entra ID sign-in (Standard plan), or use a private endpoint.
