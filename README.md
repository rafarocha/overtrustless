# overtrustless.dev

> Beyond trustless. Por Rafael Rocha.

Site do overtrustless.dev, publicado no Cloudflare como site estático. Por enquanto, só um "coming soon".

```
public/          tudo que vai para o ar
  index.html     a página
  _headers       cabeçalhos de segurança e cache
  fonts/         fonte Outfit (SIL OFL 1.1), servida localmente
wrangler.jsonc   configuração do deploy
```

## Rodar local

```bash
npx wrangler dev        # http://localhost:8787
```

## Publicar

```bash
npx wrangler deploy
```

Ou automaticamente a cada `git push`, com o repositório conectado no Cloudflare.

## Licença

Código sob MIT. Textos e imagens © Rafael Rocha, salvo indicação. Fonte Outfit sob SIL OFL 1.1.
