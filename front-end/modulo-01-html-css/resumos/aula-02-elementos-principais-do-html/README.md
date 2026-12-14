# Aula 2 — Elementos principais do HTML

Resumo de estudo para o Teste 1.2, escrito com as minhas palavras. Tópicos da aula: títulos, parágrafos e listas, links, imagens, HTML semântico, formulários, tabelas, áudio e vídeo.

## Títulos e parágrafos

- `<h1>` a `<h6>`: títulos do maior para o menor. Um só `<h1>` por página, e sem saltar níveis à toa.
- `<p>`: parágrafo.
- `<br>`: quebra de linha. `<hr>`: linha horizontal de separação.

## Listas

```html
<ul>          <!-- lista sem ordem: bolinhas -->
  <li>Item</li>
</ul>

<ol>          <!-- lista ordenada: números -->
  <li>Primeiro</li>
</ol>
```

Cada item é um `<li>`, sempre dentro do `<ul>` ou do `<ol>`.

## Links (anchor)

```html
<a href="https://exemplo.com">Texto do link</a>
<a href="#seccao">Ir para a secção</a>
<a href="mailto:email@exemplo.com">Enviar email</a>
```

O atributo obrigatório é o `href`: é o destino. `target="_blank"` abre em novo separador.

## Imagens

```html
<img src="foto.jpg" alt="Descrição da foto">
```

- `src`: onde está a imagem.
- `alt`: texto alternativo. Aparece se a imagem falhar e é lido por leitores de ecrã. Não é opcional na prática.
- `<img>` não tem fecho.

## HTML semântico

Tags que dizem o significado da parte da página, em vez de `<div>` para tudo:

| Tag | Significado |
|---|---|
| `<header>` | Cabeçalho |
| `<nav>` | Menu de navegação |
| `<main>` | Conteúdo principal |
| `<section>` | Secção temática |
| `<article>` | Conteúdo independente, como um cartão ou notícia |
| `<footer>` | Rodapé |

Foi o que usei na Tarefa 6: `header`, `main` e `footer` em vez de divs genéricas.

## Formulários

```html
<form action="/enviar" method="post">
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome">
  <button type="submit">Enviar</button>
</form>
```

- `<form>` agrupa os campos; `action` é para onde envia, `method` é como (`get` ou `post`).
- `<input>` muda conforme o `type`: `text`, `email`, `password`, `checkbox`, `radio`, `submit`...
- `<label for="nome">` liga o rótulo ao campo com o mesmo `id`. Clicar no rótulo foca o campo.
- `<textarea>` para texto longo, `<select>` com `<option>` para lista de escolha.

## Tabelas

```html
<table>
  <tr>            <!-- linha -->
    <th>Nome</th> <!-- cabeçalho -->
    <th>Nota</th>
  </tr>
  <tr>
    <td>Guilherme</td>  <!-- célula -->
    <td>90</td>
  </tr>
</table>
```

`tr` é linha, `th` é célula de cabeçalho, `td` é célula normal.

## Áudio e vídeo

```html
<audio controls src="musica.mp3"></audio>
<video controls src="video.mp4" width="640"></video>
```

O atributo `controls` mostra os botões de play, pausa e volume. Sem ele, o utilizador não consegue controlar.

## Perguntas de treino

1. Qual a diferença entre `<ul>` e `<ol>`?
2. Que atributo do `<a>` define o destino? E do `<img>`, a origem?
3. Para que serve o `alt` da imagem?
4. Por que usar `<header>` e `<footer>` em vez de `<div>`?
5. Como o `<label>` se liga ao `<input>`?
6. Numa tabela, o que são `tr`, `th` e `td`?
