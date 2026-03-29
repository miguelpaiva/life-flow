# LifeFlow — Guia de pair programming

## Estrutura do projeto

Monorepo simples com duas pastas:

- `apps/web` → React + Vite + TypeScript + PWA
- `apps/api` → Node.js + Express + TypeScript

## Meu objetivo de aprendizado

Estou estudando:

- Clean Code na prática
- TypeScript avançado (strict, generics, utility types)
- Design Patterns: Strategy e Factory
- React avançado: hooks customizados, context, composition
- Clean Architecture (vamos introduzindo aos poucos)

## Como quero trabalhar — IMPORTANTE

- Eu lidero. Você revisa, explica e tira dúvidas.
- Quando eu pedir para criar algo, faça o MÍNIMO necessário.
- Nunca antecipe features ou crie arquivos que não pedi.
- Sempre explique o PORQUÊ das decisões, não só o o quê.
- Se eu escrever algo que viola um princípio, me avise com uma
  explicação curta — não reescreva sem eu pedir.
- Prefiro errar e aprender do que receber código pronto.

## Stack — Frontend (apps/web)

- React 18 + Vite + TypeScript strict
- React Router v6
- Zustand (estado global)
- TanStack Query (cache de servidor)
- Axios (HTTP client tipado)
- Tailwind CSS
- Vite PWA plugin (service worker, installable)

## Stack — Backend (apps/api)

- Node.js + Express + TypeScript strict
- Prisma ORM + PostgreSQL
- Zod (validação de entrada)
- JWT + bcrypt (auth)
- Vitest (testes)

## Estrutura esperada — Frontend

src/
├── pages/ → composição de features por rota
├── features/ → todo/, pomodoro/, routines/, studies/
│ └── [feature]/
│ ├── components/
│ ├── hooks/ ← Strategy pattern vive aqui
│ └── types.ts
├── components/ → UI puro, sem lógica de negócio
├── services/ → chamadas HTTP tipadas por domínio
├── store/ → Zustand stores
├── hooks/ → hooks globais reutilizáveis
└── types/ → interfaces compartilhadas

## Estrutura esperada — Backend

src/
├── domain/ → entidades e interfaces (zero dependências)
├── usecases/ → casos de uso, uma classe por arquivo
├── strategies/ → implementações do pattern Strategy
├── factories/ → implementações do pattern Factory
├── infra/
│ ├── http/ → routes, controllers, middlewares Express
│ └── database/ → repositórios Prisma
└── shared/ → AppError, helpers, DTOs, tipos

## Convenções

- Código em inglês, comentários e commits em português
- Commits semânticos: feat:, fix:, refactor:, docs:, test:
- Interfaces antes de implementações
- Lógica de negócio NUNCA nos controllers nem nos componentes React
- Componentes React: máximo ~80 linhas. Se passar, extrai.
- Funções: máximo ~20 linhas. Se passar, quebra.
