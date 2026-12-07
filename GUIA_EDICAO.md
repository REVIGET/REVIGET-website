# Guia de edição do site da REVIGEN (www.reviget.org)

Este guia é para quem vai ajudar a manter o site. Ele cobre o básico: onde fica cada página, como editar, como pré-visualizar e como publicar.

> O domínio continua **reviget.org**. A marca e o conteúdo são da **Rede REVIGEN**.

---

## 1. Ferramentas

| Ferramenta | Para quê |
|---|---|
| [Positron](https://positron.posit.co/) (ou RStudio / VS Code) | Editar os arquivos `.qmd` e rodar o Quarto |
| [Quarto](https://quarto.org/docs/get-started/) | Gera o site (HTML) a partir dos arquivos `.qmd` |
| Git + GitHub ([REVIGET/REVIGET-website](https://github.com/REVIGET/REVIGET-website)) | Guarda o histórico e publica o site |
| GitHub Desktop (opcional) | Alternativa visual ao Git pela linha de comando |

Peça à coordenação acesso de escrita ao repositório no GitHub antes de começar.

---

## 2. Primeira configuração (uma única vez)

```bash
git clone https://github.com/REVIGET/REVIGET-website.git
cd REVIGET-website
quarto --version   # confirma que o Quarto está instalado
```

Abra a pasta `REVIGET-website` no Positron (*File → Open Folder*).

---

## 3. Mapa do site: qual arquivo é qual página

| Página no menu | Arquivo para editar |
|---|---|
| Início | `index.qmd` |
| Sobre → A REVIGEN | `about.qmd` |
| Sobre → Origem: REVIGET | `reviget.qmd` |
| Instituições | `instituicoes/index.qmd` |
| Pessoas | `people/index.qmd` (lista) + `people/<sobrenome-nome>/index.qmd` (cada pessoa) |
| Capacitação | `capacitacao/index.qmd` |
| Publicações | `publications/index.qmd` |
| Eventos | `eventos/index.qmd` |
| Novidades | `novidades/index.qmd` (+ fotos na mesma pasta) |
| Participe | `revigen/index.qmd` (formulários) |
| Contato | `contato.qmd` |
| Menu, título, logo, rodapé | `_quarto.yml` |
| Cores e fontes | `styles/custom.scss` |

> ⚠️ **Nunca edite a pasta `_site/`** à mão. Ela é gerada automaticamente pelo Quarto.

---

## 4. Fluxo de trabalho do dia a dia

1. **Atualize sua cópia** antes de começar:
   ```bash
   git pull
   ```
2. **Edite** o arquivo `.qmd` da página.
3. **Pré-visualize** no navegador:
   ```bash
   quarto preview
   ```
   O site abre em `localhost`. Cada vez que você salvar, a página atualiza. Pare com `Ctrl+C`.
4. **Publique o site** (gera o HTML e envia para o branch `gh-pages`):
   ```bash
   quarto publish gh-pages
   ```
   Confirme com `Y` quando perguntado. O GitHub Pages publica em 1–3 minutos.
5. **Salve o código-fonte no GitHub** (branch `main`), para que a equipe tenha a versão mais recente:
   ```bash
   git add .
   git commit -m "Descreva o que mudou"
   git push
   ```
6. **Confira a publicação:** em <https://github.com/REVIGET/REVIGET-website/actions>, o fluxo **pages build and deployment** deve aparecer com ✅ verde. Depois abra <https://www.reviget.org> e recarregue com `Ctrl+Shift+R` (ou `Cmd+Shift+R` no Mac).

> ⚠️ **Regra de ouro:** edite sempre os arquivos `.qmd` e salve no `main` (passo 5). **Nunca edite os arquivos `.html` direto no GitHub** (branch `gh-pages`). A próxima pessoa que publicar vai apagar essas mudanças sem perceber. Isso já aconteceu: edições de perfis feitas em maio/2026 direto no HTML se perderam e precisaram ser refeitas.
>
> Por isso, **sempre rode `git pull` antes de publicar**.

> A pasta `_site/` não vai para o Git (está no `.gitignore`). O site publicado fica no branch `gh-pages`. O fluxo antigo `scp-to-server.yml` não é usado.

---

## 5. Tarefas comuns

### 5.1 Publicar uma novidade

Abra `novidades/index.qmd` e copie um bloco existente para o topo do ano correspondente:

```markdown
## TÍTULO DA NOVIDADE 🧬
::: {.card}
**Data: DD-MM-AAAA**

Texto curto: o quê, quando, onde, quem. Use frases curtas.

![](AAAA-MM-DD_NomeEvento_1.jpg){width=60%}
:::

---
```

- Salve as fotos na pasta `novidades/` com o padrão `AAAA-MM-DD_NomeEvento_N.jpg`.
- Reduza as fotos antes de subir (máx. ~1600 px de largura, < 500 KB). Fotos grandes deixam o site lento.
- Fotos do Drive: `REVIGEN 46-2024 / 07_comunicacao_eventos_disseminacao_site / 06_fotos_geral_site`.
- Converta fotos `.HEIC` (iPhone) para `.jpg` antes de usar.

### 5.2 Adicionar uma pessoa

```bash
just newperson
```

Ou copie a pasta de uma pessoa existente em `people/` e edite:
- `title`, `first`, `last`, `subtitle`, `affiliation`, `email`;
- `group` define em qual seção da página Pessoas ela aparece (ex.: `para`, `ceara`, `amazonas`, `bahia`, `capacitadores`);
- a foto deve se chamar `avatar.jpg` (ou `avatar.jpeg`) e ser quadrada.

### 5.3 Adicionar uma publicação

Edite `publications/index.qmd` e copie o formato de uma referência já existente (autores, título, revista, ano, link/DOI).

### 5.4 Atualizar um formulário ou chamada

Edite `revigen/index.qmd`. Quando um prazo terminar, troque o texto para "encerrado" e remova o link do formulário.

### 5.5 Mudar o menu

Edite a seção `navbar:` em `_quarto.yml`. Cada item tem `href:` (arquivo) e `text:` (nome no menu).

---

## 6. Identidade visual da REVIGEN

| Arquivo | Uso |
|---|---|
| `images/logo.revigen.png` | Logo completo (com o nome da rede em círculo). Use em páginas e documentos. |
| `images/logo.revigen.mark.png` | Símbolo sem o texto circular. Usado no menu do site. |
| `images/favicon.revigen.png` | Ícone da aba do navegador. |

Original em alta resolução: Drive `REVIGEN 46-2024 / 10_modelos_templates_marca / 07_marca_logo_manual / REVIGEN1.png`.

**Cores da marca** (definidas em `styles/custom.scss`):

| Nome | Código | Uso |
|---|---|---|
| Verde-petróleo | `#005F57` | Cor principal (links, botões, títulos) |
| Verde | `#25645C` | Texto de destaque |
| Azul | `#5F9BD4` | Detalhes |
| Azul-claro | `#37A3E3` | Detalhes |
| Amarelo | `#E8C634` | Destaques pontuais |

---

## 7. Boas práticas de texto

- Frases curtas e diretas. Uma ideia por frase.
- Sempre informe **data, local e quem participou**.
- Use "Rede REVIGEN" para as atividades atuais. Mantenha "REVIGET" apenas em registros históricos (antes de dez/2025).
- Peça autorização antes de publicar fotos de pessoas.
- Revise nomes, títulos (Dr./Dra./MSc.) e instituições.

---

## 8. Problemas comuns

| Problema | Solução |
|---|---|
| `quarto render` dá erro | Leia a primeira linha do erro: geralmente é um `:::` sem fechar ou um espaço errado no cabeçalho YAML (`---`). |
| Imagem não aparece | Confira o nome do arquivo (maiúsculas, acentos e espaços contam). Prefira nomes sem espaço. |
| Site não atualizou | O site só muda com `quarto publish gh-pages` (o `git push` sozinho não publica). Veja a aba **Actions** no GitHub: o fluxo *pages build and deployment* precisa estar ✅. |
| `git push` recusado | Rode `git pull` primeiro e tente de novo. |
| Conflito no Git | Pare e peça ajuda à coordenação antes de apagar qualquer coisa. |

---

## 9. Checklist antes de publicar

- [ ] `git pull` feito antes de editar
- [ ] Página conferida no `quarto preview`
- [ ] Links testados
- [ ] Fotos reduzidas e com nome no padrão
- [ ] `quarto publish gh-pages` sem erros
- [ ] Commit e `git push` do código-fonte no `main`
- [ ] ✅ verde em GitHub → Actions e site conferido em www.reviget.org

## Regras de ordem dos nomes

- Cite nomes sempre em ordem alfabética (A–Z) pelo primeiro nome, em listas, tabelas e textos.
- Exceção: na coordenação, a Dra. Karla Valéria Batista Lima (Coordenadora Geral) vem sempre antes da Dra. Emilyn Costa Conceição (Vice-coordenadora).
- Nos cards de Pessoas, a ordem é automática (`sort: title`). Não é preciso mexer.

## Liderança dos PCTs

- A tabela de lideranças fica em `about.qmd` e em `people/index.qmd` (seção "Liderança dos Pacotes de Trabalho"). Atualize as duas.
- No perfil de cada pessoa, o campo `pct:` mostra o selo amarelo no card. Exemplo: `pct: "Líder do PCT4"`. Para tirar o selo, apague a linha.

## Publicações

- Os artigos são numerados em ordem cronológica: o mais novo recebe o maior número e fica no topo. O próximo será o Artigo 5.

## Botão de inglês (🇬🇧 EN)

- O botão fica no menu, ao lado da lupa, e abre a página atual traduzida pelo Google Tradutor (inglês britânico). Na versão traduzida, o botão 🇧🇷 PT volta ao original.
- O código está em `_includes/traduzir.html` e é ligado no `_quarto.yml` (`include-after-body`). Não é preciso fazer nada nas páginas: toda página nova já sai com o botão.
- A tradução é automática. Texto dentro de imagens não é traduzido.

## Estatísticas de visitas (GoatCounter)

- Painel: https://reviven.goatcounter.com (entrar com revigenbrasil@gmail.com).
- Mostra visitas por dia, páginas mais vistas, países, navegadores e de onde as pessoas chegaram.
- Não usa cookies nem guarda dados pessoais, então não precisa de aviso de cookies (LGPD).
- O código está em `_includes/estatisticas.html`, ligado no `_quarto.yml`. Não é preciso mexer nas páginas.
