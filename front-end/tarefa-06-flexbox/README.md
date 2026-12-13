# Tarefa 6 — Flexbox: Stand de Carros

Página de um stand de carros feita com HTML e CSS externo para praticar **Flexbox**, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- Estrutura completa: `<!DOCTYPE html>`, `html`, `head` com `meta charset`, `title` e `link` para o CSS externo.
- `header` com o título da página e link "Sobre Nós".
- `main` com `.carros-container` em Flexbox e 3 carros, cada um numa `div` com `h2`, `img` e `p`.
- `footer` com contacto e direitos de autor.
- `.carros-container` com `display: flex`, `justify-content`, `align-items`, `flex-wrap` e `gap`.
- Cartões com largura fixa de 300px e imagens com `object-fit: cover` para não deformarem.

## Estrutura

```
tarefa-06-flexbox/
├── index.html
├── style.css
└── README.md
```

A entrega na plataforma é só `index.html` + `style.css` (ou um `.zip` com os dois).

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
3. Reduzir a largura da janela para ver os cartões a passar para a linha seguinte (`flex-wrap`).

## Defesa rápida

- `justify-content` alinha no eixo principal; `align-items`, no eixo cruzado.
- Sem `flex-wrap: wrap`, os cartões ficam numa linha, encolhem e depois transbordam.
- Com `flex-wrap: wrap`, quando os cartões já não cabem, passam para a linha seguinte.
- `gap` evita margens soltas e espaço a mais nas pontas.
- `box-sizing: border-box` faz padding e border contarem dentro da largura.
- Rodapé sempre em baixo: `body` em `flex-direction: column` com `min-height: 100vh` e `main` com `flex: 1` a ocupar o espaço que sobra.
- As imagens vêm do Wikimedia Commons, por isso a página precisa de internet para as mostrar.

## Tecnologias

HTML5 · CSS3 (Flexbox)
