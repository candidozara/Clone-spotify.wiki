# Deploy

O SoundWave é publicado com Cloudflare Pages no frontend, Cloudflare Workers na API e Cloudflare D1 nos dados.

## Pré-requisitos

- Node.js 18 ou superior.
- Conta Cloudflare autenticada no Wrangler.
- Banco D1 configurado no arquivo `wrangler.toml`.
- Arquivos MP3 autorizados presentes em `public/audio/` somente na cópia local de deploy.

## Build e publicação do frontend

```bash
npm install
npm run build
npx wrangler pages deploy dist --project-name=soundwave --branch=main
```

## Publicação da API

```bash
npm run api:deploy
```

## Banco de dados

Para instalar o schema e os dados de catálogo:

```bash
npx wrangler d1 execute soundwave-catalog --remote --file=db/schema.sql
npx wrangler d1 execute soundwave-catalog --remote --file=db/seed.sql
```

Para bancos existentes sem o campo `audio_path`, aplique primeiro a migração:

```bash
npx wrangler d1 execute soundwave-catalog --remote --file=db/migrations/001_add_audio_path.sql
```

## Checklist antes de publicar

- Execute `npm run build` sem erros.
- Confirme que os MP3s continuam ignorados pelo Git.
- Verifique o endpoint `/api/catalog`.
- Abra o domínio do Cloudflare Pages e teste uma faixa.
- Revise os créditos e os termos de uso das faixas adicionadas.

[Voltar para a Home](Home) · [Arquitetura](Arquitetura) · [Créditos e Licença](Creditos-e-Licenca)
