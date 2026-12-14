# Tarefa 9 — Boas Práticas

Página de perfil de utilizador feita com HTML e CSS externo para praticar **boas práticas**: semântica, acessibilidade e separação entre conteúdo e estilo, no âmbito do curso Full Stack da Tokio School.

## O que demonstra

- Estrutura semântica completa: `header` com nome e fotografia de perfil, `main` com `section` de informações pessoais e formulário de contacto, `footer` com contacto e link.
- Acessibilidade: imagem com `alt` descritivo, `label` associado a cada campo do formulário com `for`/`id`, foco visível para navegar só com o teclado e atributo `lang="pt"`.
- Formulário com campos de nome, email, telefone e mensagem, usando os tipos `text`, `email` e `tel`.
- CSS totalmente externo, sem estilos no HTML.
- Classes em vez de IDs para aplicar estilos: `.perfil`, `.info` e `.formulario`. Os IDs existem apenas para ligar cada `label` ao seu campo.
- Variáveis CSS para cores e espaçamentos consistentes: `--cor-primaria` e `--espacamento`.
- Seletores simples, boa indentação e comentários a documentar cada parte.

## Estrutura

```
tarefa-09-boas-praticas/
├── index.html
├── style.css
└── README.md
```

## Como ver

1. Clonar o repositório.
2. Abrir `index.html` no navegador.
