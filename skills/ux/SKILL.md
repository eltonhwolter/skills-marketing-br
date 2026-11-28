---
name: ux
description: "Guia completo de UI/UX design para web e mobile. Use esta skill SEMPRE que o usuário pedir para criar, melhorar, revisar ou corrigir qualquer interface: landing page, página de vendas, dashboard, app mobile, componente UI, formulário, navegação, ou layout responsivo. Dispare também quando o usuário mencionar 'design', 'UI', 'UX', 'acessibilidade', 'responsivo', 'mobile-first', 'dark mode', 'paleta de cores', 'tipografia', 'espaçamento', 'animação', 'micro-interação', 'touch target', 'WCAG', 'contraste', 'hierarquia visual', 'design system', 'glassmorphism', 'neumorphism', 'minimalism', 'brutalism', ou qualquer estilo visual. Use mesmo que o usuário não peça explicitamente — se a tarefa envolve como algo PARECE, FUNCIONA ou é INTERAGIDO pelo usuário, esta skill deve ser usada. Cobre landing pages, páginas de vendas, dashboards, e-commerce, SaaS, portfólios, blogs, apps mobile, e qualquer interface web ou mobile."
---

# UX — Design Intelligence para Web e Mobile

Guia de design profissional para interfaces web e mobile. Contém diretrizes de acessibilidade, estilos visuais, paletas de cor, tipografia, animações, formulários, navegação e performance — baseado em Apple HIG, Material Design, WCAG 2.2, Nielsen Norman Group e as melhores práticas de 2026.

## Quando Usar

**Sempre que a tarefa muda como algo PARECE, FUNCIONA ou é INTERAGIDO pelo usuário.**

Exemplos: criar landing pages, melhorar UI de apps, revisar acessibilidade, escolher paleta de cores, definir tipografia, criar componentes, melhorar formulários, otimizar navegação mobile, implementar dark mode, criar design systems.

---

## Processo de Design

### 1. Analise os Requisitos

Antes de qualquer código, extraia:

- **Tipo de produto**: Landing page, SaaS, e-commerce, dashboard, portfolio, blog, app mobile
- **Público-alvo**: Faixa etária, contexto de uso, dispositivo principal
- **Palavras-chave de estilo**: minimalista, elegante, vibrante, corporativo, playful, dark, luxo
- **Stack tecnológica**: React, Next.js, Vue, Tailwind, React Native, Flutter, HTML/CSS puro

### 2. Defina o Design System

Antes de construir, defina estas 5 dimensões:

**Paleta de Cores** (4-6 cores nomeadas com hex):
- Primary, Secondary, Accent, Background, Surface, Text
- Variantes para dark mode (cores dessaturadas, não invertidas)
- Tokens semânticos: `--color-primary`, `--color-error`, `--color-surface`

**Tipografia** (2-3 fontes com papéis claros):
- Display: fonte com personalidade para títulos (usada com moderação)
- Body: fonte complementar e legível para texto corrido
- Utility: para captions, dados, labels (opcional)
- Escala tipográfica consistente: 12 / 14 / 16 / 18 / 24 / 32 / 48

**Layout**:
- Sistema de espaçamento em múltiplos de 4/8px
- Breakpoints: 375 (mobile) / 768 (tablet) / 1024 (desktop) / 1440 (wide)
- Max-width para conteúdo: 1200-1400px

**Efeitos**:
- Sombras, blur, border-radius alinhados ao estilo escolhido
- Escala de elevação: cards < modals < dropdowns

**Assinatura Visual**:
- O elemento único que torna este design memorável
- Não é decoração — deve incorporar o briefing

### 3. Construa com as Diretrizes Abaixo

Use as checklists por prioridade (1 = mais crítico).

---

## Diretrizes por Prioridade

### Prioridade 1: Acessibilidade (CRITICAL)

A acessibilidade não é opcional — é a base de qualquer interface profissional.

| Regra | Padrão |
|-------|--------|
| Contraste de texto | Mínimo 4.5:1 para texto normal, 3:1 para texto grande |
| Focus states | Ring visível de 2-4px em elementos interativos |
| Alt text | Texto descritivo para imagens significativas |
| Aria-labels | Em botões só com ícone; `accessibilityLabel` em native |
| Navegação por teclado | Tab order = ordem visual; suporte completo a teclado |
| Labels de formulário | `<label>` com `for` — nunca placeholder como substituto |
| Skip links | "Pular para conteúdo principal" para usuários de teclado |
| Hierarquia de headings | h1→h6 sequencial, sem pular níveis |
| Cor não é única informação | Sempre complementar cor com ícone ou texto |
| Reduced motion | Respeitar `prefers-reduced-motion`; reduzir/desativar animações |
| Screen readers | Labels significativos, ordem lógica de leitura |
| Dynamic Type | Suportar escala de texto do sistema sem quebra de layout |

