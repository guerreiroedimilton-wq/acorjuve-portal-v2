# ACORJUVE — Portal institucional

Portal institucional estático da **Associação das Comunidades da Região de Juruti-Velho**.

## Páginas

- `index.html`: página inicial.
- `sobre.html`: apresentação institucional.
- `noticias.html`: notícias e comunicados oficiais.
- `eventos.html`: agenda de eventos e atividades.
- `galeria.html`: registros fotográficos.
- `contato.html`: canais oficiais de contato.

## Recursos

- `assets/css/style.css`: estilos e layout responsivo.
- `assets/js/main.js`: menu móvel e atualização automática do ano no rodapé.
- `assets/img/acorjuve-logo.png`: logomarca utilizada no portal.
- `.github/workflows/pages.yml`: publicação automática pelo GitHub Pages.

## Desenvolvimento e publicação

O portal nesta etapa é composto por HTML, CSS e JavaScript estáticos. Não utiliza framework, dependências npm, banco de dados ou servidor. O GitHub Actions prepara os seis arquivos HTML e a pasta `assets`, e publica o resultado no GitHub Pages.

## Limitações atuais

Esta versão **não possui painel administrativo, autenticação de usuários, banco de dados, comentários, formulário funcional de contato ou upload dinâmico de imagens**. O GitHub Pages serve arquivos estáticos e não substitui um backend. Essas funcionalidades exigem um serviço de backend, autenticação e armazenamento seguro.

Não se deve implementar uma senha administrativa apenas em JavaScript ou armazenar credenciais no código público do repositório.

## Conteúdo institucional

A história, os objetivos, a estrutura, os representantes, as atividades, as notícias, os eventos, as fotografias e os contatos oficiais devem ser inseridos somente após confirmação e autorização da ACORJUVE. O conteúdo provisório não deve ser tratado como informação institucional validada.
