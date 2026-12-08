# Felipe Melo | Página de links

Página de links (estilo linktree) do personal trainer Felipe Melo. Site estático: HTML, CSS e JavaScript em um único `index.html`, sem build e sem dependências.

## Antes de publicar

Edite o bloco `CONFIG` no final do `index.html`:

- `whatsapp`: número no formato internacional, só dígitos (55 + DDD + número). Hoje está o número de exemplo `5581900000000`.
- `defaultMessage`: mensagem que abre no WhatsApp.
- `site.url`: endereço completo do site (ex.: `https://seusite.com.br`). Vazio, o botão "Acessar o site" não leva a lugar nenhum.

## Deploy na Vercel

1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel: **Add New → Project** e importe o repositório.
3. Framework Preset: **Other**. Build Command e Output Directory: deixe vazios (o site já está na raiz).
4. **Deploy**. Para usar domínio próprio: **Settings → Domains**.

## Teste local

Abra o `index.html` no navegador, ou rode `npx serve .` na pasta.