### Prioridade 2: Touch e Interação (CRITICAL)

| Regra | Padrão |
|-------|--------|
| Touch target | Mínimo 44×44pt (Apple) / 48×48dp (Material) |
| Espaçamento touch | Mínimo 8px entre alvos de toque |
| Hover vs tap | Interações primárias em click/tap — nunca depender só de hover |
| Botões em loading | Desabilitar durante operações async; mostrar spinner |
| Feedback de erro | Mensagem clara próxima ao problema |
| Cursor pointer | Em todos os elementos clicáveis (web) |
| Gestos padrão | Usar gestos da plataforma — não redefinir swipe-back, pinch-zoom |
| Feedback de press | Feedback visual em <150ms (ripple, opacity, elevation) |
| Haptic feedback | Em confirmações e ações importantes; evitar overuse |
| Safe area | Manter targets longe de notch, Dynamic Island, gesture bar |

### Prioridade 3: Performance (HIGH)

| Regra | Padrão |
|-------|--------|
| Imagens | WebP/AVIF, srcset/sizes, lazy load para não-críticas |
| Dimensões de imagem | Declarar width/height ou aspect-ratio (CLS < 0.1) |
| Font loading | `font-display: swap/optional`; preload só para fontes críticas |
| Critical CSS | Priorizar CSS above-the-fold inline ou early-loaded |
| Code splitting | Dividir por rota/feature (dynamic import, React Suspense) |
| Skeleton screens | Shimmer/skeleton em vez de spinners para operações >1s |
| Virtualizar listas | Para 50+ itens, usar virtualização |
| Debounce/throttle | Em eventos de alta frequência (scroll, resize, input) |
| Feedback de input | Manter latência de input abaixo de ~100ms |
| Offline fallback | Mensagem de estado offline e fallback básico |

### Prioridade 4: Layout e Responsivo (HIGH)

| Regra | Padrão |
|-------|--------|
| Viewport meta | `width=device-width, initial-scale=1` (nunca desabilitar zoom) |
| Mobile-first | Design mobile primeiro, depois escalar para tablet/desktop |
| Font size mínimo | 16px para body text em mobile (evita auto-zoom no iOS) |
| Comprimento de linha | Mobile 35-60 chars; desktop 60-75 chars |
| Sem scroll horizontal | Conteúdo sempre cabe na largura do viewport |
| Espaçamento | Sistema incremental de 4/8px |
| Container width | Max-width consistente no desktop (max-w-6xl / 7xl) |
| Z-index scale | Escala definida: 0 / 10 / 20 / 40 / 100 / 1000 |
| Fixed elements | Navbar/bottom bar devem reservar padding para conteúdo |
| Viewport units | Preferir `min-h-dvh` sobre `100vh` em mobile |
| Content priority | Conteúdo core primeiro em mobile; secundário escondido/foldado |
| Hierarquia visual | Estabelecer via tamanho, espaçamento, contraste — não só cor |

### Prioridade 5: Tipografia e Cor (MEDIUM)

| Regra | Padrão |
|-------|--------|
| Line-height | 1.5-1.75 para body text |
| Font pairing | Personalidades de heading/body devem complementar-se |
| Font scale | Escala consistente (12 / 14 / 16 / 18 / 24 / 32) |
| Weight hierarchy | Bold headings (600-700), Regular body (400), Medium labels (500) |
| Color tokens | Tokens semânticos (`--primary`, `--error`, `--surface`) — nunca hex raw |
| Dark mode | Variantes dessaturadas/mais claras, não cores invertidas |
| Pares acessíveis | Foreground/background ≥ 4.5:1 (AA) ou 7:1 (AAA) |
| Truncation | Preferir wrap sobre truncamento; quando truncar, usar ellipsis + tooltip |
| Tabular figures | Números monospace para colunas de dados, preços, timers |
| Whitespace | Usar whitespace intencionalmente para agrupar e separar |

### Prioridade 6: Animação (MEDIUM)

