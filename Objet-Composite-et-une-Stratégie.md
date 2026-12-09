# I - Objet composite

### 1- La Définition

* **Nom :** Objet composite (*Composite* en anglais)
* **Famille :** Structure (*Structural* en anglais) — il détermine comment organiser les classes et objet d'un programme dans une structure plus large, en séparant l'interface de l'implémentation.
* **Intention :** Composer des objets en structures arborescentes (en arbre) pour représenter des hiérarchies, afin que le code client puisse manipuler de manière uniforme un élément individuel (feuille) et une composition d'éléments (composite).
* **Principe clé :** Unifier les éléments simples et les conteneurs sous un type commun (`Boîte` / `Component`) pour propager les opérations récursivement dans l'arbre, tout en respectant le principe ouvert/fermé(*Open/Closed Principle*).

---

### 2- Vulgarisation : Comprendre rapidement

Il faut imaginer ça comme un **colis de livraison rempli de produits et de sous-boîtes** :

* **Sans le patron Objet composite:** Si l'on veut calculer le prix total d'un colis qui contient d'autre produits individuels et des boîtes plus petites (contenant elles-mêmes d'autre produits ou sous-boîtes), il faut ouvrir chaque niveau manuellement. Dès que l'imbrication devient profonde ou qu'on ajoute un nouveau type d'article ou un coût d'emballage, le code devient rigide et rempli de conditions.
* **Avec le patron Objet composite :** Un produit individuel et une boîte contenant plusieurs articles partagent la **même interface**. Quand on demande le prix à la boîte principal, elle demande simplement à chacun de ses enfants (qu'il soit un produit final ou une sous-boîte) de calculer son prix et additionne le tout, et ainsi de suite jusqu'au bout de l'arbre.

**En programmation :** Plutôt que de traiter différemment les objets isolés et les collections d'objets dans le code client, on leur donne un ancêtre commun. Le client appelle une unique méthode sur la boîte racine sans se soucier de sa nature ni de la profondeur de l'arborescence.

---

### 3- Le problème posé

Lorsqu'un modèle métier possède naturellement une **structure hiérarchique en arbre**(par exemple un système de commandes avec des cartons contenant des produits et d'autres cartons) :

1. **Point de départ :** On manipule des éléments terminaux simples(`Produit` avec un nom et un prix) et des conteneurs(`BoiteComposite`).
2. **Nouveau besoin :** On veut pouvoir imbriquer des boîtes les unes dans les autres sur plusieurs niveaux(une petite boîtes d'accessoires dans un carton moyen, lui-même dans un grand colis) et calculer le prix total de l'ensemble.
3. **Limites d'une classique :**
   * Une liste simple n'est pas prévue pour mélanger des objets individuels et d'autres listes imbriquées sans perdre en clarté.
   * Le code client doit vérifier le type de chaque élément (`instanceof` ou boucles imbriquées) pour savoir s'il s'agit d'un produit ou d'une sous-boîte.
   * L'ajout d'un nouveau type de produit ou d'un comportement spécifique sur les boîtes (comme le coût de l'emballage) oblige à modifier le code existant.

**La solution Objet composite:** Définir une interface commune (`Boîte`) implémentée à la fois par les feuilles (`Produit`) et les composites (`BoîteComposite`). Chaque produit retourne directement son prix, tandis que chaque boîte délègue le calcul à tous ses enfants.

---

### 4. Structure UML

Le patron repose sur quarte acteurs principaux articulés autour de l'implémentation d'une interface commune et de la composition récursive :

1. **Composant (`Boîte` / `Component`) :** Interface commune déclarant l'opération partagée(`calculerPrix`).
2. **Feuille (`Produit` / `Leaf`) :** Élément terminal qui n'a pas d'enfant. Il implémente `calculerPrix()` en retournant directement son propre prix.
3. **Composite (`BoiteComposite`/`Composite`) :** Manipule toute la structure uniquement à travers l'interface `Boîte`, sans connaître les classes concrètes des produits ou des sous-boîtes.

