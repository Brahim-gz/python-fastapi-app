# TP 8 – Reponses

## Q1

La matrice de base genere 2 x 3 = 6 jobs :

- `ubuntu-latest` avec Python 3.11, 3.12 et 3.13
- `windows-latest` avec Python 3.11, 3.12 et 3.13

## Q2

`exclude` retire `windows-latest` + Python 3.11 des 6 combinaisons. Il reste
5 jobs. `include` ajoute ensuite `ubuntu-latest` + Python 3.14 experimental :
6 jobs au total.

## Q3

La combinaison Python 3.14 est ajoutee par `include`, apres le traitement de
`exclude`. Un `exclude` ne peut donc pas retirer cette entree ajoutee. Pour
la supprimer, il faut enlever l'entree de `include` (ou conditionner le job).

## Q4

Avec `fail-fast: true`, GitHub Actions annule les jobs de matrice encore en
cours ou en attente apres un echec. Dans le run [#4](https://github.com/Brahim-gz/python-fastapi-app/actions/runs/46195018881),
2 jobs ont echoue, 4 ont ete annules et aucun n'a reussi. Ce run n'a toutefois
pas valide l'echec controle sur Windows : Ruff a echoue sur le fichier
temporaire `tests/test_break.py` (regle I001), avant l'etape pytest.

Avec `fail-fast: false`, les autres combinaisons continuent jusqu'a la fin meme
si certaines echouent. Cela ne transforme pas un echec en succes : le workflow
reste en echec si un job non experimental echoue. On choisit `true` pour
arreter rapidement une matrice apres un echec et economiser du temps de runner ;
on choisit `false` pour obtenir les resultats de toutes les plateformes et
versions lors d'un diagnostic ou d'une validation de compatibilite.

Le run de comparaison avec `fail-fast: false` n'a pas ete declenche. Les
resultats attendus avec le test temporaire corrige auraient ete des echecs sur
Windows et la poursuite des jobs Ubuntu, mais ils ne sont pas presentes ici
comme des resultats observes.

## Q5

`max-parallel: 2` limite les jobs simultanes. En entreprise, cela permet de
maitriser l'utilisation et le cout des runners, et de reduire la charge sur
des ressources partagees (bases de donnees, services de test ou environnements
de staging).
