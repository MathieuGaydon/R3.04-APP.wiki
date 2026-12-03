# I - Objet composite

# II - Patron de conception : Stratégie (*Strategy*)

### 1- La Définition

* **Nom :** Stratégie (*Strategy* en anglais)
* **Famille :** Comportement (*Behavioral* en anglais) — il organise la collaboration entre les objets et la répartition des responsabilités.
* **Intention :** Définir une famille d'algorithmes, encapsuler chacun d'eux dans une classe dédiée et les rendre interchangeables à l'exécution, indépendamment du code client qui les utilise.
* **Principe clé :** *<< Séparer ce qui varie de ce qui demeure constant >>* et *<< Programmer selon une interface, pas selon une implémentation >>*. Concrètement c'est une façon de faire (un algorithme ou une méthode de travail par exemple) isolée dans une classe à part.

---

### 2- Vulgarisation : Comprendre rapidement

Il faut imaginer ça comme une **vieille console de jeux à cartouches** :

* **Sans le patron Stratégie :** On a une console avec un seul jeu qui est soudé avec la console. En conséquent, pour changer de jeu, il faudrait changer de console ou alors la modifier en la démontant.
* **Avec le patron Stratégie :** La console possède un **port adapté qui peut lire les cartouches** (l'**Interface**). Chaque jeu est une cartouche séparée (**Stratégie Concrète**). La console (**Contexte**) ne connaît pas les détails internes du jeu, elle sait juste lancer la cartouche insérée. On peut aussi changer de cartouche quand on le veut sans toucher à la console.

**En programmation :** Plutôt que d'écrire de gros blocs `if / else` ou `switch` dans une classe pour gérer chaque variante possible (par exemple plusieurs façons de voler, trier ou payer), on définit une interface commune et on place chaque comportement dans sa propre classe interchangeable.

---

### 3- Le problème posé

Si on prend en exemple un jeu de simulation de canards :

1. **Point de départ :** Une classe `Canard` possède `nager()`, `cancaner()` (le bruit des canards) et `afficher()`. Des classes comme `Colvert` ou `Mandarin`, des races différentes de canards, en héritent.
2. **Nouveau besoin :** On veut faire voler les canards et on ajoute donc `voler()` dans `Canard`.
3. **Le problème avec l'héritage :** Si on ajoute un `CanardEnPlastique` ou un `Leurre` qui hérite de `Canard`, ils héritent aussi de `voler()` alors qu'ils ne peuvent normalement pas voler.
4. **Limites d'une redéfinition << à la main >> :**
   * Il faut penser à redéfinir `voler()` dans chaque classe qui ne vole pas.
   * Si plusieurs classes partagent le même comportement (ex. : vol avec réacteur), on risque de dupliquer le code.
   * Le comportement est figé à la compilation : un canard ne peut pas en changer dynamiquement pendant l'exécution.

**La solution Stratégie :** On extrait les comportements qui peuvent varier (`ComportementVol`, `ComportementCancan`) dans des interfaces dédiées et `Canard` leur délègue l'exécution.

---

### 4. Structure UML

Le patron repose sur la **composition** (relation *<< a un >>*) entre le contexte et la stratégie :

1. **Contexte (`Canard`) :** Conserve une référence vers une interface de stratégie et lui délègue l'action (`effectuerVol()`), tout en permettant de la remplacer (`setComportementVol(...)`).
2. **Stratégie (`ComportementVol`) :** Interface commune déclarant la méthode d'action (`voler()`).
3. **Stratégies Concrètes (`VolerAvecDesAiles`, `NePasVoler`, `PropulsionAReaction`) :** Implémentent chacune un algorithme particulier.

```text
+---------------------------------------------------+
|                     Canard                        |
|                    (Contexte)                     |
+---------------------------------------------------+
| - comportementVol : ComportementVol               |
+---------------------------------------------------+
| + effectuerVol() : void   --> comportementVol.voler()
| + setComportementVol(cv : ComportementVol) : void |
| + nager() : void                                  |
| + afficher() : void                               |
+---------------------------------------------------+
                         |
                         | composition (délégation)
                         v
            +-------------------------+
            |     <<interface>>       |
            |     ComportementVol     |
            |       (Stratégie)       |
            +-------------------------+
            | + voler() : void        |
            +-------------------------+
                         ^
                         | implémente
         +---------------+---------------+
         |                               |
+-------------------+           +-------------------+
| VolerAvecDesAiles |           |    NePasVoler     |
| (StratégieConc.A) |           | (StratégieConc.B) |
+-------------------+           +-------------------+
| + voler() : void  |           | + voler() : void  |
+-------------------+           +-------------------+
```


### 5. Exemple de code
```
public class SimulateurCanards {

    interface ComportementVol {
        void voler();
    }

    static class VolerAvecDesAiles implements ComportementVol {
        @Override
        public void voler() {
            System.out.println("Je vole avec des ailes !");
        }
    }

    static class NePasVoler implements ComportementVol {
        @Override
        public void voler() {
            System.out.println("Je ne sais pas voler.");
        }
    }

    static class PropulsionAReaction implements ComportementVol {
        @Override
        public void voler() {
            System.out.println("Je vole a la vitesse d'un reacteur !");
        }
    }

    static abstract class Canard {
        protected ComportementVol comportementVol;

        public void effectuerVol() {
            comportementVol.voler();
        }

        public void setComportementVol(ComportementVol nouveauComportement) {
            this.comportementVol = nouveauComportement;
        }

        public abstract void afficher();
    }

    static class PrototypeCanard extends Canard {
        public PrototypeCanard() {
            this.comportementVol = new NePasVoler();
        }

        @Override
        public void afficher() {
            System.out.println("Je suis un prototype de canard.");
        }
    }
}
```