```text
+---------------------------------------------------+
|                   <<interface>>                   |
|                 Boîte (Component)                 |
+---------------------------------------------------+
| + calculerPrix(): double                          |
+---------------------------------------------------+
            ^                      ^
            | implémente           | implémente
+-------------------------+   +----------------------------+      0..*
|     <<interface>>       |   | BoîteComposite (Composite) | <>---------
|     ComportementVol     |   + ---------------------------+   enfants
|       (Stratégie)       |   | - enfants : List<Boîte>    |
+-------------------------+   + ---------------------------+
| + voler() : void        |   | + ajouter(b : Boîte)       |
+-------------------------+   | + supprimer (b : Boîte)    |
             ^                | + calculerPrix() : double  |
             |                +----------------------------+
             |                              |
             +--------------+---------------+
                            | utilise via boîte
                    +------------------+
                    | ServiceLivraison |
                    |     (Client)     |
                    +------------------+
```

### 5.1 Exemple 1


```java
public class ExempleCompositeColis {

    //1. Composant commun aux produits et aux boîtes
    public interface Boîte {
        double calculerPrix();
    }

    //2. Feuille : un produit individuel (élément terminal sans enfant)
    public static class Produit implements Boite {
        private final String nom;
        private final double prix;

        public Produit(String nom, double prix) {
            this.nom = nom;
            this.prix = prix;
        }

        public String getNom(){
            return nom;
        }

        @Override
        public double calculerPrix() {
            return prix;
        }
    }

    //3. Composite : une boîte pouvant contenir des produits et d'autres boîtes
    public static class BoîteComposite implements Boîte {
        private final List<Boite> enfant = new ArrayList<>();

        public void ajouter(Boite element) {
            enfant.add(element);
        }

        public void supprimer(Boite element) {
            enfant.remove(element);
        }

        @Override
        public double calculerPrix() {
            double total = 0;
            for (Boite enfant : enfants) {
                total += enfant.calculerPrix();
            }
            return total;
        }
    }

    //4. Client : calcule le prix d'un colis sans se soucier de son contenu
    public static class ServiceLivraison {
        public double calculerPrixCommande(Boite colis){
            return colis.calculerPrix();
        }
    }

    public static void main(String[] args) {
        // Création des produits (feuilles)
        Boite livre = new Produit("Livre designe Patterns", 35.00);
        Boite clavier = new Produit("Clavier mécanique", 90.00);
        Boite souris = new Produit("Souris sans fil", 45.00);

        //Création d'une petite boîte pour les accessoires
        BoîteComposite boiteAccessoires = new BoîteComposite();
        boiteAccessoires.ajouter(clavier);
        boiteAccessoires.ajouter(souris);

        //Création du colis principal
        BoîteComposite colisPrincipal = new BoîteComposite();
        colisPrincipal.ajouter(livre);
        colisPrincipal.ajouter(boiteAccessoires);

        //Calcul le prix total
        ServiceLivraison livraison = new ServiceLivraison();
        System.out.println("Prix total : " + livraison.calculerPrixCommande(colisPrincipal) + "€");
    }
}
```

### 5.2 Exemple 2

