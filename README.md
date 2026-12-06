# Gately360 Academy

Public learning, onboarding and manual QA reference for Gately360.

## Live website

https://gately360-academy.vercel.app

## Repository and hosting

- Public documentation source: this repository
- Static site generator: MkDocs Material
- Hosting: Vercel (production project: `gately360-academy`)
- Production branch: `main`
- GitHub Actions validates the documentation with `mkdocs build --strict`, then publishes the generated static files into `vercel-static/`.
- Vercel serves the generated static files from `vercel-static/`; it does not build or run the private Gately360 application.
- The Gately360 application source remains in its separate private repository.

## Local preview

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

## Public-content safeguards

Use synthetic examples and sanitised screenshots only. Never publish credentials, API keys, customer information, production identifiers, private URLs or sensitive security procedures. This Academy is a learning and test-planning baseline; documentation does not prove that a feature is enabled or implemented in every environment. Verify actual labels, permissions and behaviour in the assigned environment.
