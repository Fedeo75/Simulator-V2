# Simulatore Macro — Vercel Deploy

## Passi per andare online

1. Carica questa cartella su GitHub (github.com/new)
2. Importa il repo su Vercel (vercel.com/new) — framework: Vite
3. Settings > Environment Variables: aggiungi ANTHROPIC_API_KEY = sk-ant-...
   (la chiave la trovi su console.anthropic.com)
4. Deployments > Redeploy
5. Il tuo URL e' pronto: https://simulatore-macro-xyz.vercel.app

## Test locale
npm install
echo ANTHROPIC_API_KEY=sk-ant-... > .env.local
npx vercel dev

## Costi: Vercel gratis, Anthropic ~0.01 USD per analisi
