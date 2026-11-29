# CartiCare — Página de Vendas

Página de vendas modelada no estilo Enzo Lourenço, com o mecanismo trocado de
"WhatsApp / pague só na entrega" para "checkout direto + garantia de 90 dias".

## Deploy

Projeto estático. A Vercel serve o `index.html` direto, sem build.

```bash
vercel          # preview
vercel --prod   # produção
```

## Antes de publicar

Trocar os dois `SEU_LINK_DE_CHECKOUT_AQUI` no `index.html`:
- 1º botão (dobra 5) → link do Kit Alívio (3 meses, R$ 397)
- 2º botão (dobra 8) → link do Kit Vida Sem Dor (6 meses, R$ 597)
