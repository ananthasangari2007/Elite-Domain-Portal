# Elite Domain Portal

Domain management portal built feature by feature using ai blueprint.dev.

## Git workflow (staging & production)

- `main` — production-ready code. Teammates clone from here.
- `staging` — pre-production / QA branch.
- `feature/<name>` — one feature per branch, created from `staging`.

### Contributing

1. Clone the repo:
   ```bash
   git clone https://github.com/ananthasangari2007/Elite-Domain-Portal.git
   cd Elite-Domain-Portal
   ```
2. Create a feature branch from `staging`:
   ```bash
   git checkout staging
   git pull
   git checkout -b feature/<your-feature>
   ```
3. Implement the feature with ai blueprint.dev, then commit:
   ```bash
   git add .
   git commit -m "feat: <description>"
   git push -u origin feature/<your-feature>
   ```
4. Open a Pull Request: `feature/<your-feature>` → `staging`.
5. After review & tests pass, merge to `staging`.
6. Release: merge `staging` → `main` for production.

## Project structure

```
Elite-Domain-Portal/
├── README.md
├── .gitignore
├── docs/                 # requirements, specs, ai blueprint plans
└── src/                  # application source (added feature by feature)
```
