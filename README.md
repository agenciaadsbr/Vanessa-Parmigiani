# LP · Organizador Financeiro Pessoal (Vanessa Parmigiani)

Página estática (HTML + CSS + JS puro), sem build. Para publicar na Vercel: suba esta pasta num repositório no GitHub e importe na Vercel (Framework preset: Other).

## Antes de publicar
- `index.html`, no início: preencha `metaPixelId` e `ga4Id` em `window.LP_CONFIG` (vazio = não carrega nada).
- Troque `https://SEU-DOMINIO/` na tag `canonical` e use a URL completa em `og:image` (ex.: `https://dominio/img/og.jpg`).
- Preço: na seção de oferta, preencha `data-price` (ex.: `R$ 47`) e, se quiser, `data-installments`. Vazio mostra a mensagem neutra.

## Formulário (nome e WhatsApp)
- Em `LP_CONFIG.leadWebhook`, coloque a URL que recebe os contatos (CRM, Power Dash, Make, n8n etc.). A página envia um POST em JSON com `nome`, `whatsapp` (com 55 na frente), `produto`, `origem`, `pagina`, `utm` e `data`.
- Opcional: `whatsappAfterLead` com o número da Vanessa (ex.: `5551999999999`) para abrir o WhatsApp depois do envio.
- Sem webhook, o formulário avisa que está em teste e não finge que enviou.
- O envio dispara `Lead` (Meta), `generate_lead` (GA4) e `lead_form` no dataLayer.

## Animações
GSAP 3.12.5 e ScrollTrigger ficam em `js/` (sem depender de CDN). Quem usa "reduzir movimento" no celular ou computador vê a página sem animações.

## Rastreamento
- Todos os botões de compra usam a classe `js-checkout` e levam ao checkout da Kiwify.
- Os parâmetros da URL (utm_source, utm_campaign etc.) são repassados para o checkout.
- Clique em botão dispara `InitiateCheckout` (Meta), `begin_checkout` (GA4) e `cta_checkout` no dataLayer, com o local do botão em `cta`.

## Imagens
Capturas reais da planilha de exemplo (dados fictícios), fotos da Vanessa e fotos de banco de imagens licenciadas no Freepik, em `img/`. Para trocar, mantenha os nomes `-900.webp` e `-1600.webp`.
