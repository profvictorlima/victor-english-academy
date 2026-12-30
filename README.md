# Victor English Academy

Protótipo navegável de uma academia particular de inglês: site público, portal do aluno e área do professor, em inglês e português.

> **Isto é um protótipo.** Não há servidor, banco de dados nem login real. Alunos, notas e tarefas são fictícios, os formulários não enviam nada e o que você altera na tela some ao recarregar. Só o idioma e a preferência de tradução ficam salvos no navegador.

## Como abrir

Abra o arquivo `index.html` no navegador. Não é preciso instalar nada.

Para entrar nas áreas restritas, clique em **Student Area**, escolha **Student** ou **Teacher** e clique em **Sign in**.

## Como colocar no ar com o GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main**, a pasta **/ (root)** e clique em **Save**.

O `index.html` precisa estar na raiz do repositório.

## Estrutura

```
index.html              Site público
aluno/                  Login e portal do aluno (9 telas)
professor/              Área do professor (7 telas)
assets/css/             Estilos: site, login, aluno e professor
assets/js/motor.js      Motor que desenha as telas
assets/js/site.js       Textos e dados do site público
assets/js/login.js      Textos do login
assets/js/aluno/        Um arquivo por tela, mais base.js (menu)
assets/js/professor/    Um arquivo por tela, mais base.js (menu)
```

Feito em HTML, CSS e JavaScript puros. A única dependência externa é a fonte Manrope, do Google Fonts.

## Como editar

- **Textos bilíngues:** ficam nos arquivos de `assets/js`, no formato `L('texto em inglês', 'texto em português')`.
- **Layout:** fica no HTML de cada página, dentro de `<template id="tela">`.
- **Fotos:** procure por `data-foto` no HTML e coloque uma `<img>` dentro do bloco, no lugar do texto.

## O que falta preencher

- [ ] Apresentação, formação, experiência e filosofia de ensino do professor
- [ ] E-mail, WhatsApp e links das redes sociais
- [ ] Fotos do professor e do ambiente de estudo
- [ ] Formatos dos programas (as cargas horárias são sugestões)
