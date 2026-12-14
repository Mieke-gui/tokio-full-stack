# Tarefa 7 — Design Responsivo

Página de um restaurante feita com HTML e CSS externo para praticar **design responsivo**: media queries e unidades relativas, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- `header` com o título da página e link "Menu Completo".
- `.menu-container` com o Menu do Dia: 3 itens, cada um com `h2`, imagem e parágrafo com descrição e preço.
- `footer` com informações de contacto.
- Unidades relativas: `rem` nas fontes e larguras, `vw` e `vh` nos espaçamentos e na altura das imagens.
- Media queries:
  - `@media (max-width: 600px)` — itens empilhados, ocupando quase toda a largura;
  - `@media (min-width: 601px) and (max-width: 1024px)` — itens lado a lado com mais espaço;
  - `@media (orientation: portrait)` e `@media (orientation: landscape)` — cor do header muda com a orientação;
  - `@media (min-resolution: 2dppx)` — fonte maior em ecrãs de alta densidade.
- Meta tag `viewport` para a página se adaptar ao telemóvel.

## Estrutura

```
tarefa-07-design-responsivo/
├── index.html
├── styles.css
└── README.md
```

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
3. Reduzir a largura da janela para ver os itens a empilhar, e rodar o telemóvel para ver a cor do header mudar.

## Defesa rápida

- A media query aplica estilos conforme o ecrã: largura com `max-width` e `min-width`, orientação com `orientation` e densidade com `min-resolution`.
- 600px e 1024px são os **breakpoints**, os pontos onde o layout muda.
- `rem` é relativo à fonte raiz, `vw` é 1% da largura do ecrã e `vh` é 1% da altura. Medidas relativas adaptam-se; píxeis fixos não.
- Sem a meta tag `viewport`, o telemóvel mostra a página como ecrã grande encolhido e as media queries falham.

## Tecnologias

HTML5 · CSS3 (Flexbox, media queries e unidades relativas)
