# Imno Game Studio — site dos jogos

Site estático (GitHub Pages, Jekyll) com **suporte, termos de uso, política de privacidade e
exclusão de conta** de todos os jogos do estúdio, em português e inglês, e o `app-ads.txt` do AdMob.
Um molde só: o que muda de um jogo para outro fica em `_data/apps/<slug>.yml`.

## Endereços (por jogo)

| Página                | Caminho                       | Onde usar                                    |
| --------------------- | ----------------------------- | -------------------------------------------- |
| Página do jogo        | `/<slug>/`                    | URL de marketing                             |
| Suporte               | `/<slug>/support/`            | URL de suporte (App Store e Play)            |
| Termos de Uso         | `/<slug>/terms/`              | App (`TERMS_URL`) e lojas                    |
| Política de Privacidade | `/<slug>/privacy/`          | App (`PRIVACY_URL`) e lojas                  |
| Excluir conta e dados | `/<slug>/delete-account/`     | URL de exclusão de conta da Play Console     |
| `app-ads.txt`         | `/app-ads.txt` (raiz)         | AdMob; vale para todos os jogos              |

Cada página tem os dois idiomas (PT e EN no topo): abre no idioma do navegador e, sem JavaScript,
mostra os dois.

## Adicionar um jogo

1. Copie `_data/apps/quadrim.yml` para `_data/apps/<slug>.yml` e troque tudo: nome, cor, textos,
   datas e as `features` (ligam e desligam os trechos de anúncios, compras, assinatura, login,
   fotos, notificações e público infantil).
2. Crie a pasta `<slug>/` copiando `quadrim/` e troque `app: quadrim` por `app: <slug>` nos cinco
   `index.md`.
3. Commit e push na `main`. O GitHub Pages publica sozinho em 1 a 2 minutos.

Mudou o texto legal de um jogo? Atualize a data em `updated` do arquivo dele.

## `app-ads.txt`

Fica na raiz do site, e o AdMob só o encontra na raiz do **domínio do site do desenvolvedor**
(o endereço que está no cadastro do app nas lojas). Uma linha por rede de anúncios; a mesma conta de
editor do AdMob vale para todos os jogos. Depois de publicar, o AdMob leva até alguns dias para
verificar (Apps > app > "app-ads.txt").

## Domínio

O site roda em **games.caioedut.com** (CNAME no DNS do `caioedut.com`, apontando para
`caioedut.github.io`; arquivo `CNAME` na raiz; `baseurl: ""` no `_config.yml`). Para trocar de
domínio: crie o CNAME novo no DNS, troque o conteúdo do arquivo `CNAME`, ajuste em Settings > Pages
e atualize os endereços nos apps e nas lojas.

## Testar

Não precisa de nada local: o GitHub Pages compila. Para ver na máquina, `bundle exec jekyll serve`
(Ruby) com `github-pages` no `Gemfile`.
