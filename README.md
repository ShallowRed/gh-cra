# gh cra

Extension de [GitHub CLI](https://cli.github.com/) qui écrit en PDF le relevé des contributions d'un compte GitHub à un dépôt sur un mois, à joindre à un compte rendu d'activité. Le PDF donne :

- les commits arrivés sur la branche par défaut, en auteur et en co-auteur, avec leurs lignes ;
- les PR fusionnées, les PR de collègues relues et les issues ouvertes, chacune avec son lien ;
- les commits, les PR relues et les issues de chaque semaine, en graphique ;
- les liens GitHub et les commandes git qui recalculent chaque total.

## Installation

Il faut [uv](https://docs.astral.sh/uv/), qui installe Playwright au premier lancement, et `gh` connecté au compte qui lit le dépôt (`gh auth login`). Le PDF s'imprime avec Google Chrome quand il est installé, sinon avec un Chromium que Playwright télécharge au premier lancement. Les graphiques sont faits avec [Observable Plot](https://observablehq.com/plot/), chargé depuis jsDelivr. [gum](https://github.com/charmbracelet/gum) est facultatif : avec lui, l'extension demande le dépôt, le compte et le mois qu'on n'a pas passés en option.

```bash
gh extension install ShallowRed/gh-cra
```

## Usage

Depuis n'importe quel dossier :

```bash
gh cra
```

Avec gum, l'extension demande le compte, le mois, puis le dépôt parmi ceux où le compte a contribué ce mois-là, classés par nombre de contributions. Le dépôt du dossier courant est proposé en premier. Sans gum, elle prend le dépôt du dossier courant, ou le seul dépôt où le compte a contribué ; quand il y en a plusieurs, elle les liste et demande l'option `--repo`.

Dans un script :

```bash
gh cra --repo owner/name --user login --month 2026-11
```

`gh cra --help` liste les options. Le PDF va dans `~/Downloads`, ou dans le dossier courant quand ce dossier manque. L'extension affiche son chemin en lien cliquable dans les terminaux qui les gèrent, puis, avec gum, propose d'ouvrir le PDF, de le montrer dans son dossier ou de copier son chemin.

## Police

Le texte prend la police du système, ou une famille de [Google Fonts](https://fonts.google.com/) déclarée dans `~/.config/gh-cra/config.toml` :

```toml
font = "Lexend Deca"
mono_font = "JetBrains Mono"
```

`mono_font` règle la police des commandes. L'option `--font` remplace `font` pour un relevé.

## Comment les chiffres sont comptés

- Un commit compte pour le compte qui en est le premier auteur. Un commit dont le message porte `Co-authored-by` avec une adresse du compte compte en co-auteur. Le graphique des contributeurs de GitHub additionne les deux.
- Une PR fusionnée dans la branche d'une autre PR compte dans les PR fusionnées, sans commit sur la branche par défaut.
- Les PR relues et les issues viennent du calendrier des contributions du profil GitHub, limité à 100 contributions de chaque type par relevé.
- Les jours sont ceux du fuseau de la machine. Le mois en cours s'arrête au jour du relevé.
