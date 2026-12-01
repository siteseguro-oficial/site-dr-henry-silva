# Site Dr. Henry Silva

Landing page de lentes de resina do Dr. Henry Silva (CROSP 154622), Mauá e Tatuapé.

- `index.html`: página única, sem dependências de build.
- `*.webp`: fotos dos casos (uso autorizado pelo profissional e pelos pacientes).

## Publicar
Ative o GitHub Pages em **Settings → Pages → Deploy from a branch → main / (root)**.

## Rastreamento
O formulário dispara `fbq('track','Lead')` e `gtag('event','generate_lead')` quando o pixel da Meta e o Google Analytics estiverem instalados no `<head>`.
