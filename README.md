# StudyBooks website

This repository contains a Next.js application in the **`libray website/`** directory. The folder name is preserved as it exists in the repository.

## Requirements

- Node.js and npm
- A modern browser

## Run locally

Open PowerShell at the repository root:

```powershell
Set-Location "libray website"
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Build and lint

Run these commands from the `libray website/` directory:

```powershell
npm run build
npm run lint
```

## Project structure

```text
li/
├── README.md
├── cb64e14c-d8fb-44cf-b73a-900e41c2e4c7_4.zip
└── libray website/
    ├── app/
    ├── components/
    ├── package.json
    ├── next.config.ts
    ├── eslint.config.mjs
    └── ...
```

## Maintenance notes

- The application currently declares Next.js **14.2.4** and React 18.
- Next.js 14 is outside the framework's supported release lines. Upgrade and test the app before using it for production traffic.
- No npm lockfile is committed, so dependency resolution is not reproducible across clean installs.
- No automated test script or GitHub Actions workflow was found in the default branch.
- The root ZIP archive is retained as-is; this README does not assume it is the authoritative source.

This repository is currently documented as a learning/prototype project, not a production-ready service.