| Regra | Padrão |
|-------|--------|
| Duração | 150-300ms para micro-interações; ≤400ms para transições complexas |
| Transform only | Animar apenas transform/opacity — nunca width/height/top/left |
| Loading states | Skeleton ou progress indicator quando loading > 300ms |
| Máximo | 1-2 elementos animados por view |
| Easing | ease-out para entrada, ease-in para saída; evitar linear |
| Motion com propósito | Cada animação deve expressar causa-efeito, não ser decorativa |
| Spring physics | Preferir curvas spring/physics para sensação natural |
| Exit < enter | Animações de saída 60-70% da duração de entrada |
| Stagger | Escalonar itens de lista/grid em 30-50ms por item |
| Interruptível | Animações devem ser interrompíveis por gesto/tap |
| Sem bloqueio | Nunca bloquear input durante animação |
| Scale feedback | Scale sutil (0.95-1.05) no press de cards/botões |

### Prioridade 7: Formulários e Feedback (MEDIUM)

| Regra | Padrão |
|-------|--------|
| Labels visíveis | Label por input — nunca placeholder como substituto |
| Erro próximo | Erro abaixo do campo relacionado |
| Submit feedback | Loading → success/error no submit |
| Required | Marcar campos obrigatórios (asterisco) |
| Empty states | Mensagem útil + ação quando sem conteúdo |
| Toast dismiss | Auto-dismiss em 3-5s |
| Confirmação | Confirmar antes de ações destrutivas |
| Helper text | Texto auxiliar persistente abaixo de inputs complexos |
| Disabled | Opacidade reduzida (0.38-0.5) + cursor change + atributo semântico |
| Progressive disclosure | Revelar opções complexas progressivamente |
| Inline validation | Validar on blur, não on keystroke |
| Input type | Tipos semânticos (email, tel, number) para teclado correto |
| Password toggle | Show/hide para campos de senha |
| Autofill | `autocomplete` / `textContentType` para autofill do sistema |
| Undo | Permitir undo para ações destrutivas ("Desfazer exclusão") |
| Error clarity | Erro deve dizer CAUSA + COMO CORRIGIR |
| Focus management | Após erro de submit, auto-focus no primeiro campo inválido |

### Prioridade 8: Navegação (HIGH)

| Regra | Padrão |
|-------|--------|
| Bottom nav | Máximo 5 itens; labels + ícones |
| Back behavior | Navegação de volta previsível; preservar scroll/estado |
| Deep linking | Telas-chave devem ser acessíveis via deep link |
| iOS tab bar | Bottom Tab Bar para navegação top-level |
| Android top bar | Top App Bar com ícone de navegação |
| Ícone + texto | Itens de navegação devem ter ambos |
| Estado ativo | Localização atual destacada visualmente |
| Modal escape | Modais devem ter affordance clara de fechar; swipe-down em mobile |
| State preservation | Voltar deve restaurar scroll, filtros, input |
| Gesture nav | Suportar gestos do sistema (swipe-back iOS, predictive back Android) |
| Adaptive nav | Telas ≥1024px preferem sidebar; small screens usam bottom/top nav |

---

## Estilos Visuais — Guia de Escolha

Cada estilo tem um contexto ideal. Não misture estilos no mesmo nível de hierarquia.

| Estilo | Ideal Para | Características | Evitar Se |
|--------|-----------|-----------------|-----------|
| **Minimalism** | SaaS, portfolios, ferramentas | Muito whitespace, tipografia forte, cores limitadas | Precisa de impacto visual forte |
| **Glassmorphism** | Dashboards, fintech, apps modernos | Blur de fundo, transparência, bordas suaves | Precisa de alto contraste |
| **Neumorphism** | Calculadoras, controles, settings | Sombras sutis in/out, sensação tátil | Precisa de acessibilidade estrita |
| **Brutalism** | Portfolios criativos, agencies | Typography bold, cores cruas, layouts quebrados | Público corporativo/conservador |
| **Claymorphism** | Apps infantis, educação, casual | Formas 3D soft, gradientes suaves, sombras | Interfaces de dados/enterprise |
| **Flat Design** | Enterprise, productivity, e-commerce | Sem sombras, cores sólidas, ícones simples | Precisa de profundidade visual |
| **Dark Mode** | Media, entertainment, dev tools | Fundos escuros, acentos vibrantes, contraste | Leitura longa de documentos |
| **Bento Grid** | Landing pages, features, pricing | Blocos organizados em grid, cards de tamanhos variados | Conteúdo muito textual |
| **Skeuomorphism** | Apps de áudio, instrumentos, nicho | Texturas realistas, metáforas físicas | Interfaces modernas/rápidas |

