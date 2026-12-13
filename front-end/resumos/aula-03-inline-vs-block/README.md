# Aula 3 — Inline vs Block

Resumo de estudo para o Teste 1.3, escrito com as minhas palavras. Tópicos da aula: elementos inline, elementos block, `div` e `span`, introdução ao CSS, classes e ids.

## Block: ocupa a linha toda

Elemento **block** começa sempre numa linha nova e ocupa toda a largura disponível, mesmo que o conteúdo seja curto.

Exemplos: `<div>`, `<p>`, `<h1>` a `<h6>`, `<ul>`, `<li>`, `<header>`, `<main>`, `<footer>`, `<section>`, `<form>`, `<table>`.

## Inline: fica no fluxo do texto

Elemento **inline** não quebra a linha: ocupa só o espaço do conteúdo e fica lado a lado com os vizinhos.

Exemplos: `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<input>`, `<label>`.

Armadilha: em elemento inline, `width` e `height` não funcionam como esperado, porque ele só ocupa o tamanho do conteúdo. Para controlar o tamanho, muda-se o `display` no CSS.

## div e span

São os contentores genéricos, sem significado próprio:

| | `<div>` | `<span>` |
|---|---|---|
| Tipo | Block | Inline |
| Uso | Agrupar blocos, criar secções e cartões | Marcar um pedaço de texto dentro da linha |
| Exemplo | `<div class="carro">...</div>` | `Guilherme<span>Cardoso</span>` para pintar só uma parte |

Regra prática: se existe tag semântica para aquilo (`header`, `nav`, `main`, `footer`), usa-se a semântica. `div` e `span` são o recurso quando não há tag com significado.

## CSS: a ideia

CSS é a linguagem do aspeto: cores, tamanhos, espaçamentos e layout. O HTML estrutura, o CSS apresenta. A sintaxe e as formas de aplicar estão no [resumo da Aula 4](../aula-04-css-e-seletores/).

## Classes e ids

São os nomes que damos aos elementos para o CSS os encontrar:

```html
<div class="carro">...</div>
<div class="carro">...</div>
<header id="topo">...</header>
```

```css
.carro { background-color: white; }  /* classe: ponto */
#topo { background-color: blue; }    /* id: cardinal */
```

- **Classe** pode repetir: vários cartões com `class="carro"`, uma regra trata todos.
- **Id** é único: um só elemento com aquele id na página.
- Um elemento pode ter várias classes: `class="carro destaque"`.

## Perguntas de treino

1. Um `<p>` é block ou inline? E um `<a>`?
2. Por que dois `<div>` ficam um embaixo do outro e dois `<span>` lado a lado?
3. Quando uso `<span>` em vez de `<div>`?
4. Classe pode repetir em vários elementos? E id?
5. No CSS, como escrevo o seletor de classe? E o de id?
