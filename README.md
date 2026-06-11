# Central Legal do RepMatch (site estático)

Páginas legais do RepMatch (Privacidade, Termos, Segurança) prontas para
hospedar **grátis** e usar como a URL pública exigida pela App Store e pelo
Google Play.

> Estas páginas são geradas a partir de `src/data/legal.js`. Para atualizar,
> edite o texto lá e rode: `node scripts/build-legal-site.js`

## Como hospedar grátis no GitHub Pages (recomendado)

A forma mais simples, usando um repositório só para o site:

1. Crie um repositório público novo no GitHub, ex.: `repmatch-legal`.
2. Suba **o conteúdo desta pasta** (`legal-site/`) para a raiz desse repo:
   ```bash
   cd legal-site
   git init
   git add .
   git commit -m "RepMatch legal pages"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/repmatch-legal.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Source: Deploy from a branch →** escolha
   `main` / `/ (root)` → **Save**.
4. Em ~1 minuto seu site fica no ar em:
   `https://SEU_USUARIO.github.io/repmatch-legal/`

## URLs para usar nas lojas

- **Política de Privacidade:**
  `https://SEU_USUARIO.github.io/repmatch-legal/privacidade.html`
- **Termos e Condições:**
  `https://SEU_USUARIO.github.io/repmatch-legal/termos.html`
- **Dicas de Segurança:**
  `https://SEU_USUARIO.github.io/repmatch-legal/seguranca.html`

Cole a URL da Política de Privacidade no campo obrigatório da App Store
Connect e do Google Play Console.

## Alternativas de hospedagem

Qualquer host estático serve: Netlify (arraste a pasta), Vercel, Cloudflare
Pages, ou um subdomínio do seu próprio site.
