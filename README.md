# Mexe e prova: painel e automação do canal

Painel no celular para acompanhar os números e aprovar vídeos do canal, com as automações no GitHub Actions.

## Como montar (uma vez)

1. Crie o repositório privado `mexe-e-prova` (já criado).
2. Suba todos estes arquivos e pastas para ele.
3. Em **Settings → Secrets and variables → Actions**, crie:
   - `YT_TOKEN`: conteúdo do `token.json` gerado no computador (conectar_youtube.bat).
   - `SENHA_DO_APP`: a senha que você usa para entrar no painel (mínimo de 12 caracteres).
4. Em **Settings → Pages**, publique a partir da pasta `docs` na branch `main`.
5. Abra o painel pelo link do GitHub Pages no celular e entre com o usuário `stefany` e a sua senha.

## O que tem aqui

- `docs/`: o painel (`painel.html`), o app instalável e os arquivos de dados, que começam vazios.
- `estudio/`: scripts que leem os números, guardam os pedidos e publicam no YouTube.
- `.github/workflows/`: as automações (pedidos do app, números diários e publicação).

Não existem aqui vídeos, roteiros nem o gerador de vídeo. Eles serão feitos depois, para receitas.
