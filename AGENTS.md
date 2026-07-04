# AGENTS.md — Deck Treinamento Comercial · G4 Educação

## Origem

Este deck foi gerado a partir do PPTX `Treinamento-Comercial-GE-2026.pptx` (30 slides no PowerPoint) e convertido para **35 slides HTML** reaproveitando o design system do repo `Core-Slides-G4`.

## Estrutura

```
deck-treinamento-comercial/
├── style.css                  # mesmo do Core-Slides-G4/templates
├── index.html                 # catálogo com grid 5 colunas (cards abrem em nova aba)
├── presenter.html             # modo apresentação fullscreen com iframe único
├── AGENTS.md                  # este arquivo
├── 01-capa.html
├── 02-agenda.html
├── 03-divisor-m1.html
├── 04-jornada.html
├── 05-icp.html
├── 06-dores.html
├── 07-divisor-m2.html
├── 08-pilares.html
├── 09-jornada-aluno.html
├── 10-modulos.html
├── 11-m1-governanca.html
├── 12-m2-planejamento.html
├── 13-m3-fundador.html
├── 14-m4-cultura.html
├── 15-m5-vendas.html
├── 16-m6-growth.html
├── 17-m7-ia.html
├── 18-board.html
├── 19-agenda-programa.html
├── 20-divisor-m3.html
├── 21-provocacao.html
├── 22-dor-central.html
├── 23-framework-5-passos.html
├── 24-divisor-m4.html
├── 25-obj-quote.html
├── 26-obj-01-caro.html
├── 27-obj-02-pensar.html
├── 28-obj-03-tempo.html
├── 29-obj-04-mba.html
├── 30-obj-05-bem.html
├── 31-divisor-m5.html
├── 32-mp-quote.html
├── 33-top-performers.html
├── 34-tabela-obj.html
└── 35-encerramento.html
```

## Mapeamento PPTX → HTML

| PPTX | HTML | Notas |
|------|------|-------|
| 1 — Capa | 01-capa.html | Título + meta row |
| 2 — Agenda | 02-agenda.html | 5 itens, atual "Melhores Práticas" em destaque |
| 3 — Módulo 1 + Jornada | 03-divisor + 04-jornada | Divisor dark + timeline 6 fases |
| 4 — ICP | 05-icp.html | Perfil + 4 stats |
| 5 — Dores | 06-dores.html | 2 colunas (Escala × Maturidade) |
| 6 — 5 Pilares | 08-pilares.html | 5 colunas com `lbl` italic |
| 7 — Jornada Aluno | 09-jornada-aluno.html | 3 colunas (pré/presencial/pós) |
| 8 — 7 Módulos | 10-modulos.html | Lista 7 itens |
| 9-15 — M1-M7 | 11-17 | 1 slide por módulo |
| 16 — Board | 18-board.html | Grid 2 colunas de mentores |
| 17 — Agenda 4 dias | 19-agenda-programa.html | 4 colunas |
| 18-20 — Módulo 3 | 20-23 | Divisor + quote + dor + framework 5 passos |
| 21-25 — Módulo 4 (5 objeções) | 24-30 | Divisor + quote + 5 objeções detalhadas |
| 26-28 — Módulo 5 (práticas + tabela + encerramento) | 31-35 | Divisor + quote + 6 práticas + tabela + encerramento |

## Design system

Mesmo do `Core-Slides-G4`:
- **Acento**: dourado `#B9915B` (gold-500) — máximo 1× por slide (`.eyebrow::before` é herança)
- **Tipografia**: Space Grotesk (display) + IBM Plex Sans (corpo) + IBM Plex Mono (labels)
- **Canvas**: 1600×900px fixo, escalado via JS `translate(-50%, -50%) scale(s)`
- **Footer**: `data-section` no `<article class="slide">` → eyebrow mono 11px no canto superior esquerdo
- **Dark mode**: classe `.mode-dark` no `<article class="slide">` (usado nos divisores de módulo)

## Como apresentar

### Opção 1 — Catálogo (recomendado para revisar)
1. Abrir `index.html` em qualquer browser moderno
2. Clicar em qualquer thumbnail abre o slide em **nova aba** (não precisa esperar iframes carregarem)
3. Use Ctrl/Cmd+Tab para alternar entre slides abertos

### Opção 2 — Apresentação contínua (para apresentar)
1. Abrir `index.html` e clicar no botão **▶ Apresentar do início** (canto inferior direito)
2. Abre `presenter.html` em nova janela em **fullscreen**
3. **Navegação:**
 - `→` / `Space` / `Enter` / `PageDown` — próximo slide
 - `←` / `PageUp` / `Backspace` — slide anterior
 - `Home` / `End` — primeiro / último slide
 - `H` — esconde/mostra HUD
 - `Esc` — sai da apresentação
4. Apenas **1 iframe é carregado por vez** (carrega sob demanda), evitando travar o browser com 35 iframes simultâneos

## Como regenerar / estender

- Para mudar conteúdo de um slide, editar o `.html` correspondente
- Para adicionar mais slides, copiar o template mais próximo de `Core-Slides-G4/templates/` e atualizar `index.html` (array `slides`)
- Manter `style.css` sincronizado com `Core-Slides-G4/templates/style.css` se o design system for atualizado
