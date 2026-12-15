# Module 2 — Mécanismes, Actionneurs & Structures Gonflables

**Cours :** DSN 230 — Prototypage pour le design UX (Automne 2026, ÉTS)  
**Étudiant :** Zachary Courchesne  

---

## Entrée 1 — Mécanique et actionnement par servomoteur : La catapulte
* **Images :** `IMAGES/catapulte_servo.jpg`
* **Objectif :** Explorer la transmission de mouvement mécanique et le contrôle d'un actionneur (servomoteur) à partir d'un microcontrôleur pour générer une action physique rapide.
* **Processus et fabrication :**
  * Construction d'une structure de catapulte en carton ondulé avec un bras de lancement articulé autour d'un pivot cylindrique en carton.
  * Couplage mécanique entre le palonnier d'un micro-servomoteur (SG90) et le bras de la catapulte à l'aide d'une tige de traction et de guides en carton collés sur le socle.
  * Programmation des angles de rotation du servomoteur pour armer puis relâcher le mécanisme de lancement.
* **Observations et apprentissages :**
  * La rigidité du socle et l'alignement du point d'ancrage du servomoteur sont déterminants : si le carton fléchit sous la tension, une partie de la force du moteur est absorbée avant d'atteindre le bras de lancement.
  * Comprendre le rapport de levier et la conversion d'un mouvement rotatif (servomoteur) en mouvement de bascule.

---

## Entrée 2 — Pneumatique et actionneurs souples (*Soft Robotics*) : Tube d'air gonflable
* **Images :** `IMAGES/gonflable_pompe.jpg`, `IMAGES/gonflable_courbure.jpg`
* **Objectif :** Concevoir un actionneur pneumatique souple capable de changer de forme et de se courber sous l'effet de la pression d'air contrôlée par code.
* **Processus et fabrication :**
  * Découpe et assemblage d'une gaine tubulaire étanche en film plastique souple, raccordée à un tuyau d'alimentation en silicone.
  * Ajout de contraintes mécaniques localisées (bandes de ruban adhésif / pliages) le long de la paroi interne de la courbe afin d'orienter la déformation du tube lors du gonflage.
  * Pilotage d'une mini-pompe à air DC via un circuit de commande (relais/transistor) programmé dans Arduino IDE pour alterner les cycles de gonflage et de dégonflage.
* **Observations et apprentissages :**
  * Sans contrainte asymétrique sur la paroi, un tube souple gonflé cherche simplement à devenir droit ; l'ajout de points de retenue permet de programmer une courbure prévisible en spirale ou en crochet.
  * L'étanchéité de la jonction entre le tuyau rigide de la pompe et l'enveloppe plastique souple est critique pour maintenir la pression et obtenir un mouvement fluide.

---

## Structure du dossier `MODULE_2/`

```text
MODULE_2/
├── README.md
└── IMAGES/
    ├── catapulte_servo.jpg
    ├── gonflable_pompe.jpg
    └── gonflable_courbure.jpg