```java
// Supposons les imports déjà faits : ArrayList et List

// Composant : on crée l'interface commune 
// (ce qu'on peut faire avec l'objet, ici, exemple : getTailleKo(), ...)
interface ElementSysteme {
    String getNom();
    int getTailleKo();
    void afficher(String indentation);
}

// Feuille : l'élément qui implémente l'interface (ici, exemple : Fichier)
class Fichier implements ElementSysteme {
    private final String nom;
    private final int tailleKo;

    public Fichier(String nom, int tailleKo) {
        this.nom = nom;
        this.tailleKo = tailleKo;
    }

    @Override
    public String getNom() {
        return nom;
    }

    @Override
    public int getTailleKo() {
        return tailleKo;
    }

    @Override
    public void afficher(String indentation) {
        System.out.println(indentation + "- " + nom + " (" + tailleKo + " Ko)");
    }
}

// Composite : implémente la même interface et contient 
// une collection d'objets de cette interface (List<ElementSysteme>), 
// en déléguant l'appel à chacun d'eux (ici, exemple : Dossier)
class Dossier implements ElementSysteme {
    private final String nom;
    private final List<ElementSysteme> enfants = new ArrayList<>();

    public Dossier(String nom) {
        this.nom = nom;
    }

    public void ajouter(ElementSysteme element) {
        enfants.add(element);
    }

    public void retirer(ElementSysteme element) {
        enfants.remove(element);
    }

    @Override
    public String getNom() {
        return nom;
    }

    @Override
    public int getTailleKo() {
        int total = 0;
        for (ElementSysteme enfant : enfants) {
            total += enfant.getTailleKo();
        }
        return total;
    }

    @Override
    public void afficher(String indentation) {
        System.out.println(indentation + "+ [" + nom + "] (" + getTailleKo() + " Ko)");
        for (ElementSysteme enfant : enfants) {
            enfant.afficher(indentation + "  ");
        }
    }
}

// Test côté client
public class Test {
    public static void main(String[] args) {
        Fichier cv = new Fichier("cv.pdf", 250);
        Fichier photo = new Fichier("vacances.jpg", 1800);
        Fichier notes = new Fichier("notes.txt", 40);

        Dossier documents = new Dossier("Documents");
        documents.ajouter(cv);
        documents.ajouter(notes);

        Dossier racine = new Dossier("Dossier Personnel");
        racine.ajouter(documents);
        racine.ajouter(photo);

        racine.afficher("");
        System.out.println("Taille totale de 'Documents' : " + documents.getTailleKo() + " Ko");
    }
}
```

#### Sortie attendue 
```text
+ [Dossier Personnel] (2090 Ko)
  + [Documents] (290 Ko)
    - cv.pdf (250 Ko)
    - notes.txt (40 Ko)
  - vacances.jpg (1800 Ko)
Taille totale de 'Documents' : 290 Ko

```

> [!WARNING]
> Dans l'exemple 2, placer les méthodes `ajouter()` et `retirer()` dans l'interface commune `ElementSysteme` force la feuille `Fichier` à implémenter des opérations qui n'ont pas de sens pour elle : le code compile puisque le type déclaré est `ElementSysteme`, mais appeler `fichier.ajouter(...)` provoque une `UnsupportedOperationException` à l'exécution (ou un comportement silencieux trompeur si la méthode est vide), ce qui vaut mieux éviter en gardant ces méthodes uniquement sur `Dossier`.

---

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
``` java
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

    static class Canard {
        private ComportementVol comportementVol;

        public Canard() {
            this.comportementVol = new NePasVoler();
        }

        public Canard(ComportementVol comportementVol) {
            this.comportementVol = comportementVol != null ? comportementVol : new NePasVoler();
        }

        public void effectuerVol() {
            comportementVol.voler();
        }

        public void setComportementVol(ComportementVol cv) {
            this.comportementVol = cv != null ? cv : new NePasVoler();
        }

        public void nager() {
            System.out.println("Tous les canards flottent, meme les leurres !");
        }

        public void afficher() {
            System.out.println("Je suis un canard.");
        }
    }

    static class PrototypeCanard extends Canard {
        public PrototypeCanard() {
            super(new NePasVoler());
        }

        @Override
        public void afficher() {
            System.out.println("Je suis un prototype de canard.");
        }
    }

    public static void main(String[] args) {
        Canard prototype = new PrototypeCanard();
        prototype.afficher();
        prototype.nager();
        prototype.effectuerVol();
        prototype.setComportementVol(new PropulsionAReaction());
        prototype.effectuerVol();
    }
}
```