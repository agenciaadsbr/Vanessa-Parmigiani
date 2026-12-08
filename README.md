# LP · Organizador Financeiro Pessoal (Vanessa Parmigiani)

Página estática (HTML + CSS + JS puro), sem build. Para publicar na Vercel: suba esta pasta num repositório no GitHub e importe na Vercel (Framework preset: Other).

## Antes de publicar
- `index.html`, no início: preencha `metaPixelId` e `ga4Id` em `window.LP_CONFIG` (vazio = não carrega nada).
- Troque `https://SEU-DOMINIO/` na tag `canonical` e use a URL completa em `og:image` (ex.: `https://dominio/img/og.jpg`).
- Preço: na seção de oferta, preencha `data-price` (ex.: `R$ 47`) e, se quiser, `data-installments`. Vazio mostra a mensagem neutra.

## Botões
- Todos os botões "Quero o meu" levam ao formulário (seção #contato) e já posicionam o cursor no campo nome. Cada clique gera `cta_formulario` no dataLayer/GA4.
- O link da Kiwify (`checkoutUrl`) não aparece mais na página; a equipe envia o link pelo WhatsApp.

## Fontes
- Cormorant Garamond só nos títulos grandes (h1/h2). Textos, subtítulos, perguntas e detalhes em Poppins.

## Página do e-book 4 Pilares (`/4-pilares`)
- Arquivo `4-pilares.html`, feito sobre o mesmo visual do index. Sem formulário: os botões levam direto ao checkout da Kiwify.
- Checkout do e-book: https://pay.kiwify.com.br/XAyiBJQ (R$ 47,00 ou 2x de R$ 24,74). No `LP_CONFIG`: `checkoutUrl` (vazio = botões rolam até a oferta) e, se quiser, `whatsappDuvidas` (mostra o link "Fale com a equipe no WhatsApp"). Preço: `data-price` na seção da oferta.
- Visitas vão para `lp_visits` com `site = vanessa-4pilares`. Cada clique em comprar também grava em `lp_visits`, com `path = checkout:<botão>`; o painel separa visitas e cliques.
- O clique dispara `InitiateCheckout` (Meta) e `begin_checkout` (GA4), e as UTMs da página seguem para a Kiwify.
- As imagens `img/ebook-*.webp` são páginas reais do e-book (v14). `img/og-4pilares.jpg` é a imagem de compartilhamento.

## Páginas extras
- `/redirect`: para onde a pessoa vai depois de enviar o formulário. Se `WHATSAPP` estiver preenchido no topo do script dela, abre o WhatsApp da equipe com mensagem pronta; vazio, mostra só a confirmação.
- `/dashboard`: painel de leads (login Admin). Lê `site = vanessa-organizador` e `vanessa-4pilares`, via sessão do Supabase Auth e RLS (`pode_ver_site` + `lp_acessos`). Usuário no Auth: `admin@vanessa-organizador.adsbr.internal`. A senha não fica neste arquivo.

## Formulário e visitas (Supabase)
- Projeto Supabase **ADS BR CLIENTES** (`qxhnjzyhtllmtdrcyygi`), mesmas tabelas das outras LPs da agência.
- Cada envio do formulário grava em `public.lp_leads`: `site = vanessa-organizador`, `nome`, `whatsapp` (55 + DDD + número), `origem` (utm_source / utm_medium, `referencia` ou `direto`) e `servico = organizador-financeiro`.
- Cada visita grava em `public.lp_visits` (`site`, `referrer`, `path`). Não grava quando a página roda em localhost.
- A página usa a chave pública (publishable). O RLS só permite inserir; ler os leads exige login no painel (`pode_ver_site`).
- Opcional: `leadWebhook` envia uma cópia do lead para outra URL; `whatsappAfterLead` abre o WhatsApp depois do envio.
- O envio dispara `Lead` (Meta), `generate_lead` (GA4) e `lead_form` no dataLayer.

## Animações
GSAP 3.12.5 e ScrollTrigger ficam em `js/` (sem depender de CDN). Quem usa "reduzir movimento" no celular ou computador vê a página sem animações.

## Rastreamento
- Todos os botões de compra usam a classe `js-checkout` e levam ao checkout da Kiwify.
- Os parâmetros da URL (utm_source, utm_campaign etc.) são repassados para o checkout.
- Clique em botão dispara `InitiateCheckout` (Meta), `begin_checkout` (GA4) e `cta_checkout` no dataLayer, com o local do botão em `cta`.

## Imagens
Capturas reais da planilha de exemplo (dados fictícios), fotos da Vanessa e fotos de banco de imagens licenciadas no Freepik, em `img/`. Para trocar, mantenha os nomes `-900.webp` e `-1600.webp`.
