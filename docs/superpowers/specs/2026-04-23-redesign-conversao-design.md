# Design: Redesign para Conversão — Planejar Exata Contabilidade

**Data:** 2026-04-23
**Abordagem escolhida:** Opção B — Reestruturação de conversão
**Escopo:** Manter visual atual (bordeaux + dourado, Playfair Display + Inter). Reorganizar seções na ordem lógica de vendas. Reescrever copy. Adicionar seção Problema e Depoimentos. Adicionar CTA Final.

---

## Estrutura de seções (nova ordem)

| # | Seção | Status |
|---|-------|--------|
| 1 | Hero | Modificar copy e stats |
| 2 | Problema | Nova seção |
| 3 | Serviços | Manter estrutura, ajustar copy |
| 4 | Diferenciais | Manter, ajustar copy |
| 5 | Depoimentos | Nova seção |
| 6 | Sobre | Mover (estava antes dos serviços) |
| 7 | Missão/Visão/Valores | Mover (estava antes dos serviços) |
| 8 | CTA Final | Nova seção |
| 9 | Contato | Manter |
| 10 | Footer | Manter |

---

## 1. Hero

**Badge:** "Especialistas em contabilidade para PMEs — Juína-MT"

**Headline (h1):**
> Contabilidade estratégica para empresas que querem crescer com segurança

**Subtítulo:**
> Há mais de 14 anos ajudando pequenas e médias empresas de Juína-MT a pagar menos imposto, evitar multas e tomar decisões com clareza.

**Stats (3 itens):**
- `+14` Anos de experiência
- `Juína-MT` Especialistas regionais
- `PMEs` Nosso foco *(terceiro stat placeholder — substituir por número de clientes quando disponível)*

**CTAs:**
- Principal: "Falar com especialista" → `https://wa.me/556635663698`
- Secundário: "Ver serviços" → `#servicos`

**Visual:** Mantém imagem de fundo atual com overlay escuro.

---

## 2. Problema *(nova seção — id="problema")*

**Tag:** "Sua realidade"

**Título:**
> Você está pagando mais imposto do que deveria?

**Subtítulo:**
> Muitos empresários perdem dinheiro todo mês sem saber. Veja se você se identifica:

**4 cards de dor (ícone + texto):**
1. `fa-file-invoice-dollar` — **Imposto alto demais** — Sem planejamento tributário, sua empresa paga mais do que é obrigada por lei.
2. `fa-triangle-exclamation` — **Medo de fiscalização** — Multas e autuações que surgem do nada por erros que poderiam ter sido evitados.
3. `fa-clock` — **Tempo perdido com burocracia** — Horas gastas com obrigações fiscais que deveriam estar sendo investidas no seu negócio.
4. `fa-chart-line` — **Decisões no escuro** — Sem números confiáveis, é difícil saber se o negócio está realmente lucrando.

**CTA abaixo dos cards:**
> "Resolva isso agora" → `https://wa.me/556635663698`

**Visual:** Fundo off-white (`--off-white`), cards brancos com borda leve e ícone dourado. Mesmo padrão visual dos cards de serviço.

---

## 3. Serviços *(ajuste de copy)*

**Título:** "Soluções completas para o seu negócio" *(mantém)*

**Subtítulo atualizado:**
> Da abertura da empresa ao planejamento tributário — cuidamos de tudo para você focar no que importa: crescer.

**Cards (mantém estrutura 2x2):**
- Serviços de contabilidade *(mantém)*
- Assessoria contábil *(mantém)*
- Compliance *(mantém)*
- Software de gestão *(mantém por ora — decisão do cliente pendente)*

---

## 4. Diferenciais *(ajuste mínimo de copy)*

Manter estrutura atual. Ajustar subtítulo:
> "Não somos apenas prestadores de serviço — somos aliados no crescimento do seu negócio." *(já está bom, manter)*

---

## 5. Depoimentos *(nova seção — id="depoimentos")*

**Tag:** "O que dizem nossos clientes"

**Título:**
> Quem confia na Planejar Exata

**Subtítulo:**
> Avaliações reais de clientes no Google

**Grid 2x2 (4 cards):**

1. **Sabrina Ávila** — ★★★★★
   > "Ótimo atendimento, eficiência e qualidade. Super recomendo!"
   *via Google Reviews*

2. **Marcos Thomas** — ★★★★★
   > "Escritório de responsabilidade e comprometidos em desempenhar um serviço de consultoria sem igual na região."
   *via Google Reviews*

3. **Katia Geller** — ★★★★★
   > "Comprometimento individual a um esforço conjunto — isso é o que faz um time funcionar, uma empresa funcionar."
   *via Google Reviews*

4. **Claudia Rosa** — ★★★★★
   > "Equipe maravilhosa, ótimos profissionais. Estão de parabéns!"
   *via Google Reviews*

**Visual:** Fundo `--off-white`, cards brancos com sombra leve, estrelas douradas, aspas decorativas em bordeaux.

---

## 6. Sobre *(movido — sem alteração de conteúdo)*

Mesma marcação e copy atual. Apenas reposicionado após Depoimentos.

---

## 7. Missão / Visão / Valores *(movido — sem alteração)*

Mesma marcação e copy atual. Reposicionado após Sobre.

---

## 8. CTA Final *(nova seção — id="cta-final")*

**Visual:** Fundo bordeaux escuro (`--primary-dark`), padrão igual à seção Diferenciais mas sem imagem de fundo.

**Texto:**
> Pronto para pagar menos imposto e crescer com segurança?

**Subtítulo:**
> Fale agora com um especialista da Planejar Exata. Atendimento sem compromisso.

**Botão único:**
> "Fale com um especialista agora" → `https://wa.me/556635663698`

---

## 9. Contato *(mantém)*

Sem alterações.

---

## 10. Footer *(mantém)*

Sem alterações. Atualizar link de navegação para incluir `#problema` e `#depoimentos`.

---

## Navegação (header)

Adicionar links:
- "Depoimentos" → `#depoimentos`

Ordem sugerida do menu: Sobre | Serviços | Depoimentos | Contato | Fale conosco (CTA)

---

## Pendências (fora do escopo desta implementação)

- Número de clientes atendidos para o terceiro stat do hero
- Decisão final sobre o card "Software de gestão"
- Fotos reais da equipe/escritório (substituir imagens de fundo Unsplash no futuro)
