# Student Manager

**Calcul de moyennes scolaires · Python · Projet en équipe à l’EFREI Paris**

Une note de **0** et une note **absente** doivent-elles avoir le même effet sur une moyenne ? Avec 16 et 0, on obtient 8. Avec 16 et une case vide, on garde 16. Cette distinction a guidé mon travail sur Student Manager, une application destinée à aider les enseignants à consulter les notes de leur classe.

## Ma contribution

J’ai participé au calcul de la moyenne et à la planification du premier sprint au sein d’une équipe de quatre étudiants. Pour le calcul, je me suis intéressé à deux questions. Quelles notes peut-on retenir ? Que doit voir l’enseignant quand aucune note n’est exploitable ?

J’ai aussi préparé la page de planification du sprint. Le point important était de faire travailler ensemble les personnes chargées de la validation des notes, du calcul et des tests. Par exemple, pour vérifier qu’une moyenne est juste, l’équipe doit d’abord s’accorder sur le traitement d’une valeur hors barème.

## Vérifier la règle sur cinq exemples

Les données ci-dessous sont fictives. Les résultats attendus sont arrondis à deux décimales.

| Saisie sur 20 | Moyenne attendue | Pourquoi ? |
| --- | ---: | --- |
| 16 et 0 | 8,00 | Le zéro est une note valide. |
| 16 et une case vide | 16,00 | Une seule note compte dans le calcul. |
| 9, 14 et 15 | 12,67 | On divise 38 par 3 avant d’arrondir. |
| 12, 24 et 17 | 14,50 | La valeur 24 est signalée et exclue du calcul. |
| Aucune note valide | N/A | Aucune moyenne ne peut être calculée. |

### Un cas à suivre pas à pas

Pour **12, 24 et 17**, on écarte 24 car la note dépasse 20. Il reste deux notes, donc le calcul est **(12 + 17) ÷ 2 = 14,50**. Un test qui vérifierait uniquement la somme ne repérerait pas une division par trois. C’est pourquoi il faut aussi vérifier le résultat affiché.

## Ce que j’en retiens

Lors de la planification, « calculer une moyenne » paraît simple. Les exemples rendent la tâche beaucoup plus précise. Ils permettent de discuter du comportement attendu avec l’équipe et de savoir quoi vérifier une fois le calcul intégré à l’interface.

---

Présentation personnelle de [Pascal KUATE](https://github.com/kpsama13). Le code source du projet collectif reste dans le dépôt privé de l’équipe.
