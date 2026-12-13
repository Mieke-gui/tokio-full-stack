# Tarefa 6 — Flexbox

Página simples feita com HTML e CSS externo para praticar **Flexbox**, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- `header`, `main` e `footer` semânticos.
- Menu horizontal com `display: flex`, `gap` e `align-items: center`.
- Contentor de cartões com `display: flex`, `justify-content`, `align-items`, `flex-wrap` e `gap`.
- Cartões com `flex: 1 1 220px` (grow, shrink, basis).
- `body` em `flex-direction: column` para o footer ficar sempre em baixo.
- `box-sizing: border-box` global.

## Estrutura

```
tarefa-06-flexbox/
├── index.html
├── css/
│   └── style.css
└── README.md
```

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
3. Reduzir a largura da janela para ver os cartões a passar para a linha seguinte (`flex-wrap`).

## Defesa rápida

- `justify-content` alinha no eixo principal; `align-items`, no eixo cruzado.
- Sem `flex-wrap: wrap`, os cartões ficam numa linha, encolhem e depois transbordam.
- `flex: 1 1 220px` significa crescer, encolher e partir de 220px.
- `gap` evita margens soltas e espaço a mais nas pontas.
- `box-sizing: border-box` faz padding e border contarem dentro da largura.

## Tecnologias

HTML5 · CSS3 (Flexbox)
