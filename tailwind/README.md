# CSS do site (Tailwind estático)

As páginas carregam `assets/css/tailwind.css`, gerado aqui. Antes elas
carregavam `cdn.tailwindcss.com` em runtime (sem SRI, sem versão fixa).

```bash
cd Site/tailwind
npm install     # só na primeira vez (tailwindcss 3.4.17 + plugins forms e container-queries)
npm run build   # regenera ../assets/css/tailwind.css
```

Mudou uma classe, um token em `tailwind.config.js` ou criou uma página? Rode o
build e commite o CSS gerado. O `<link>` do Tailwind fica por último no `<head>`
de propósito: o CDN injetava o estilo no fim, então os utilitários vencem
`theme.css` e os `<style>` da página.

Cada página também tem um `<meta http-equiv="Content-Security-Policy">`. Ao
adicionar um domínio externo (script, fonte, API), ajuste a política dela.
