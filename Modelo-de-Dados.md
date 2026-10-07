# Modelo de Dados

O catálogo é persistido no Cloudflare D1, um banco SQLite gerenciado.

## Entidade: artistas

| Campo | Descrição |
|---|---|
| `id` | Identificador do artista ou contribuidor |
| `name` | Nome a ser exibido e creditado |
| `genre` | Categoria/origem usada na interface |
| `color` | Cor de apoio visual usada pelos cards |

## Entidade: faixas

| Campo | Descrição |
|---|---|
| `id` | Identificador da faixa |
| `title` | Título exibido no catálogo |
| `artist_id` | Referência ao artista/contribuidor |
| `duration` | Duração da faixa, quando disponível |
| `accent` | Cor de apoio usada na interface |
| `audio_path` | Caminho relativo do MP3 estático no Cloudflare Pages |

## Integridade e créditos

- Cada faixa deve estar associada a um contribuidor válido.
- O campo `audio_path` deve apontar apenas para arquivos autorizados no diretório de deploy.
- Créditos de títulos, arquivos e contribuidores são documentados em [CREDITS.md](https://github.com/candidozara/Clone-spotify/blob/main/CREDITS.md).

[Voltar para a Home](Home) · [Arquitetura](Arquitetura) · [Créditos e Licença](Creditos-e-Licenca)
