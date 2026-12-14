# Tarefa 8 — Positioning

Página de uma galeria de arte feita com HTML e CSS externo para praticar os tipos de **posicionamento** em CSS, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- `header` com o nome da galeria, fixo no topo.
- `main` com várias obras: cada uma é uma `div` com imagem e legenda em `p`.
- Uma legenda com `position: relative`, deslocada um pouco para baixo e para a direita.
- Uma legenda com `position: absolute`, sobreposta à imagem.
- Uma secção longa com um parágrafo `position: sticky`, para ver o efeito ao rolar a página.
- `footer` com `position: static`, no fim da página.

## Estrutura

```
tarefa-08-positioning/
├── index.html
├── style.css
└── README.md
```

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
3. Rolar a página e reparar: o cabeçalho fica sempre visível, a nota da secção longa cola durante um trecho e o rodapé só aparece no fim.

## Defesa rápida

- `static` é o padrão: o elemento segue a ordem natural e ignora `top` e `left`.
- `relative` desloca o elemento a partir do sítio normal, mas o espaço dele continua guardado. Também serve de referência para filhos `absolute`.
- `absolute` sai da ordem natural e ancora-se no ancestral posicionado mais próximo. É assim que a legenda fica por cima da imagem: a caixa da obra é `relative` e a legenda é `absolute`.
- `fixed` ancora-se na janela do navegador, por isso o cabeçalho não sai do topo. Como ele sai da ordem natural, a página precisa de `padding-top` para o conteúdo não ficar escondido atrás dele.
- `sticky` é um meio-termo: comporta-se como normal até atingir o ponto definido em `top`, depois cola dentro dos limites da secção.

## Tecnologias

HTML5 · CSS3 (Flexbox e posicionamento)
