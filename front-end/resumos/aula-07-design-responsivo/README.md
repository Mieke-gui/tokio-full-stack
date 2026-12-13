# Aula 7 — Design responsivo

Resumo de estudo ligado à [Tarefa 7 — Restaurante Responsivo](../../tarefa-07-design-responsivo/), escrito com as minhas palavras.

## A ideia

Design responsivo é fazer a mesma página ficar bem em qualquer ecrã: telemóvel, tablet ou computador. O layout e o conteúdo adaptam-se à largura do ecrã, em vez de existir uma página separada para cada aparelho.

## A ferramenta central: @media

A media query aplica estilos só quando uma condição se verifica, normalmente a largura do ecrã:

```css
@media (max-width: 600px) {
  /* estes estilos só valem em ecrãs até 600px */
  .produtos {
    flex-direction: column;
  }
}
```

- `max-width: 600px` — vale **até** 600px. É o jeito de ajustar o layout para ecrãs menores.
- `min-width: 601px` — vale **a partir de** 601px. É o jeito mobile-first, de acrescentar estilos para ecrãs maiores.
- Dá para combinar com `and`: `@media (min-width: 600px) and (max-width: 800px)` vale só entre 600px e 800px.
- Também dá para testar a orientação: `@media (orientation: landscape)` é ecrã deitado.
- **Breakpoint** é o ponto de largura onde o layout muda. No exemplo, 600px.

## Meta tag viewport: o primeiro passo

Sem esta linha no `<head>`, o telemóvel finge ser um ecrã grande e encolhe a página toda. A media query até pode existir, mas o resultado não é o esperado.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `width=device-width` — a largura da página é a largura real do ecrã.
- `initial-scale=1.0` — zoom inicial de 100%, sem ampliar nem encolher.

## Unidades de medida e boas práticas

- Preferir medidas **relativas**, que se ajustam ao ecrã: `%`, `em`, `rem`, `vw`.
- `vw` é 1% da largura do ecrã: `50vw` é metade da tela.
- `em` é relativo ao tamanho da fonte do elemento pai; `rem`, ao tamanho da fonte raiz.
- Evitar larguras fixas grandes, tipo `width: 960px`: num telemóvel de 375px, transborda.
- Imagens responsivas: `img { max-width: 100%; height: auto; }` faz a imagem nunca passar do contentor.

## Mobile-first

Começar pelo telemóvel e acrescentar estilos para ecrãs maiores com `min-width`, da menor largura para a maior. A página nasce leve e rápida no aparelho mais fraco, e ganha enfeite onde há espaço.

## Flexbox e media queries

Juntos resolvem quase tudo:

- `flex-wrap: wrap` faz os itens passarem para a linha seguinte quando falta espaço.
- Dentro da media query, `flex-direction: column` muda uma linha de itens para uma coluna empilhada. Foi o que fiz na Tarefa 7 com os itens do menu.

## Perguntas de treino

1. O que faz `@media (max-width: 600px)`? E `min-width`?
2. O que é um breakpoint?
3. Para que serve a meta tag `viewport`? O que acontece sem ela?
4. Por que preferir `%`, `em` e `vw` a píxeis fixos?
5. O que significa mobile-first?
6. Como faço uma linha de cartões virar uma coluna no telemóvel?
