
## CONCEPTION THÉORIQUE

Les idées suivantes visent à déterminer l'étendue totale du projet.

* Calculer les **cycles** dans une langue donnée.
  * Ceci dépend du dictionnaire utilisée.
  * Des jeux de données pourraient être bâtis à partir des différents
    dictionnaires afin d'en faire certains calculs comme la moyenne et les
    extrêmes.
* **Longueur du plus court chemin vers un mot** (non symétrique): Nombre de
  sauts (de définition) nécessaire avant de tomber sur un autre mot.
* **Région d'un mot**: retourner un graphe du voisinage d'un mot d'une longueur
  donneé.
  * Simplification des cycles. Dès qu'on entre dans un cycle, la longueur du
    parcours depuis le nœud initial n'augmente plus. On n'accumle donc pas
    d'information en double pour rien.
  * Fonction d'affichage de ce graphe. Une sortie en format graphviz serait
    sûrement le plus raisonnable.
* Le projet pourrait tourner en une bibliothèque permettant l'accès à ses
  différentes fonctions. Plus particulièrement, les fonctions suivantes seraient
  pertinentes:

## CONCEPTION TECHNIQUE

Les fonctionnalités et composants du projets:

* **Lecture de fichier, désérialisation**: importation des données d'un
  dictionnaire.
* **Sérialisation d'un graphe**: enregistrement du graphe dans un fichier. Cela
  permet d'éviter de refaire la construction du graphe en lisant simplement
  celui-ci à partir d'un fichier.
* **Interface**
  * Communication entre l'application et la bibliothèque.
  * Programme de base faisant appel à chaque fonctionnalité par l'intermédiaire
    de la ligne de commande (getopt).
* **Logique**: tous les calculs de cycles, "distance", etc.

### Structures de données

* Data.Graph: calculs des cycles et distance.
* Data.Set: construction du graphe.

### Procédés

**Construction du graphe**

On lit le fichier et on effectue l'étape suivante pour tous les mots `m` du
dictionnaire: pour tous les mots dans la définition de `m`, on ajoute dans
*l'ensemble* des arêtes `(m, c)` où `c` est un mot contenu dans la définition
de `m`.

Une fois l'ensemble des mots créée, on convertie cet ensemble en un graphe et on
effectue les calculs nécessaires.

**Détection d'un cycle**

L'approche de [Johnson (1970)][johnson] est la première idée à exploiter.
Éventuellement, la stratégie pourrait être améliorée en optant pour [une approche
en parallèle][parallele] (dérivée de celle de Johnson).

[johnson]: https://www.cs.tufts.edu/comp/150GA/homeworks/hw1/Johnson%2075.PDF
[parallele]: https://ieeexplore.ieee.org/document/8482857

**Longueur du plus court chemin**

Utilisation de `Data.Graph.dfs`. À partir de l'arbre sous tendant, on compte le
nombre de pas.

*Optimisation*: implémenter une recherche dfs à la main en retournant tout de
suite le résultat lorsque possible.

<!-- vim: set sts=2 ts=2 sw=2 tw=80 et :-->

