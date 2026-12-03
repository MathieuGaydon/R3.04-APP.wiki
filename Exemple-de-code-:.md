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