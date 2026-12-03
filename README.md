## Repositório do site da Rede REVIGEN (www.reviget.org)

Site da Rede REVIGEN. O domínio reviget.org foi mantido.

➡️ **Guia completo para quem edita o site: [GUIA_EDICAO.md](GUIA_EDICAO.md)**

O site é feito com o [Quarto](https://quarto.org), um sistema de publicação científica e técnica de código aberto.

A pasta `_utils` contém scripts auxiliares usados na migração do Wowchemy / Hugo Academic para o Quarto.

## Resumo rápido

### Adicionar publicações
Use `just newpub` para criar a pasta e preencher os dados da nova publicação.

### Adicionar pessoas
Use `just newperson` para criar a pasta e preencher os dados da nova pessoa.

### Publicação do site

- Publique com `quarto publish gh-pages` (GitHub Pages, domínio próprio reviget.org).
- Depois, faça commit e `git push` do código-fonte no branch `main`.
- O fluxo antigo `scp-to-server.yml` não é usado (a pasta `_site/` está no `.gitignore`).

### Agradecimento
Agradecemos ao [Masiello Group Website](https://github.com/MasielloGroup/MasielloGroupWebsite) pelo código-fonte em Quarto, usado como base para o site da REVIGET e, agora, da REVIGEN.
