# ACORJUVE — Portal institucional

Primeira base estática do portal da Associação Comunitária de Juruti Velho.

## Estrutura

- `index.html`: página institucional inicial.
- `assets/css/style.css`: estilos responsivos.
- `assets/js/main.js`: navegação móvel e ano automático.
- `assets/img/favicon.svg`: ícone provisório.

## Desenvolvimento

Esta primeira etapa não usa framework, dependências npm, banco de dados ou servidor. Isso reduz pontos de falha e permite validar a publicação estática antes de acrescentar funcionalidades dinâmicas.

## Publicação no GitHub Pages

O fluxo em `.github/workflows/pages.yml` publica a raiz do repositório. Os caminhos de CSS, JavaScript e favicon são relativos (`./assets/...`) para funcionar no endereço de projeto `/acorjuve-portal-v2/`.

## Importante

O conteúdo institucional atual é provisório e deve ser revisado pela ACORJUVE antes da divulgação oficial. Não há painel administrativo, comentários ou upload de imagens nesta etapa. Esses recursos exigem backend, autenticação e armazenamento apropriados; não devem ser simulados no navegador.

## Próximas etapas

1. Validar o build e a publicação.
2. Substituir o símbolo provisório pela identidade visual oficial aprovada.
3. Inserir conteúdo e contatos confirmados pela associação.
4. Projetar backend e armazenamento com possibilidade de migração de hospedagem.