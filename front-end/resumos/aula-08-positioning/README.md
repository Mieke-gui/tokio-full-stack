# Aula 8 — Positioning

Resumo de estudo escrito com as minhas palavras, a partir do manual da aula guardado no campus da escola.

## A ideia

Até aqui, os elementos da página seguiram a ordem natural do HTML: um a seguir ao outro, de cima para baixo. Isso chama-se **fluxo do documento**.

A propriedade `position` permite controlar onde um elemento fica. Em alguns casos ele sai desse fluxo, ou seja, os outros elementos passam a comportar-se como se ele não estivesse lá. É assim que se fazem menus que ficam sempre visíveis, selos por cima de cartões e janelas que aparecem sobre a página.

Quem diz **como** o elemento se posiciona é o `position`. Quem diz **para onde** ele vai são `top`, `bottom`, `left` e `right`.

## Os cinco valores

### `static` — o normal

É o valor padrão de todos os elementos. Segue o fluxo do documento e ignora `top`, `bottom`, `left` e `right`: com `static`, não dá para empurrar o elemento com essas propriedades.

### `relative` — move, mas guarda o lugar

O elemento desloca-se em relação à posição onde estaria normalmente, mas **o espaço dele no fluxo continua reservado**. Os vizinhos não se mexem para ocupar o buraco.

```css
.caixa {
  position: relative;
  top: 10px;   /* desce 10px em relação ao sítio normal */
  left: 20px;  /* anda 20px para a direita */
}
```

Serve para pequenos ajustes. E tem um segundo uso, talvez o mais importante: um elemento `relative` torna-se a **referência** para os filhos `absolute` (ver abaixo).

### `absolute` — sai do fluxo e ancora-se num ancestral

O elemento sai do fluxo: os outros comportam-se como se ele não existisse. Ele posiciona-se em relação ao **ancestral posicionado mais próximo**, isto é, o primeiro pai, avô, etc. que tenha `position` diferente de `static`. Se não houver nenhum, ancora-se no `<body>`, o que costuma dar comportamento inesperado.

O padrão mais usado é o par pai `relative` + filho `absolute`:

```css
.cartao {
  position: relative; /* vira a referência */
}

.selo {
  position: absolute;
  top: 8px;
  right: 8px; /* canto superior direito do cartão */
}
```

É assim que se põe um selo "Novo" ou um preço por cima da foto de um cartão, como os carros da Tarefa 6 ou os pratos da Tarefa 7.

Truque do manual: `left: 0; right: 0;` faz o elemento ocupar toda a largura do contentor.

### `fixed` — preso ao ecrã

Também sai do fluxo, mas ancora-se na **janela do browser** (o viewport), não num ancestral. Fica no mesmo sítio mesmo quando a página rola. É o comportamento de uma barra de navegação sempre visível ou de um botão "voltar ao topo".

```css
.botao-topo {
  position: fixed;
  bottom: 16px;
  right: 16px;
}
```

### `sticky` — relative até certo ponto, depois fixed

É um híbrido: comporta-se como `relative` enquanto a página rola, até atingir o ponto definido (por exemplo `top: 0`); a partir daí fica "colado" como se fosse `fixed`, dentro dos limites do contentor pai.

```css
.cabecalho {
  position: sticky;
  top: 0;
}
```

Serve para cabeçalhos e títulos de secção que acompanham a rolagem durante um trecho da página. Foi o comportamento que usei no rodapé da Tarefa 6, mas com flexbox em vez de `position`.

## `z-index` — quem fica por cima

Quando dois elementos se sobrepõem, o `z-index` decide a ordem: **maior valor fica por cima**. O padrão é `auto`.

Regra que cai em teste: o `z-index` **só funciona em elementos posicionados**, ou seja, com `position` diferente de `static`. Num elemento `static`, ele é ignorado.

```css
.selo {
  position: absolute;
  z-index: 2; /* por cima da foto do cartão */
}
```

## Resumo rápido

| Valor | Sai do fluxo? | Ancora-se em quê? | Uso típico |
|---|---|---|---|
| `static` | Não | — (ordem natural) | O padrão, sem posicionamento |
| `relative` | Não, guarda o espaço | Na própria posição original | Pequenos ajustes; referência para filhos `absolute` |
| `absolute` | Sim | Ancestral posicionado mais próximo | Selos, preços e etiquetas sobre cartões |
| `fixed` | Sim | Janela do browser | Menu sempre visível, botão "voltar ao topo" |
| `sticky` | Não, até colar | Fluxo, depois o ponto de rolagem | Cabeçalhos que acompanham a página |

## Erros que vou evitar

- Usar `top`/`left` num elemento `static` e esperar que ele se mexa. Não mexe.
- Usar `absolute` sem dar `position: relative` ao pai. O elemento ancora-se sabe-se lá onde.
- Tentar resolver sobreposição com `z-index` num elemento sem `position`. É ignorado.
- Abusar de `fixed` e tapar conteúdo no telemóvel, onde o ecrã já é pequeno.

## Mini-exercício para treinar

Num cartão simples (foto, título e preço), fazer:

1. Um selo "Novo" no canto superior direito da foto, com pai `relative` e selo `absolute`.
2. Um cabeçalho de página com `sticky` em `top: 0` e confirmar que cola ao rolar.
3. Pôr o selo atrás da foto com `z-index` e depois trazê-lo de volta para a frente.

## Perguntas de treino

1. Qual é o valor padrão de `position` e o que acontece se eu usar `top` com ele?
2. Qual é a diferença entre `relative` e `absolute` quanto ao espaço no fluxo?
3. Um elemento `absolute` posiciona-se em relação a quê? E se não houver ancestral posicionado?
4. Qual é a diferença entre `fixed` e `sticky` ao rolar a página?
5. Para que serve o par pai `relative` + filho `absolute`? Dá um exemplo.
6. Quando é que o `z-index` funciona e quando é ignorado?
