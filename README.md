# PRUMO — Plataforma de Gestão de Obras

Aplicação web para centralizar a gestão de obras e o acompanhamento de materiais, pedidos, recebimentos e estoque. O PRUMO organiza a operação por obra e por perfil de usuário, com autenticação e regras de acesso no Supabase.

## Funcionalidades
- Cadastro e acompanhamento de obras, com dashboards por obra.
- Gestão de pedidos, recebimento, estoque, materiais e fornecedores.
- Gestão de usuários e permissões por perfil e por obra (RBAC e RLS).

## Arquitetura
A interface é construída em React e TypeScript com Vite. O Supabase fornece autenticação e persistência de dados, com políticas de segurança em nível de linha. O projeto utiliza React Query para consultas e React Router para navegação.

## Stack
- Vite + React + TypeScript
- shadcn/ui + Tailwind
- React Query + React Router
- Supabase Auth + RLS/RBAC

## Requisitos
- Node.js 20+
- npm 10+

## Executar localmente
```bash
npm install
cp .env.example .env
npm run dev
```

## Variáveis de ambiente
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

## Build e testes
```bash
npm run lint
npm run test
npm run build
npm run bundle:report
npm run bundle:check
```

## Qualidade de código
```bash
npm run cleanup:analyze
npm run cleanup:verify
```

## Orçamento de desempenho
- Baseline inicial: `docs/performance/bundle-baseline.json`
- Orçamento vigente: `docs/performance/bundle-budget.json`
- Relatório do build: `dist/bundle-report.json` e `dist/bundle-report.txt`

No CI, o workflow `web-ci` falha quando o limite de desempenho é excedido.

Atualização da base do browserslist:
```bash
npm run browserslist:update
```

## Deploy (Vercel)
Este repositório inclui workflow de deploy para Vercel.

Secrets necessários no GitHub:
- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

Fluxo:
- Push em `main`: deploy de produção.
- Pull Request: build de validação (sem deploy automático).

## Checklist de release web
1. `npm run lint`, `npm run test`, `npm run build` e `npm run bundle:check` verdes.
2. Sem avisos críticos no build.
3. Rotas principais carregando e rotas lazy funcionando sem regressão nas regras de acesso.
4. Variáveis de ambiente validadas no provedor de deploy.
5. Rollback pronto via redeploy da última release estável.

## Rotas principais
- `/obras`
- `/dashboard/:obraId`
- `/dashboard/:obraId/pedidos`
- `/dashboard/:obraId/recebimento`
- `/dashboard/:obraId/estoque`
- `/cadastros/fornecedores`
- `/cadastros/materiais`
- `/cadastros/material-fornecedor`
- `/usuarios-acessos`

