# Micro Frontends with Next.js Multi-Zones: Main App

A minimal proof of concept showing how two independently deployed Next.js applications can be served under one domain with **Multi-Zones**.

This repository is the **main (host) zone**. The blog zone lives in [micro-frontend-multi-zones-blog-app](https://github.com/guneykilicel/micro-frontend-multi-zones-blog-app).

## How It Works

```
Browser ──► Main app  /
               └── rewrites /blog and /blog/* ──► Blog app (basePath: /blog)
```

The rewrite rules in `next.config.ts` proxy every `/blog` request to the blog deployment, so each team can build and release its application separately.

## Tech Stack

Next.js 15, React 19, TypeScript, Tailwind CSS

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. To point `/blog` at a local blog app, change the rewrite destinations in `next.config.ts` to `http://localhost:3001`.
