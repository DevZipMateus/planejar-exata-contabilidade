# Planejar Exata Contabilidade — Design do Site

## Visão Geral

Site institucional single-page para escritório de contabilidade fundado em 2012, localizado em Juína-MT. Público-alvo: pequenas e médias empresas da região. Tom: profissional, confiável, estratégico.

## Identidade Visual

- **Logo:** Círculo bordô com borda dourada, moedas de ouro e seta de crescimento
- **Cor primária (bordô):** `#8B1515`
- **Cor de destaque (dourado):** `#C9A020`
- **Fundo:** `#FFFFFF` (60%), bordô (30%), dourado (10%)
- **Tipografia sugerida:** Playfair Display (títulos) + Inter (corpo)

## Estrutura de Seções

1. **Header** — fixo no topo, logo + navegação âncora
2. **Hero** — fundo bordô, H1 = nome da empresa, H2 = slogan
3. **Sobre** — história desde 2012, texto narrativo
4. **Missão, Visão e Valores** — 3 cards com ícones
5. **Serviços** — contabilidade, assessoria contábil, compliance, software de gestão
6. **Diferenciais** — por que escolher a Planejar Exata
7. **Contato** — endereço, telefone, email, horário + mapa Google Maps
8. **Footer** — rodapé dinâmico MonteSite + botão flutuante WhatsApp

## Dados da Empresa

- **Telefone:** (66) 3566-3698 → WhatsApp: `556635663698`
- **Email:** manhani.marcia@gmail.com
- **Endereço:** Av. Londrina, 677 N — Sala 05, Lote 17, Quadra 42, Módulo 05 — Juína/MT
- **Horário:** Seg–Sex: 7h30–11h30 e 13h15–18h00
- **Instagram:** https://www.instagram.com/reel/DLainiSx4Dx/?igsh=MXNxdTdtZHJidDVhdA==

## Tech Stack

- HTML5 single-file (`index.html`)
- CSS inline com variáveis CSS custom properties
- JavaScript vanilla (scroll suave, animações de entrada)
- Google Fonts (Playfair Display + Inter via CDN)
- Font Awesome (ícones via CDN)
- Google Maps embed iframe
- `sitemap.xml` e `robots.txt` para SEO

## Requisitos Obrigatórios

- `lang="pt-BR"` na tag `<html>`
- Header fixo sem sobreposição da Hero
- Botão WhatsApp flutuante fixo, sem animação chamativa, href direto para `wa.me/556635663698`
- Rodapé dinâmico MonteSite: `<div id="montesite-footer-badge"></div>` + script
- Favicon = logo da empresa
- H1 na Hero = "Planejar Exata Contabilidade"
- Todas as imagens com atributo `alt`
- Contraste WCAG AA em todos os botões e estados hover
