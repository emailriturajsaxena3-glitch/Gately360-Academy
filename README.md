# Gately360 Academy

Public learning and manual QA documentation for Gately360.

## Stack
- MkDocs Material static documentation site
- Public source repository: this repository
- Hosting target: Cloudflare Pages Free
- GitHub Actions validates documentation builds
- The Gately360 application source remains in its separate private repository.

## Local preview
```bash
python -m pip install -r requirements.txt
mkdocs serve
```

## Cloudflare Pages deployment
Connect this GitHub repository in Cloudflare Pages. Use production branch `main`, framework preset `None`, build command `pip install -r requirements.txt && mkdocs build --strict`, and output directory `site`. The actual `pages.dev` URL is assigned by Cloudflare after deployment.

## Public-content safeguards
Use synthetic examples and sanitised screenshots only. Never publish credentials, API keys, customer information, production identifiers, private URLs or sensitive security procedures. This Academy is a learning and test-planning baseline; documentation does not prove that a feature is enabled or implemented in every environment. Verify actual labels, permissions and behaviour in the assigned environment.