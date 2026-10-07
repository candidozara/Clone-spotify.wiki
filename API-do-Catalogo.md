# API do Catálogo

A API do SoundWave é disponibilizada por um Cloudflare Worker.

## Endpoint público

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `https://soundwave-api.candidozara.workers.dev/api/catalog` | Retorna artistas e faixas disponíveis no catálogo |

## Resposta esperada

```json
{
  "artists": [
    { "id": 1, "name": "Nome do contribuidor", "genre": "Pixabay Music", "color": "#8b5cf6" }
  ],
  "tracks": [
    {
      "id": 1,
      "title": "Título da faixa",
      "artist": "Nome do contribuidor",
      "duration": 0,
      "audio_path": "/audio/arquivo-autorizado.mp3"
    }
  ]
}
```

## Uso no frontend

O frontend usa a variável de ambiente `VITE_API_BASE_URL` para definir a URL-base da API. Sem uma resposta disponível, a interface utiliza dados de demonstração para continuar exibindo o catálogo.

## Boas práticas

- Não inclua segredos, tokens ou credenciais na resposta da API.
- Preserve nome e crédito do contribuidor associado a cada faixa.
- Valide os caminhos de áudio antes de publicar um novo catálogo.

[Voltar para a Home](Home) · [Modelo de Dados](Modelo-de-Dados) · [Deploy](Deploy)
