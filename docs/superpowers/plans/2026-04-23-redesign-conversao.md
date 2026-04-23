# Planejar Exata — Redesign para Conversão — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reestruturar o site `index.html` na ordem lógica de vendas — Problema → Solução → Prova → CTA — reescrevendo o copy do hero, adicionando 3 novas seções (Problema, Depoimentos, CTA Final) e reordenando as seções existentes.

**Architecture:** Site estático de arquivo único (`index.html`) com CSS e JS inline. Todas as alterações são neste arquivo. Sem build system. Verificação via abertura no browser.

**Tech Stack:** HTML5, CSS3 (custom properties, grid, flexbox), Font Awesome 6.5, Google Fonts (Playfair Display + Inter)

---

## Mapa de arquivos

| Arquivo | Operação |
|---------|----------|
| `index.html` | Modificar — todas as mudanças estão aqui |

### Nova ordem das seções no HTML (após implementação)
1. `#header`
2. `#inicio` (hero) — copy atualizado
3. `#problema` — **nova seção**
4. `#servicos` — movido (estava após #mvv)
5. `#diferenciais`
6. `#depoimentos` — **nova seção**
7. `#sobre` — movido (estava antes de #servicos)
8. `#mvv` — movido (estava antes de #servicos)
9. `#cta-final` — **nova seção**
10. `#contato`
11. `#footer-interno`

---

## Task 1: Atualizar hero — badge, headline, subtítulo e stats

**Files:**
- Modify: `index.html:1057–1097`

- [ ] **Step 1: Atualizar badge**

Localizar e substituir:
```
<span>Desde 2012 em Juína-MT</span>
```
Por:
```
<span>Especialistas em contabilidade para PMEs — Juína-MT</span>
```

- [ ] **Step 2: Atualizar h1 e subtítulo**

Localizar e substituir:
```
        <h1 class="hero-title" id="hero-title">
          Planejar Exata<br><span>Contabilidade</span>
        </h1>
        <h2 class="hero-subtitle">
          Mais do que contabilidade, oferecemos direção para que sua empresa cresça com clareza, organização e resultados.
        </h2>
```
Por:
```
        <h1 class="hero-title" id="hero-title">
          Contabilidade estratégica para empresas que querem <span>crescer com segurança</span>
        </h1>
        <h2 class="hero-subtitle">
          Há mais de 14 anos ajudando pequenas e médias empresas de Juína-MT a pagar menos imposto, evitar multas e tomar decisões com clareza.
        </h2>
```

- [ ] **Step 3: Atualizar stats do hero**

Localizar e substituir:
```
        <div class="hero-stats">
          <div class="hero-stat">
            <div class="hero-stat-num">+14</div>
            <div class="hero-stat-label">Anos de experiência</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">PMEs</div>
            <div class="hero-stat-label">Nosso foco</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">100%</div>
            <div class="hero-stat-label">Comprometidos</div>
          </div>
        </div>
```
Por:
```
        <div class="hero-stats">
          <div class="hero-stat">
            <div class="hero-stat-num">+14</div>
            <div class="hero-stat-label">Anos de experiência</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">PMEs</div>
            <div class="hero-stat-label">Nosso foco</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">Juína-MT</div>
            <div class="hero-stat-label">Especialistas regionais</div>
          </div>
        </div>
```

- [ ] **Step 4: Verificar no browser**

Abrir `index.html` no browser e confirmar:
- Badge lê "Especialistas em contabilidade para PMEs — Juína-MT"
- Headline lê "Contabilidade estratégica para empresas que querem crescer com segurança"
- Terceiro stat lê "Juína-MT / Especialistas regionais"

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "copy: atualiza hero com headline e stats de posicionamento"
```

---

## Task 2: Atualizar subtítulo da seção Serviços

**Files:**
- Modify: `index.html:1195`

- [ ] **Step 1: Substituir subtítulo**

Localizar e substituir:
```
        <p class="section-subtitle">Da conformidade fiscal ao crescimento estratégico — estamos com você em cada etapa.</p>
```
Por:
```
        <p class="section-subtitle">Da abertura da empresa ao planejamento tributário — cuidamos de tudo para você focar no que importa: crescer.</p>
```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "copy: atualiza subtítulo da seção de serviços"
```

---

## Task 3: Adicionar CSS para as 3 novas seções

**Files:**
- Modify: `index.html` — bloco `<style>` (antes do fechamento `</style>` na linha 1032)

- [ ] **Step 1: Inserir CSS das novas seções**

Localizar:
```
    /* ===== WHATSAPP FLUTUANTE ===== */
```

Inserir imediatamente antes dessa linha:
```css
    /* ===== PROBLEMA ===== */
    #problema {
      padding: 96px 0;
      background: var(--off-white);
    }
    .problema-header {
      text-align: center;
      margin-bottom: 56px;
    }
    .problema-header .section-subtitle {
      margin: 0 auto;
    }
    .problema-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
      margin-bottom: 48px;
    }
    .problema-card {
      background: var(--white);
      border-radius: var(--radius-lg);
      padding: 32px 24px;
      text-align: center;
      box-shadow: var(--shadow-sm);
      border-bottom: 4px solid transparent;
      transition: border-color var(--transition), box-shadow var(--transition), transform var(--transition);
    }
    .problema-card:hover {
      border-color: var(--primary);
      box-shadow: var(--shadow-md);
      transform: translateY(-4px);
    }
    .problema-icon {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: rgba(139,21,21,0.08);
      border: 2px solid rgba(139,21,21,0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 20px;
      font-size: 1.5rem;
      color: var(--primary);
    }
    .problema-card h3 {
      font-size: 1rem;
      color: var(--primary);
      margin-bottom: 10px;
    }
    .problema-card p {
      font-size: 0.88rem;
      color: var(--gray-600);
      line-height: 1.7;
    }
    .problema-cta {
      text-align: center;
    }
    @media (max-width: 900px) {
      .problema-grid { grid-template-columns: repeat(2, 1fr); }
    }
    @media (max-width: 560px) {
      .problema-grid { grid-template-columns: 1fr; }
    }

    /* ===== DEPOIMENTOS ===== */
    #depoimentos {
      padding: 96px 0;
      background: var(--off-white);
    }
    .depoimentos-header {
      text-align: center;
      margin-bottom: 56px;
    }
    .depoimentos-header .section-subtitle {
      margin: 0 auto;
    }
    .depoimentos-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 28px;
    }
    .depoimento-card {
      background: var(--white);
      border-radius: var(--radius-lg);
      padding: 36px 32px;
      box-shadow: var(--shadow-sm);
      border-top: 4px solid var(--accent);
      display: flex;
      flex-direction: column;
      gap: 16px;
      transition: box-shadow var(--transition), transform var(--transition);
    }
    .depoimento-card:hover {
      box-shadow: var(--shadow-md);
      transform: translateY(-4px);
    }
    .depoimento-stars {
      display: flex;
      gap: 4px;
      color: var(--accent);
      font-size: 0.9rem;
    }
    .depoimento-texto {
      font-size: 0.97rem;
      color: var(--gray-800);
      line-height: 1.75;
      font-style: italic;
      flex: 1;
    }
    .depoimento-autor {
      display: flex;
      flex-direction: column;
      gap: 2px;
      border-top: 1px solid var(--gray-200);
      padding-top: 16px;
    }
    .depoimento-autor strong {
      font-size: 0.92rem;
      color: var(--primary);
      font-weight: 600;
    }
    .depoimento-autor span {
      font-size: 0.8rem;
      color: var(--gray-600);
    }
    @media (max-width: 768px) {
      .depoimentos-grid { grid-template-columns: 1fr; }
    }

    /* ===== CTA FINAL ===== */
    #cta-final {
      padding: 96px 0;
      background: var(--primary-dark);
      text-align: center;
    }
    .cta-final-inner {
      max-width: 700px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 20px;
    }
    .cta-final-title {
      font-size: clamp(1.75rem, 3vw, 2.5rem);
      color: var(--white);
      line-height: 1.25;
    }
    .cta-final-sub {
      font-size: 1.05rem;
      color: rgba(255,255,255,0.8);
      line-height: 1.6;
    }
    .cta-final-btn {
      margin-top: 8px;
      font-size: 1rem;
      padding: 16px 36px;
    }

```

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "style: adiciona CSS para seções Problema, Depoimentos e CTA Final"
```

---

## Task 4: Adicionar seção Problema e mover Serviços para antes de Sobre

Esta task faz duas coisas em conjunto para manter o HTML consistente: insere a nova seção `#problema` logo após o hero e move o bloco `#servicos` para logo após `#problema`.

**Files:**
- Modify: `index.html:1099–1261` (região entre #inicio e #diferenciais)

- [ ] **Step 1: Inserir seção Problema após o fechamento do hero**

Localizar (o comentário que abre a seção Sobre):
```
  <!-- SOBRE -->
  <section id="sobre" aria-labelledby="sobre-title">
```

Inserir imediatamente antes:
```html
  <!-- PROBLEMA -->
  <section id="problema" aria-labelledby="problema-title">
    <div class="container">
      <div class="problema-header fade-in">
        <span class="section-tag">Sua realidade</span>
        <h2 class="section-title" id="problema-title">Você está pagando mais imposto do que deveria?</h2>
        <p class="section-subtitle">Muitos empresários perdem dinheiro todo mês sem saber. Veja se você se identifica:</p>
      </div>
      <div class="problema-grid">
        <div class="problema-card fade-in">
          <div class="problema-icon">
            <i class="fa-solid fa-file-invoice-dollar" aria-hidden="true"></i>
          </div>
          <h3>Imposto alto demais</h3>
          <p>Sem planejamento tributário, sua empresa paga mais do que é obrigada por lei.</p>
        </div>
        <div class="problema-card fade-in">
          <div class="problema-icon">
            <i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i>
          </div>
          <h3>Medo de fiscalização</h3>
          <p>Multas e autuações que surgem do nada por erros que poderiam ter sido evitados.</p>
        </div>
        <div class="problema-card fade-in">
          <div class="problema-icon">
            <i class="fa-solid fa-clock" aria-hidden="true"></i>
          </div>
          <h3>Tempo perdido com burocracia</h3>
          <p>Horas gastas com obrigações fiscais que deveriam ser investidas no seu negócio.</p>
        </div>
        <div class="problema-card fade-in">
          <div class="problema-icon">
            <i class="fa-solid fa-chart-line" aria-hidden="true"></i>
          </div>
          <h3>Decisões no escuro</h3>
          <p>Sem números confiáveis, é difícil saber se o negócio está realmente lucrando.</p>
        </div>
      </div>
      <div class="problema-cta fade-in">
        <a href="https://wa.me/556635663698" class="btn-primary" target="_blank" rel="noopener noreferrer">
          <i class="fa-brands fa-whatsapp" aria-hidden="true"></i> Resolva isso agora
        </a>
      </div>
    </div>
  </section>

```

- [ ] **Step 2: Mover bloco #servicos para depois de #problema (antes de #sobre)**

O bloco `#servicos` atualmente começa com `<!-- SERVIÇOS -->` e vai até o `</section>` antes de `<!-- DIFERENCIAIS -->` (linhas ~1190–1261 do original).

**Recortar** o bloco completo (do comentário ao `</section>` fechador):
```
  <!-- SERVIÇOS -->
  <section id="servicos" aria-labelledby="servicos-title">
    ... (todo o conteúdo interno) ...
  </section>
```

**Colar** imediatamente antes de `<!-- SOBRE -->` — que agora virá depois de `<!-- PROBLEMA -->`.

Resultado esperado da ordem dos comentários HTML:
```
<!-- HERO -->
<!-- PROBLEMA -->
<!-- SERVIÇOS -->    ← movido aqui
<!-- SOBRE -->
<!-- MISSÃO VISÃO VALORES -->
<!-- DIFERENCIAIS -->
<!-- CONTATO -->
```

- [ ] **Step 3: Verificar no browser**

Confirmar que a ordem visual é: Hero → "Você está pagando mais imposto..." → cards de serviço → seção Sobre

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: adiciona seção Problema e reposiciona Serviços antes de Sobre"
```

---

## Task 5: Adicionar seção Depoimentos após Diferenciais

**Files:**
- Modify: `index.html` — após `</section>` de `#diferenciais`, antes de `<!-- CONTATO -->`

- [ ] **Step 1: Inserir seção Depoimentos**

Localizar:
```
  <!-- CONTATO -->
  <section id="contato" aria-labelledby="contato-title">
```

Inserir imediatamente antes:
```html
  <!-- DEPOIMENTOS -->
  <section id="depoimentos" aria-labelledby="depoimentos-title">
    <div class="container">
      <div class="depoimentos-header fade-in">
        <span class="section-tag">O que dizem nossos clientes</span>
        <h2 class="section-title" id="depoimentos-title">Quem confia na Planejar Exata</h2>
        <p class="section-subtitle">Avaliações reais de clientes no Google</p>
      </div>
      <div class="depoimentos-grid">
        <div class="depoimento-card fade-in">
          <div class="depoimento-stars" aria-label="5 estrelas">
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
          </div>
          <p class="depoimento-texto">"Ótimo atendimento, eficiência e qualidade. Super recomendo!"</p>
          <div class="depoimento-autor">
            <strong>Sabrina Ávila</strong>
            <span>via Google Reviews</span>
          </div>
        </div>
        <div class="depoimento-card fade-in">
          <div class="depoimento-stars" aria-label="5 estrelas">
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
          </div>
          <p class="depoimento-texto">"Escritório de responsabilidade e comprometidos em desempenhar um serviço de consultoria sem igual na região."</p>
          <div class="depoimento-autor">
            <strong>Marcos Thomas</strong>
            <span>via Google Reviews</span>
          </div>
        </div>
        <div class="depoimento-card fade-in">
          <div class="depoimento-stars" aria-label="5 estrelas">
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
          </div>
          <p class="depoimento-texto">"Comprometimento individual a um esforço conjunto — isso é o que faz um time funcionar, uma empresa funcionar."</p>
          <div class="depoimento-autor">
            <strong>Katia Geller</strong>
            <span>via Google Reviews</span>
          </div>
        </div>
        <div class="depoimento-card fade-in">
          <div class="depoimento-stars" aria-label="5 estrelas">
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            <i class="fa-solid fa-star" aria-hidden="true"></i>
          </div>
          <p class="depoimento-texto">"Equipe maravilhosa, ótimos profissionais. Estão de parabéns!"</p>
          <div class="depoimento-autor">
            <strong>Claudia Rosa</strong>
            <span>via Google Reviews</span>
          </div>
        </div>
      </div>
    </div>
  </section>

```

- [ ] **Step 2: Verificar no browser**

Confirmar que após Diferenciais aparecem os 4 depoimentos com estrelas douradas, borda superior dourada e texto em itálico.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: adiciona seção Depoimentos com 4 avaliações reais do Google"
```

---

## Task 6: Mover Sobre e MVV para depois de Depoimentos

Atualmente `#sobre` e `#mvv` estão entre `#servicos` e `#diferenciais`. Precisam ir para depois de `#depoimentos`.

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Recortar bloco #sobre + #mvv**

Localizar e recortar o bloco completo desde o comentário até o fechamento da seção MVV:
```
  <!-- SOBRE -->
  <section id="sobre" ...>
    ...
  </section>

  <!-- MISSÃO VISÃO VALORES -->
  <section id="mvv" ...>
    ...
  </section>
```

- [ ] **Step 2: Colar após o fechamento de #depoimentos**

Colar imediatamente após o `</section>` de `#depoimentos` e antes de `<!-- CONTATO -->`.

Resultado esperado da ordem dos comentários:
```
<!-- HERO -->
<!-- PROBLEMA -->
<!-- SERVIÇOS -->
<!-- DIFERENCIAIS -->
<!-- DEPOIMENTOS -->
<!-- SOBRE -->              ← movido aqui
<!-- MISSÃO VISÃO VALORES --> ← movido aqui
<!-- CONTATO -->
```

- [ ] **Step 3: Verificar no browser**

Scroll completo: Hero → Problema → Serviços → Diferenciais → Depoimentos → Sobre → Missão/Visão/Valores → Contato

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "refactor: move seções Sobre e MVV para depois dos Depoimentos"
```

---

## Task 7: Adicionar seção CTA Final antes de Contato

**Files:**
- Modify: `index.html` — antes de `<!-- CONTATO -->`

- [ ] **Step 1: Inserir seção CTA Final**

Localizar:
```
  <!-- CONTATO -->
  <section id="contato" aria-labelledby="contato-title">
```

Inserir imediatamente antes:
```html
  <!-- CTA FINAL -->
  <section id="cta-final" aria-labelledby="cta-final-title">
    <div class="container">
      <div class="cta-final-inner fade-in">
        <h2 class="cta-final-title" id="cta-final-title">Pronto para pagar menos imposto e crescer com segurança?</h2>
        <p class="cta-final-sub">Fale agora com um especialista da Planejar Exata. Atendimento sem compromisso.</p>
        <a href="https://wa.me/556635663698" class="btn-primary cta-final-btn" target="_blank" rel="noopener noreferrer">
          <i class="fa-brands fa-whatsapp" aria-hidden="true"></i> Fale com um especialista agora
        </a>
      </div>
    </div>
  </section>

```

- [ ] **Step 2: Verificar no browser**

Confirmar que a seção bordeaux escura aparece antes do mapa de contato, com headline branca e botão dourado.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: adiciona seção CTA Final antes do Contato"
```

---

## Task 8: Atualizar navegação (header e footer)

**Files:**
- Modify: `index.html` — nav do header (linha ~1046) e nav do footer (~1413)

- [ ] **Step 1: Atualizar menu do header**

Localizar:
```
          <li><a href="#sobre">Sobre</a></li>
          <li><a href="#servicos">Serviços</a></li>
          <li><a href="#diferenciais">Diferenciais</a></li>
          <li><a href="#contato">Contato</a></li>
```

Substituir por:
```
          <li><a href="#sobre">Sobre</a></li>
          <li><a href="#servicos">Serviços</a></li>
          <li><a href="#depoimentos">Depoimentos</a></li>
          <li><a href="#contato">Contato</a></li>
```

- [ ] **Step 2: Atualizar links de navegação do footer**

Localizar:
```
            <a href="#inicio">Início</a>
            <a href="#sobre">Sobre nós</a>
            <a href="#mvv">Missão e valores</a>
            <a href="#servicos">Serviços</a>
            <a href="#diferenciais">Diferenciais</a>
            <a href="#contato">Contato</a>
```

Substituir por:
```
            <a href="#inicio">Início</a>
            <a href="#servicos">Serviços</a>
            <a href="#diferenciais">Diferenciais</a>
            <a href="#depoimentos">Depoimentos</a>
            <a href="#sobre">Sobre nós</a>
            <a href="#contato">Contato</a>
```

- [ ] **Step 3: Verificar no browser**

- Clicar em "Depoimentos" no menu — deve rolar até a seção correta
- Verificar todos os outros links de navegação ainda funcionam
- Testar menu mobile (hamburger)

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: atualiza navegação header e footer com link para Depoimentos"
```

---

## Self-Review

### Cobertura do spec
- ✅ Hero: headline, subtítulo, badge, stats — Task 1
- ✅ Serviços: subtítulo — Task 2
- ✅ CSS novas seções — Task 3
- ✅ Seção Problema — Task 4
- ✅ Reordenar Serviços — Task 4
- ✅ Seção Depoimentos (4 reviews reais) — Task 5
- ✅ Mover Sobre + MVV — Task 6
- ✅ Seção CTA Final — Task 7
- ✅ Navegação header + footer — Task 8
- ✅ Pendências documentadas no spec (número de clientes, software de gestão)

### Consistência de classes
- `.problema-*` definidas em Task 3, usadas em Task 4 ✅
- `.depoimento-*` definidas em Task 3, usadas em Task 5 ✅
- `.cta-final-*` definidas em Task 3, usadas em Task 7 ✅
- `.btn-primary` já existe no CSS base — reutilizada nas novas seções ✅
- `.fade-in` já existe e o IntersectionObserver existente captura automaticamente ✅