### Princípio de Design Distintivo

Evite os 3 defaults que dominam interfaces AI-geradas:
1. Fundo cream (#F4F1EA) + serif display + acento terracotta
2. Fundo near-black + acento acid-green ou vermillion
3. Layout broadsheet com hairline rules e zero border-radius

Estes são legítimos para alguns briefings, mas são defaults, não escolhas. Se o briefing deixa espaço, faça algo diferente.

**Método**: Antes de construir, defina um plano compacto de design com:
- Paleta (4-6 hex nomeados)
- Tipografia (2+ fontes com papéis)
- Layout (wireframe ASCII)
- Assinatura (o elemento único memorável)

Depois revise: "alguma parte disto é o default genérico que eu produziria para qualquer briefing similar?" Se sim, revise essa parte.

---

## Landing Pages — Estrutura de Conversão

### Hero Section
O hero é uma tese — abra com a coisa mais característica do mundo do produto. Pode ser headline, imagem, animação, demo ao vivo, momento interativo. Seja deliberado: "número grande + label pequeno + stats + gradient accent" é a resposta template.

### Estrutura Recomendada

1. **Hero**: Headline principal + sub-headline + CTA primário + prova visual
2. **Social Proof**: Logos de clientes, números de usuários, reviews
3. **Problem/Solution**: Dor do público → como o produto resolve
4. **Features/Benefits**: 3-6 features com ícones e copy conciso
5. **How it Works**: Processo em 3-4 passos
6. **Testimonials**: Depoimentos com foto, nome, cargo
7. **Pricing**: Planos lado a lado, destaque no recomendado
8. **FAQ**: Perguntas frequentes em accordion
9. **Final CTA**: Repetir CTA principal com urgência/escassez

### Copy que Converte

- **Headline**: Benefício principal em ≤10 palavras
- **Sub-headline**: Expandir com especificidade
- **CTA**: Verbo de ação + resultado ("Começar a vender" > "Cadastrar")
- **Botões**: Mesmo nome em todo o fluxo ("Publicar" → toast "Publicado")
- **Erros**: Explicar o que aconteceu + como corrigir — sem pedir desculpas
- **Empty states**: Convite para agir, não informação vazia

---

## Mobile — Regras Específicas

### Layout Mobile
- Safe areas respeitadas para headers, tab bars, CTAs fixos
- System bar clearance para status/navigation bars
- Spacing rhythm 4/8dp consistente
- Gutters adaptivos por tamanho de tela e orientação
- Scroll content nunca escondido atrás de bars fixas

### Ícones e Assets
- **Nunca usar emoji como ícones estruturais** — usar SVG (Lucide, Heroicons, Material Icons)
- Ícones vetoriais que escalam e suportam theming
- Sizing consistente via design tokens (icon-sm, icon-md=24pt, icon-lg)
- Stroke width consistente dentro do mesmo nível visual
- Filled vs outline: um estilo por nível de hierarquia
- Contraste de ícones: 4.5:1 para elementos pequenos, 3:1 para glifos maiores

### Interação Mobile
- Feedback de tap claro (ripple/opacity/elevation) em 80-150ms
- Animações micro em 150-300ms com easing nativo
- Disabled state visualmente claro e não-interativo
- Focus order do screen reader = ordem visual
- Gestos sem conflito: um gesto primário por região

### Light/Dark Mode
- Contraste de texto primário ≥ 4.5:1 em ambos os modos
- Contraste secundário ≥ 3:1
- Dividers/borders visíveis em ambos os temas
- Scrim de modal 40-60% black para legibilidade
- Testar ambos os temas antes de entregar

---

## Charts e Data Viz

| Regra | Padrão |
|-------|--------|
| Tipo de chart | Tendência→line, comparação→bar, proporção→pie/donut |
| Cores acessíveis | Evitar pares red/green; usar padrões além de cor |
| Legends | Sempre visíveis, próximas ao chart |
| Tooltips | Hover (web) ou tap (mobile) com valores exatos |
| Axis labels | Unidades legíveis, sem rotação em mobile |
| Responsive | Simplificar em telas menores (horizontal bar, menos ticks) |
| Empty state | "Sem dados ainda" + orientação, nunca chart vazio |
| Loading | Skeleton/shimmer enquanto carrega dados |
| ≤5 categorias | Para pie/donut; >5 usar bar chart |
| Touch targets | Elementos interativos ≥44pt de área de tap |
| Direct labeling | Para datasets pequenos, labels diretos no chart |

---

## Anti-Patterns — O que NÃO Fazer

| Anti-Pattern | Problema | Solução |
|-------------|----------|---------|
| Emoji como ícones | Inconsistente entre plataformas, sem theming | SVG icons |
| Placeholder como label | Desaparece ao digitar, falha de acessibilidade | Label visível + placeholder |
| Cor como única informação | Inacessível para daltônicos | Cor + ícone + texto |
| Hover-only interaction | Não funciona em mobile | Click/tap como primário |
| Remover focus rings | Inacessível para teclado | Focus ring visível 2-4px |
| Animar width/height | Causa reflow, jank | Usar transform/opacity |
| Scroll horizontal em mobile | UX quebrada | Conteúdo cabe no viewport |
| Gray-on-gray text | Baixo contraste, difícil leitura | Contraste ≥ 4.5:1 |
| Hex hardcoded | Impossível manter/tematizar | Semantic color tokens |
| Erros só no topo | Usuário não acha o campo | Erro próximo ao campo |
| Desabilitar zoom | Falha de acessibilidade | Nunca usar `maximum-scale=1` |
| Animação decorativa | Sem propósito, distrai | Animação com causa-efeito |
| Modal para navegação | Quebra o fluxo do usuário | Modais para ações, não nav |
| Fixed px widths | Não responsivo | Fluid widths + max-width |
| Texto < 12px body | Ilegível | Mínimo 16px body em mobile |

---

## Checklist Pré-Entrega

Antes de entregar qualquer interface, verificar:

### Visual
- [ ] Sem emojis como ícones (usar SVG)
- [ ] Ícones de uma família/estilo consistente
- [ ] Assets de marca oficiais com proporções corretas
- [ ] Press states sem shift de layout
- [ ] Tokens semânticos de tema usados consistentemente

### Interação
- [ ] Todos os elementos tappable com feedback visual
- [ ] Touch targets ≥ 44×44pt (iOS) / 48×48dp (Android)
- [ ] Micro-interações em 150-300ms
- [ ] Disabled states claros e não-interativos
- [ ] Screen reader focus order = visual order

### Acessibilidade
- [ ] Contraste texto primário ≥ 4.5:1 (light e dark)
- [ ] Contraste texto secundário ≥ 3:1
- [ ] Todas as imagens/ícones com labels de acessibilidade
- [ ] Formulários com labels, hints, mensagens de erro claras
- [ ] Cor nunca como único indicador
- [ ] Suporte a reduced motion e dynamic type

### Layout
- [ ] Safe areas respeitadas
- [ ] Testado em phone pequeno, grande e tablet (portrait + landscape)
- [ ] Gutters adaptativos por device size
- [ ] Sistema de espaçamento 4/8px mantido
- [ ] Texto legível em telas maiores (sem edge-to-edge)

### Performance
- [ ] Imagens otimizadas (WebP/AVIF, lazy load)
- [ ] Skeleton screens para loading > 1s
- [ ] CLS < 0.1 (dimensões reservadas para conteúdo async)
- [ ] Code splitting por rota
- [ ] Fontes com font-display: swap

---

## Números-Chave — Referência Rápida

### Layout
- Touch target mínimo: 44×44pt (iOS) / 48×48dp (Android)
- Espaçamento entre targets: ≥ 8px
- Body text mínimo: 16px mobile
- Line-height body: 1.5-1.75
- Comprimento de linha: 60-75 chars desktop, 35-60 mobile
- Max container: 1200-1440px

### Interação
- Feedback de tap: < 150ms
- Micro-interação: 150-300ms
- Transição complexa: ≤ 400ms
- Toast auto-dismiss: 3-5s
- Input latency target: < 100ms

### Acessibilidade
- Contraste texto normal: ≥ 4.5:1 (AA)
- Contraste texto grande: ≥ 3:1
- Contraste AAA: ≥ 7:1
- Focus ring: 2-4px
- Disabled opacity: 0.38-0.5

### Performance
- CLS: < 0.1
- LCP: < 2.5s
- FID/INP: < 200ms
- Skeleton trigger: após 300ms
- Frame budget (60fps): ~16ms
