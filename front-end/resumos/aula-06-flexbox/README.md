# Aula 6 — Flexbox

Resumo de estudo ligado à [Tarefa 6 — Stand de Carros](../../tarefa-06-flexbox/), escrito com as minhas palavras.

## A ideia

Flexbox organiza itens numa linha (ou coluna) sem medidas fixas: alinha, distribui o espaço e quebra de linha quando não cabe. Substitui os truques antigos com `float` e `inline-block`.

## Contentor e itens

Quem vira flex é o **pai** (contentor); os filhos viram itens flex automaticamente.

```css
.carros-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: stretch;
  gap: 24px;
}
```

| Propriedade | O que faz |
|---|---|
| `display: flex` | Liga o Flexbox no contentor |
| `justify-content` | Alinha no eixo principal (horizontal, por padrão): `center`, `space-between`, `flex-start`... |
| `align-items` | Alinha no eixo cruzado (vertical): `center`, `stretch`... |
| `flex-wrap: wrap` | Quando não cabe, o item passa para a linha seguinte |
| `gap` | Espaço entre os itens, sem margens soltas nas pontas |
| `flex-direction: column` | Muda o eixo principal para vertical |

Armadilha: sem `flex-wrap: wrap`, os itens ficam todos numa linha, encolhem e depois transbordam.

## Onde usei na Tarefa 6

- **Header:** `justify-content: space-between` joga o título para a esquerda e o link "Sobre Nós" para a direita; `align-items: center` centra na vertical.
- **Cartões dos carros:** `.carros-container` com `flex-wrap: wrap`, `justify-content: center` e `gap: 24px`. Ao estreitar a janela, os cartões passam para a linha de baixo.
- **Rodapé sempre em baixo:** `body` em `flex-direction: column` com `min-height: 100vh`, e `main` com `flex: 1` a ocupar o espaço que sobra e empurrar o rodapé para baixo.
- **Imagens sem deformar:** `object-fit: cover` faz a foto preencher o espaço cortando o excesso, em vez de esticar.

## Perguntas de treino

1. Quem recebe o `display: flex`, o pai ou os filhos?
2. Qual a diferença entre `justify-content` e `align-items`?
3. O que acontece sem `flex-wrap: wrap` numa janela estreita?
4. Como jogo um item para cada ponta da linha? (`space-between`)
5. Para que serve o `gap` em vez de margin nos itens?
