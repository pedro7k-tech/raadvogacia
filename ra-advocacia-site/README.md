# RA Advocacia: site institucional

Site estático (HTML + CSS + JS em um único arquivo), sem dependências e sem etapa de build.

```
index.html    página completa (imagens já embutidas)
favicon.png   ícone da aba do navegador
robots.txt    permite indexação pelos buscadores
.nojekyll     faz o GitHub Pages servir os arquivos como estão
```

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex.: `ra-advocacia-site`), público.
2. Clique em **Add file → Upload files** e arraste **todo o conteúdo desta pasta**
   (inclusive o `.nojekyll`; se ele não aparecer no seu explorador de arquivos, ative a exibição de arquivos ocultos).
3. Clique em **Commit changes**.
4. Vá em **Settings → Pages**.
   Em *Build and deployment*, escolha **Source: Deploy from a branch**,
   **Branch: `main`** e pasta **`/ (root)`**. Salve.
5. Em 1 a 2 minutos o site estará no ar em
   `https://SEU-USUARIO.github.io/ra-advocacia-site/`.

### Domínio próprio (opcional)

1. Em **Settings → Pages → Custom domain**, informe o domínio (ex.: `www.raadvocacia.com.br`) e salve.
2. No painel do seu provedor de domínio, crie um registro **CNAME** de `www` apontando para `SEU-USUARIO.github.io`.
3. Depois que o DNS propagar, marque **Enforce HTTPS**.

## Alternativas (também sem configuração)

- **Vercel** ou **Netlify**: importe o repositório do GitHub. Não há comando de build e o diretório de saída é a raiz (`/`).
- **Netlify Drop**: arraste esta pasta em <https://app.netlify.com/drop>.

## Editar o conteúdo

Todos os textos estão em `index.html`. O número de WhatsApp aparece em vários links
`https://wa.me/5531975689038`. Para trocar o número, use *Localizar e substituir* no arquivo inteiro.
