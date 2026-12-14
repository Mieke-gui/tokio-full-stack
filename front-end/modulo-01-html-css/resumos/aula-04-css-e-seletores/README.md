# Aula 4 — Introdução ao CSS e seletores

Resumo de estudo para o Teste 1.4, escrito com as minhas palavras.

## O que é uma tag

Tag é a marca que diz ao navegador o que cada parte da página é. Quase sempre vem em par: abre e fecha.

```html
<h1>Stand de Carros</h1>
```

Tags sem conteúdo não fecham: `<img>`, `<link>`, `<meta>`, `<br>`. O que vai dentro da tag de abertura são **atributos** (`src`, `href`, `class`), informações extras sobre o elemento.

## As 3 formas de aplicar CSS

| Forma | Como | Quando usar |
|---|---|---|
| Externo | Arquivo separado, ligado com `<link rel="stylesheet" href="style.css">` | Projetos de verdade; foi o usado na Tarefa 6 |
| Interno | Dentro da tag `<style>` no `<head>` | Testes rápidos numa página só |
| Inline | Direto no elemento: `style="color: red;"` | Evitar; mistura conteúdo com estilo |

## Cascata e especificidade

Quando duas regras brigam pelo mesmo elemento, ganha a mais específica:

**id > classe > elemento** — `#titulo` ganha de `.destaque`, que ganha de `p`.

Se empatar em especificidade, ganha a **última regra** escrita no CSS. Estilo inline ganha de todos.

- **Classe** pode repetir em vários elementos: vários cartões com `class="carro"`.
- **Id** é único na página: um só elemento com aquele id.

## Seletores

| Seletor | Exemplo | Pega |
|---|---|---|
| Elemento | `p` | Todos os parágrafos |
| Classe | `.carro` | Elementos com `class="carro"` |
| Id | `#menu` | O elemento com `id="menu"` |
| Universal | `*` | Todos os elementos |
| Descendente | `div p` | Qualquer `p` dentro da `div`, em qualquer profundidade |
| Filho direto | `div > p` | Só o `p` filho direto da `div` |
| Irmão adjacente | `h2 + img` | A imagem logo depois do `h2`, com o mesmo pai |
| Atributo | `a[href]` | Links que têm o atributo `href` |
| Grupo | `h1, h2` | Os dois de uma vez |

Armadilha: no irmão adjacente (`+`), se houver qualquer elemento entre os dois, já não pega. No descendente (espaço), pega em qualquer profundidade.

## Sintaxe

```css
seletor {
  propriedade: valor;
}
```

Comentário no CSS: `/* assim */` (não é `//` nem `<!-- -->`, esse é do HTML).

## Propriedades básicas

- Texto: `color`, `font-family`, `font-size`, `font-weight`, `text-align`, `text-decoration`
- Fundo: `background-color`
- Espaçamento: `margin` (fora), `padding` (dentro)
- Tamanho: `width`, `height`
- Borda: `border`, `border-radius`

## Perguntas de treino

1. Qual forma de CSS é a recomendada para um projeto? Porquê?
2. Entre `#titulo`, `.destaque` e `p`, qual regra ganha?
3. Qual a diferença entre `div p` e `div > p`?
4. O que pega o seletor `h2 + img`? E se houver um `p` entre eles?
5. Classe pode repetir? E id?
