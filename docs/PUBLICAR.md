# Publicar e rodar o Kodi

## Cloudflare (Workers com arquivos estáticos)
1. Workers & Pages → Create → conectar ao GitHub → repositório `Kodi`.
2. Build command: vazio · Deploy command: `npx wrangler deploy` (usa o `wrangler.jsonc` do repositório).
3. Opcional, em Settings → Variables: `ACCESS_CODE` (limita o uso do repasse) e `DEFAULT_MODEL`.

## Cloudflare Pages (endereço `pages.dev`)
Útil quando a rede (trabalho, escola) bloqueia `workers.dev`. É o mesmo código, publicado como Pages:
1. Workers & Pages → Create → Pages → Connect to Git → repositório `Kodi`.
2. Build command: `cp worker.js public/_worker.js` · Build output directory: `public`.
3. Depois de publicar, em Supabase → Authentication → URL Configuration, adicione o novo endereço em Redirect URLs (para o login com conta e com Google).
O arquivo `public/_routes.json` faz só `/relay/*` e `/api/*` passarem pelo Worker; o resto sai direto dos arquivos.

## Rodar no computador (inclui a aba Claude Code)
```bash
cp config.example.json config.json
./instalar.sh        # Ubuntu, Node 18+
```
Abre em `http://127.0.0.1:3434`.
