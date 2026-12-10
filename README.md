# Cabalat Shabat dos Veglia Lacerda

> **קבלת שבת של משפחת וגליה לסרדה**

Sidur familiar composto em LaTeX (formato A5, `twoside`, páginas espelhadas com hebraico vocalizado à direita e transliteração + tradução em português à esquerda) que engloba o **Cabalat Shabat** e o **Maariv** para celebração em família.

A base para as orações, hebraico, português e transliteração, foi feita no *Nusach Ha-AriZal* (*Sidur Tehilat Hashem* / *Siddur Torah Or*). Ainda, foram incorporados elementos da tradição sefaradi (*Sidur Vatitpalel Chaná* e *Sidur Completo Sefaradi (Siddur Edot HaMizrach*)). Algumas passagens bíblicas nas orações foram retiradas da *Bíblia de Jerusalém* (2002) e do *Tanah Completo* (Editora Sêfer). Os textos do Novo Testamento em hebraico são da versão de F. Delitzsch.

## Estrutura do Repositório

- `main.tex` — documento principal (capa, índice, inclusão das seções e referências).
- `preamble.tex` — configuração tipográfica (LuaLaTeX/`babel`), fontes hebraicas, macro `\sidurpage`, numeração hebraica das seções e bibliografia ABNT (`biblatex`/`biber`).
- `all-in-one.cls` — classe base do documento (baseada em `article`).
- `bibl.bib` — referências bibliográficas no padrão ABNT.
- `sections/` — seções litúrgicas modulares:
  - `acendimento_velas.tex` (`א׳`) — Acendimento das Velas (*Hadlakat Nerot*)
  - `bencao_mae.tex` (`ב׳`) — Bênção da Mãe
  - `boas_vindas_louvores.tex` (`ג׳`) — Saudação, *Shalom Aleichem*, *Lechá Dodí*, Salmos 92 e 93, *Adonai Ahuvi*
  - `maariv.tex` (`ד׳`) — *Shemá* e Bênçãos do *Shemá*, *Amidá* de Shabat
  - `parasha.tex` (`ה׳`) — Parashá Semanal (reflexão devocional opcional)
  - `hinos_shabat.tex` (`ו׳`) — *Êshet Cháyil* (Provérbios 31:10–31)
  - `bencao_pai.tex` (`ז׳`) — Bênção do Pai (*Birkat HaBanim*)
  - `kidush.tex` (`ח׳`) — *Kidush* para a Noite de Shabat e Leitura Final (João 6:47–51, 53–54)

## Compilação

O projeto é editado e compilado valendo-se do **LuaLaTeX** e **Biber**, com as fontes `EB Garamond`, `Shlomo`, `Sofer Stam Sefarad` e `Frank Ruehl CLM` instaladas em `~/.local/share/fonts/`.

Via terminal, a sequência completa de compilação é:

```bash
lualatex main.tex
biber main
lualatex main.tex
lualatex main.tex
```

Para facilitar, usei a extensão *LaTeX Workshop* no **VSCodium**.