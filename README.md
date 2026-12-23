# QGI — Quantum Gravitation and Information

Site do grupo de gravitação e informação quântica da UFABC:
<https://qgi-ufabc.github.io/>

Você edita arquivos de texto, e um programa chamado Jekyll monta as páginas a
partir deles. Não edite a pasta `_site/`: ela é gerada automaticamente.

## Onde fica cada coisa

| Para mudar | Edite |
|---|---|
| Seminários | `_seminars/` |
| Publicações, teses e referências | `_bibliography/` |
| Membros | `_members/` |
| Linhas de pesquisa | `_data/research.yml` |
| Termos da nuvem de palavras | `_data/keywords.yml` |
| Texto da página inicial | `index.html` |
| Página How to Join | `join/index.html` |
| Cores | `_sass/base/_variables.scss` |

O jeito mais fácil de criar um arquivo é copiar um parecido e trocar os dados.
O bloco entre as linhas `---` guarda os dados; mantenha as duas linhas e os
espaços no começo de cada campo.

## Adicionar um seminário

Crie `_seminars/AAAA-MM-DD.md`:

```yaml
---
title: "Título da palestra"
date: 2026-08-13T14:00-03:00
speaker:
    - name: Nome do Palestrante
language: English
bibliography:
    - mitrakos2026WhenDoesEntanglement
recording: https://drive.google.com/file/d/ID/view
---
Resumo da palestra. Fórmulas entre $...$.
```

- Em `bibliography`, use o nome de um arquivo de `_bibliography/`, sem o `.md`.
- `recording` é opcional. O vídeo precisa estar compartilhado com "qualquer
  pessoa com o link".
- O site separa sozinho os seminários futuros dos passados, a cada publicação.

## Adicionar uma publicação

Crie `_bibliography/autorANOPalavrasDoTitulo.md`:

```yaml
---
group: true
type: article
author:
    - slug: landulfo
    - name: Nome de Alguém de Fora
title: "Título do artigo"
journal: Physical Review D
volume: '109'
number: '6'
pages: '065020'
date: 2024-03-18
doi: 10.1103/PhysRevD.109.065020
arxiv: '2309.14535'
arxivclass: gr-qc
keywords:
    - rqi
---
```

- `group: true` faz a entrada aparecer nas publicações do grupo. Sem essa linha,
  ela serve só como referência para os seminários.
- `slug` é o nome do arquivo da pessoa em `_members/`, sem o `.md`.
- Em `keywords`, use os `id` de `_data/keywords.yml`.
- Para uma tese, use `type: thesis` e `thesis_level: phd` ou `masters`, com
  `advisor`, `institution`, `location` e `src` (o link do texto). Não coloque o
  PDF no repositório.

## Adicionar ou atualizar um membro

Crie ou edite `_members/sobrenome.md`:

```yaml
---
name: Nome Completo
lattes: '0000000000000000'
roles:
  - type: phd
    start: 2023-09-18
    funding: FAPESP
---
Uma ou duas frases sobre a pesquisa.
```

- `type` pode ser `pi`, `postdoc`, `phd`, `msc` ou `bsc`.
- Quando a pessoa sair, acrescente `end: AAAA-MM-DD` abaixo de `start`. Ela passa
  sozinha para a lista de ex-membros; não apague o arquivo.

## Ver o site no seu computador

Com Ruby e Bundler instalados, rode uma vez:

```bash
bundle install
```

Depois, sempre que quiser ver o site:

```bash
bundle exec jekyll serve
```

Abra <http://localhost:4000>. Se mudar o `_config.yml`, reinicie o comando.

## Publicar

Crie um branch, envie as mudanças e abra um pull request no GitHub:

```bash
git switch -c nome-da-mudanca
git add .
git commit -m "Descreva o que mudou"
git push -u origin nome-da-mudanca
```

Depois que o pull request entra na `main`, o GitHub monta o site e espera uma
aprovação. Na aba **Actions**, abra a execução mais recente e clique em
**Review deployments** para colocar o site no ar.

## Se algo der errado

- **Página em branco ou sem título:** confira os `---` e os espaços no começo
  das linhas.
- **"Missing entry":** o nome em `bibliography` não corresponde a nenhum arquivo
  de `_bibliography/`.
- **"Unknown member":** o `slug` não corresponde a nenhum arquivo de `_members/`.
