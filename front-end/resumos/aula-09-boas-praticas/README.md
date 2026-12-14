# Aula 9 — Boas práticas

Resumo de estudo escrito com as minhas palavras, a partir do manual da aula guardado no campus da escola.

## A ideia

Uma página pode funcionar e mesmo assim estar mal feita. Boas práticas são os hábitos que tornam o código acessível, fácil de manter, rápido e bem entendido pelos motores de busca. É a diferença entre código que só eu percebo hoje e código que outra pessoa percebe daqui a um ano.

## Estrutura e semântica

- **Tags semânticas:** usar `header`, `nav`, `main`, `article`, `section` e `footer` em vez de `div` para tudo. O nome da tag diz o que o conteúdo é, o que ajuda leitores de ecrã e motores de busca.
- **Um só `h1` por página**, para o título principal. Os restantes cabeçalhos seguem a hierarquia lógica: `h2` dentro do tema do `h1`, `h3` dentro do `h2`, sem saltar níveis.
- **Separação de interesses:** HTML é estrutura e conteúdo, CSS é estilo e apresentação. Misturar os dois torna tudo mais difícil de mudar.
- **Atributo `lang`:** declarar a língua na tag `html`, por exemplo `lang="pt"`. Ajuda motores de busca e tecnologias de assistência a ler a página corretamente.

## Acessibilidade (WCAG)

As WCAG são as diretrizes de acessibilidade do W3C, em três níveis: **A** (mínimo), **AA** (o recomendado) e **AAA** (o mais exigente).

Exemplos que caem em teste:

- Imagens com texto alternativo `alt`.
- Página navegável só com o teclado.
- Informação nunca só pela cor.
- Contraste mínimo no nível AA: **4.5:1** para texto normal e **3:1** para texto grande. No AAA sobe para 7:1 e 4.5:1.
- Formulários com rótulos (`label`) descritivos para cada campo.
- Página redimensionável até 200% sem perder conteúdo.

## Organização e performance

- **CSS externo** com `link`, nunca estilos inline `style="..."`: o ficheiro externo reutiliza-se em várias páginas e mantém-se num sítio só.
- **Imagens otimizadas** e comprimidas, para a página carregar depressa.
- **Nomes de ficheiros** em minúsculas e sem espaços, porque há servidores que diferenciam maiúsculas de minúsculas.
- **Meta viewport** com `width=device-width, initial-scale=1.0` para o design responsivo.
- **Comentários e documentação** no HTML e no CSS, para quem vier depois perceber a estrutura e as convenções.

## Manutenção e código limpo

- Evitar aninhar seletores CSS em demasia: aumenta a especificidade e torna o código difícil de manter e depurar.
- Validar o HTML e o CSS para apanhar erros e seguir os padrões web.
- Classes com nomes descritivos e, para estilos, preferir classes a IDs.
- Variáveis CSS para cores e espaçamentos repetidos, mudando num sítio só.

## Armadilhas

- Vários `h1` na mesma página, ou saltar de `h1` para `h3`.
- Usar `div` para tudo quando existe tag semântica.
- Estilo inline espalhado pelo HTML.
- Imagem sem `alt`, ou com `alt="imagem"` que não descreve nada.
- `label` sem `for` a apontar para o `id` do campo: visualmente parece certo, mas o leitor de ecrã não liga os dois.
- Contraste fraco, texto cinzento claro sobre fundo branco.

## Perguntas de treino

1. Porque é que só deve haver um `h1` por página?
2. O que significa separação de interesses?
3. Qual é o contraste mínimo do nível AA para texto normal?
4. Porque é que o CSS externo é melhor do que estilos inline?
5. Para que serve o atributo `lang`?
6. Como se associa um `label` ao seu campo?
