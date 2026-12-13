# Tarefa 7 — Design Responsivo

Loja de produtos feita com HTML e CSS externo para praticar **design responsivo**, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- `header` com o título da loja e `nav` com links para as secções.
- Secção `.produtos` com 4 produtos, cada um com imagem, nome, descrição e preço.
- `footer` com informações de contacto.
- Em ecrãs grandes, os produtos ficam em várias colunas com Flexbox e `flex-wrap`.
- Media query `@media (max-width: 600px)`: em ecrãs pequenos os produtos empilham numa única coluna, o menu fica vertical e a fonte e os espaçamentos diminuem.
- Meta tag `viewport` para a página se adaptar ao telemóvel.

## Estrutura

```
tarefa-07-design-responsivo/
├── index.html
├── style.css
└── README.md
```

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
3. Reduzir a largura da janela para menos de 600px e ver os produtos a empilhar numa coluna.

## Defesa rápida

- A media query é a regra que muda o CSS conforme a largura do ecrã: `@media (max-width: 600px)` só aplica os estilos lá dentro em ecrãs até 600px.
- 600px é o **breakpoint**, o ponto onde o layout muda.
- Sem a meta tag `viewport`, o telemóvel mostra a página como se fosse um ecrã grande encolhido, e a media query não funciona como esperado.
- No ecrã pequeno, `flex-direction: column` muda os produtos de linha para coluna.

## Tecnologias

HTML5 · CSS3 (Flexbox e media queries)
