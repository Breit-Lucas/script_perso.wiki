## Choix du linter

Pour l'IDE avec linter, j'ai décidé de choisir PyLint.
C'est un linter qui donne une note globale sur mon code.
Il note sur base de 5 types d'erreurs potentielles : 

* C (Convention) : Problèmes de style (noms de variables, etc.).
* R (Refactor) : Recommandations pour rendre le code plus lisible.
* W (Warning) : Problèmes potentiels.
* E (Error) : Erreurs qui empêchent le code de fonctionner.
* F (Fatal) : Erreurs critiques.

_(Les 5 messages ci-dessus sont générés par ChatGPT)_

Il y'a pleins de moyen de configurer notre PyLint, on peut : 

* Lui demander de faire abstraction d'une règle ou plusieurs
* D'être moins stricte
* Changer le niveau de détail de l'analyse
* Ou même désactiver certaine(s) règle(s)

## Test du linter sur le code 

J'ai donc moi-même fait une requête à PyLint pour qu'il analyse mon code. Bon vu que mon code est généré par ChatGPT, il est fort proche de la perfection mais pas parfait non plus. 

![image](https://github.com/user-attachments/assets/919ff0ce-8aee-4a8b-9592-4c6898938ce8)

Ici, on a un score de 9.89/10. L'erreur qui justifie les 0.11 manquants est : _"C0304: Final newline missing (missing-final-newline)_
_"_.
Cela signifie qu'il manque une ligne vide à la fin de mon code, c'est une règle purement esthétique en python qui permet d'améliorer la lisibilité du code.

Je vais donc corriger l'erreur en ajoutant une ligne vide à la fin de mon code.

![image](https://github.com/user-attachments/assets/c167d74a-52c6-42a7-8517-f41ef7757043)

Et voilà, le résultat du code est bien 10/10. De plus, on peut voir qu'il nous donne le nombre de point(s) qu'on a gagné depuis la dernière analyse. Ce qui permet d'avoir une vision d'ensemble de l'amélioration progressive que l'ont pourrait avoir si notre code n'est pas complet, ...




