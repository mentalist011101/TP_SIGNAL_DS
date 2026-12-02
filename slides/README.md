# Présentation Beamer

Présentation scientifique concise : problème → architecture → méthode → application → résultats →
conclusion, avec démonstration obligatoire. Une vidéo de démonstration de secours est préparée en S5.

Coordonnée par Nicole. Le déroulé et le partage de la parole sont dans [plan.md](plan.md).

## Contenu

- `main.tex` : les diapositives (format 16:9), puis les annexes réservées aux questions du jury.
- `figures/` : copies des figures de `report/figures/`, de `docs/uml/images/` et du schéma
  d'architecture IA. Le dossier est complet : `slides/` se compile seul.

Tous les chiffres viennent du rapport, donc des fichiers de `training/results/`.

## Compiler

**Sur Overleaf (rien à installer)** : compresser le dossier `slides/` en `.zip`, puis
*New Project → Upload Project*. Le compilateur par défaut (pdfLaTeX) suffit.

**En local** : avec MiKTeX ou TeX Live, `pdflatex main.tex` deux fois (la seconde fois pour le
nombre total de diapositives).
