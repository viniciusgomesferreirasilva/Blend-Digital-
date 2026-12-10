# Blend Digital

A web application for Blend Digital with a home page and a news section.

## Technologies

React, TypeScript, Vite, and React Router.

## Run locally

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Build the production files with `npm run build`. Preview the build locally with `npm run preview`.

## Pages and structure

- `pages/_index.tsx`: home page.
- `pages/blend-news.tsx`: news page.
- `components/` and `helpers/`: components and utilities.
- `main.tsx`: React entry point and route setup.

Content is stored in project files; this repository does not configure a database. Hosting must direct routes such as `/blend-news` to the app.

## Qualidade e limitações conhecidas

- O `package.json` não define um script `test`; os arquivos `*.spec.tsx` existentes não estão conectados a um runner de testes pelo projeto atual.
- `helpers/useDebounce.spec.tsx` está vazio e o `tsconfig.json` exclui os arquivos `*.spec.tsx` da verificação TypeScript.
- Não há lockfile npm/pnpm/yarn no repositório; instalações podem resolver versões diferentes dentro das faixas declaradas.
- O projeto não configura banco de dados; as rotas e o conteúdo são definidos nos arquivos da aplicação.

Antes de adicionar um runner, confirme com a equipe qual ferramenta de testes deve ser adotada e como ela se encaixa no fluxo de trabalho existente.

## Screenshots

Add current screenshots under `docs/screenshots/` when available.

## Learning and contributions

This repository can be used to study React components, routing, and styling. Since it is related to a brand, describe only contributions you personally made and are allowed to share. Add specific tasks and learning here after reviewing your work.

## AI assistance

Record which tools were used, for which parts, and what you reviewed or changed. Do not claim authorship of code you did not write or cannot explain.