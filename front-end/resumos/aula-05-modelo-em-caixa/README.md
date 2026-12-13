# Aula 5 — Modelo em caixa (box model)

Resumo de estudo para o Teste 1.5, escrito com as minhas palavras.

## As 4 camadas

Todo elemento HTML é uma caixa com 4 camadas, de dentro para fora:

1. **Conteúdo** — texto, imagem
2. **Padding** — espaço interno, entre o conteúdo e a borda
3. **Border** — a borda da caixa
4. **Margin** — espaço externo, entre esta caixa e as vizinhas

Jeito de gravar: padding é o enchimento dentro da caixa; margin é a distância para as outras caixas.

## A conta do tamanho

No padrão (`box-sizing: content-box`), a largura total é a soma de tudo:

```
largura total = width + padding esquerdo + padding direito + border esquerda + border direita
```

Exemplo: `width: 300px`, `padding: 20px`, `border: 1px` → total de **342px**, não 300px. É a armadilha clássica da aula.

## box-sizing: border-box

Com `box-sizing: border-box`, o `width` já inclui padding e border. Os mesmos 300px passam a ser 300px no total, e o conteúdo encolhe para caber.

Por isso quase todo projeto começa com a regra global:

```css
* {
  box-sizing: border-box;
}
```

Foi o que usei na Tarefa 6: cartões com `width: 300px` e `padding: 20px` ocupam 300px de verdade.

## Margin x padding

| | Margin | Padding |
|---|---|---|
| Onde | Fora da borda | Dentro da borda |
| Fundo do elemento | Não cobre | Cobre |
| Serve para | Afastar de outros elementos | Dar respiro ao conteúdo |

## Perguntas de treino

1. Quais são as 4 camadas, de dentro para fora?
2. `width: 200px`, `padding: 10px`, `border: 5px`, sem `border-box`: qual a largura total? (230px)
3. E com `box-sizing: border-box`? (200px)
4. Para afastar um cartão do vizinho, uso margin ou padding?
5. O fundo colorido do elemento cobre o padding? E a margin?
