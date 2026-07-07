# CodeLeap Network

CRUD de uma rede social feito para o CodeLeap Engineering Test (frontend).
Aplicação single-file: onboarding por username, criação de posts, listagem,
edição e exclusão (com modais de confirmação), além de curtidas, comentários,
busca e dark mode.

**[▶ Ver a demo](https://SEU-USUARIO.github.io/codeleap-network/)**
_(atualize o link depois de ativar o GitHub Pages)_

## Funcionalidades

- **Onboarding** — entrada com username (botão desabilitado até preencher).
- **CRUD completo**
  - Criar post (Title + Content).
  - Editar / excluir apenas os próprios posts, via modal.
  - Modal de confirmação ao excluir.
- **Camada de API simulada** — as ações passam por um "boundary" assíncrono
  que replica o formato REST da CodeLeap (`GET/POST/PATCH/DELETE /careers/`)
  com latência e estados de loading (skeleton no carregamento, "Posting…",
  "Saving…", "Deleting…"). Resolve contra o `localStorage`, então funciona
  100% offline.
- **Extras** — curtir posts, comentários, busca por título/autor/conteúdo e
  dark mode. Tudo persiste no navegador.

## Como rodar

É um único arquivo HTML sem dependências. Basta abrir `index.html` no navegador
(duplo clique) ou servir localmente:

```bash
npx serve .
# ou
python3 -m http.server
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `codeleap-network`) e suba os arquivos:

   ```bash
   git init
   git add .
   git commit -m "CodeLeap Network"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/codeleap-network.git
   git push -u origin main
   ```

2. No repositório, vá em **Settings → Pages**.
3. Em **Source**, selecione a branch `main` e a pasta `/ (root)`. Salve.
4. Em ~1 minuto a demo estará no ar em
   `https://SEU-USUARIO.github.io/codeleap-network/`.

## Integrar com a API real (opcional)

O código já isola as chamadas em `fetchFeed`, `createPost`, `saveEdit` e
`confirmDelete`. Para bater na API real da CodeLeap
(`https://dev.codeleap.co.uk/careers/`), basta trocar o corpo desses métodos
por `fetch()` — os estados de loading e a UI continuam iguais.

## Stack

HTML + CSS-in-JS + JavaScript (sem framework, sem build). Fontes: Space Grotesk,
Instrument Sans e JetBrains Mono.
