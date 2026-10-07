# Arquitetura

O SoundWave usa uma arquitetura desacoplada para separar a experiência visual, a API e os dados persistentes.

## Componentes

| Camada | Serviço | Responsabilidade |
|---|---|---|
| Frontend | React + Vite no Cloudflare Pages | Interface, busca, filtros, favoritos locais e reprodução no navegador |
| API | Cloudflare Workers | Expor o catálogo por meio do endpoint `GET /api/catalog` |
| Dados | Cloudflare D1 | Armazenar artistas, faixas, créditos e caminhos de áudio |
| Áudio | Cloudflare Pages | Servir arquivos MP3 autorizados como assets estáticos no deploy |

## Fluxo da aplicação

1. O navegador abre o frontend hospedado no Cloudflare Pages.
2. O React consulta a API do Worker para obter artistas e faixas.
3. O Worker consulta o Cloudflare D1 e devolve o catálogo em JSON.
4. Ao escolher uma faixa, o navegador reproduz o caminho de áudio estático indicado pelo catálogo.

## Decisões técnicas

- O frontend é estático e rápido de distribuir globalmente.
- A API é pequena e sem servidor para reduzir complexidade operacional.
- O D1 mantém os metadados persistentes, sem depender de bancos de demonstração com expiração curta.
- Os MP3s não são enviados ao GitHub: ficam apenas no ambiente local de deploy e no Cloudflare Pages.

[Voltar para a Home](Home) · [API do Catálogo](API-do-Catalogo) · [Modelo de Dados](Modelo-de-Dados)
