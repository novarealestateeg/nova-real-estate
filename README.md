# NOVA Real Estate

Bilingual Arabic/English real-estate project library for NOVA.

## Deploy

This is a static site. The entry point is `index.html`.

The project list is loaded from Supabase REST API. The browser uses the Supabase publishable key only; never put a Supabase service-role key or database password in this repository.

## Update workflow

Connect this GitHub repository to Cloudflare Workers Builds (or Cloudflare Pages) and set the production branch to `main`. Each commit pushed to `main` can then trigger a new deployment.
NOVA deployment update
