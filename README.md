# CLI de notícias (TypeScript + Drizzle + SQLite)

Aplicação de linha de comando para cadastro e consulta de notícias por cidade e UF, usando **TypeScript**, **Drizzle ORM** e **SQLite** (arquivo local via `@libsql/client`).

## Requisitos

- [Node.js](https://nodejs.org/) 18 ou superior (recomendado LTS)
- npm

## Instalação

```bash
npm install
```

## Banco de dados

- Arquivo SQLite: `data/noticias.db` (criado automaticamente na primeira execução).
- Migrações SQL em `drizzle/` (geradas a partir de `src/db/schema.ts`).

### Aplicar migrações

O programa **aplica migrações ao iniciar** (`npm start`). Para rodar só as migrações:

```bash
npm run db:migrate
```

### Regenerar migrações (após alterar o schema)

```bash
npm run db:generate
```

## Executar

```bash
npm start
```

Equivalente: `npx tsx src/index.ts`.

## Menu

| Opção | Descrição |
|-------|-----------|
| 0 | Cadastrar notícia (título, texto, cidade da lista) |
| 1 | Listar todas as notícias (mais recentes primeiro) |
| 2 | Listar todas as notícias (mais antigas primeiro) |
| 3 | Notícias de um estado (UF) com ordenação |
| 4 | Notícias agrupadas por UF; detalhe por número de exibição |
| 5 | Cadastrar UF |
| 6 | Cadastrar cidade |
| 7 | Sair |

O campo `data_criacao` da tabela `noticia` é preenchido pelo banco (`datetime('now')`), sem entrada manual.

## Build

```bash
npm run build
```

Saída em `dist/` (requer ajuste de execução/imports se for rodar o JS compilado sem `tsx`).

## Estrutura do projeto

```
src/
  index.ts      # CLI e fluxos do menu
  migrate.ts    # Script de migração standalone
  db/
    schema.ts   # Definição das tabelas (Drizzle)
    index.ts    # Cliente e instância `db`
drizzle/        # Migrações SQL
drizzle.config.ts
```

## Observação sobre o driver SQLite

Este projeto usa **`@libsql/client`** com arquivo local (`file:`), sem dependência nativa. Se preferir **`better-sqlite3`**, será necessário toolchain de compilação (node-gyp) compatível com sua versão do Node.
