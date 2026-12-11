# Bonnie Kids — Site

Centralizador das redes sociais e dos links de afiliados da Bonnie Kids.
Stack do tutorial seguido (Bruno Medeiros, "MIGREI 167 SITES PARA IA E NÃO PAGO MAIS HOSPEDAGEM"): **Astro + GitHub + Cloudflare Pages (grátis)**.

## O que tem aqui

- `/` — Home: quem somos, o que fazemos, missão e objetivo, redes sociais (@casa_da_bonnie)
- `/achadinhos` — Achadinhos estilo Linktree, com abas por afiliado:
  - **Shopee** — 21 produtos reais da semana 07–13/12/2026 (ver `src/data/products.json`)
  - Mercado Livre, TikTok Shop, Amazon e Temu — "Em breve", sem produtos inventados
- Cada card Shopee usa a foto real da Shopee (`image_url`), preço, avaliação, vendas e loja, e o botão **"Ver na Shopee"** abre o **link longo de afiliado** (`s.shopee.com.br/an_redir?origin_link=...&affiliate_id=18334750465&sub_id=bonniekids----`) em nova aba. O short link também está guardado no JSON, para referência.
- Identidade visual em `assets/brand/` (logo.png, icon.png, perfil.png, capa.jpeg, folha_identidade_visual.png); o site usa `public/logo.png` e `public/icon.png`. Paleta: rosa #FF6F91, amarelo #FFD24D, verde #4DBA7D, azul #4AA6E0, laranja #FF8A5B, off-white #FFF7F2, marrom #5A3E2B. Fontes: Baloo 2 ExtraBold (títulos) e Nunito (textos), via Google Fonts.
- Rodapé em todas as páginas: "#publi · Link de afiliado — posso ganhar uma comissão, sem custo extra para você."

## Como rodar

```bash
cd ~/workspace/bonnie-kids/site
npm install
npm run dev      # http://localhost:4321
npm run build    # gera dist/
npm run preview  # prévia do build
```

Requisitos: Node.js 18+ (testado com Node v24 / npm 10).

## Como atualizar os produtos (toda semana)

1. Atualize `src/data/products.json` com os produtos da semana (a rodada de domingo já gera os dados: nome, preço, avaliação, vendas, loja, `image_url`, `short_link`, `product_link`).
2. O `link_longo` de cada produto segue o formato:
   `https://s.shopee.com.br/an_redir?origin_link=<product_link codificado>&affiliate_id=18334750465&sub_id=bonniekids----`
3. Nunca use o `product_link` puro no botão (não paga comissão) e nunca invente produto, preço ou avaliação.
4. Para um novo afiliado, basta adicionar a aba em `src/pages/achadinhos.astro` e os produtos no JSON.

## Como publicar (não feito — falta a conta da Cloudflare)

1. Criar um repositório no GitHub (conta **bonnie-kids** já existe) e subir este projeto.
2. Criar conta grátis em cloudflare.com.
3. Em Cloudflare Pages: **Pages → Connect to Git** → selecionar o repositório → **Framework Preset: Astro** → **Deploy**.
4. Cada push no GitHub redeploya o site sozinho, em menos de 1 minuto.
5. Domínio: o vídeo não explica domínio/subdomínio grátis. O site nasce num endereço grátis da Cloudflare (`*.pages.dev`); domínio próprio é decisão posterior e pode ter custo de registro.
