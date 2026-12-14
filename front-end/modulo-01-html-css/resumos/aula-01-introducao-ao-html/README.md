# Aula 1 — Introdução ao HTML

Resumo de estudo para o Teste 1.1, escrito com as minhas palavras. Tópicos da aula: estrutura HTML e meta tags.

## O que é o HTML

HTML é a linguagem que estrutura a página: diz ao navegador o que é título, parágrafo, imagem, link. Não é linguagem de programação, é linguagem de marcação: marca cada parte com tags.

## Estrutura básica de um documento

```html
<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8">
  <title>Minha página</title>
</head>
<body>
  <h1>Olá</h1>
  <p>Primeiro parágrafo.</p>
</body>
</html>
```

| Parte | Para que serve |
|---|---|
| `<!DOCTYPE html>` | Avisa o navegador que é HTML5. Vai sempre na primeira linha |
| `<html>` | Raiz do documento; o atributo `lang` diz o idioma |
| `<head>` | Informações sobre a página, que não aparecem no ecrã |
| `<title>` | Título no separador do navegador |
| `<body>` | Tudo o que aparece na página |

## Meta tags

Ficam dentro do `<head>` e dão informações ao navegador e aos motores de busca:

- `<meta charset="UTF-8">` — codificação de caracteres. Sem ela, acentos e cedilha podem aparecer partidos. É a mais importante.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` — faz a página adaptar-se ao telemóvel. Essencial para design responsivo.
- `<meta name="description" content="...">` — descrição curta que pode aparecer nos resultados de pesquisa.
- `<meta name="author" content="...">` — autor da página.

Armadilha: meta tag não tem conteúdo nem fecho. Escreve-se só `<meta ...>`, sem `</meta>`.

## Perguntas de treino

1. Qual a diferença entre `<head>` e `<body>`?
2. Para que serve o `<!DOCTYPE html>`? Onde vai?
3. O que acontece se faltar o `<meta charset="UTF-8">`?
4. Qual meta tag ajuda a página no telemóvel?
5. Onde aparece o conteúdo da tag `<title>`?
