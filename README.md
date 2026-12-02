# Carisma · Equipe de Garçom — página de links

Página estática (HTML + CSS, sem build) feita a partir do frame
"pagina de link CARISMA" no Figma.

## Links dos botões

No `index.html`, procure por `Links dos botões`:

- Entre em contato → https://wa.me/557988364821?text=Ol%C3%A1%21%20Gostaria%20de%20conhecer%20melhor%20os%20servi%C3%A7os%20da%20Equipe%20de%20Gar%C3%A7ons%20Carisma
- Instagram → https://www.instagram.com/carismagarcons/
- Nos avalie no Google → https://g.page/r/CWXH4TQbJfyAEAI/review

## Publicar no GitHub + Cloudflare Pages

1. Crie um repositório no GitHub e envie esta pasta (`index.html`, `style.css`, `_headers`, `img/`).
2. No painel da Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**.
3. Escolha o repositório. Em *Build settings*: Framework **None**, build command **vazio**, output directory **/**.
4. Clique em **Save and Deploy**. A página fica em `https://<nome>.pages.dev`.
5. (Opcional) Em **Custom domains**, aponte o seu domínio.

Cada `git push` publica a nova versão automaticamente.

## Estrutura

- `index.html` — conteúdo e links
- `style.css` — layout; todas as medidas vêm do Figma (arte de 1920px) e escalam com `--k`
- `img/` — imagens exportadas do Figma, recortadas e convertidas para WebP
- `_headers` — cache das imagens no Cloudflare
