# Module 1 — Électronique, Programmation & E-textiles

**Cours :** DSN 230 — Prototypage pour le design UX (Automne 2026, ÉTS)  
**Étudiant :** Zachary Courchesne  
**Matériel :** Adafruit Circuit Playground Express  

---

## Introduction
Ce répertoire documente mes expérimentations pratiques et mes prototypes réalisés lors des quatre séances du Module 1 autour du prototypage électronique, de la programmation événementielle par blocs (MakeCode), de la programmation textuelle en C++ (Arduino / VS Code) et des interfaces textiles conductrices (*e-textiles*).

---

## Cours 1 — Prise en main et détection sonore (`Détecteur_de_son` & `Light_coin`)
* **Fichiers :** `CODE/Detecteur_de_son.uf2`, `CODE/Light_coin.uf2`
* **Objectif :** Découvrir la carte Adafruit Circuit Playground Express (microcontrôleur ATSAMD21, 10 DEL NeoPixels, microphone intégré) et la logique événementielle (`on start`, `forever`, capteurs) sur MakeCode.
* **Réalisation :**
  * Programmation d'un **détecteur de son** en classe : le microphone intégré capte un bruit fort (`on loud sound`) et allume l'anneau de DEL NeoPixels en blanc pendant 2 secondes avant de l'éteindre.
  * Création d'une animation lumineuse séquentielle (`Light_coin`) alternant des motifs de DEL allumées et éteintes sur l'anneau.
* **Apprentissages :** Comprendre le fonctionnement d'un circuit fermé, les règles d'alimentation de la carte (ne jamais combiner batterie et micro-USB) et la traduction d'un signal sonore en rétroaction lumineuse.

---

## Cours 2 — Variables, conditions et logique interactive (`Stop_Ironman`)
* **Fichier :** `CODE/Stop_Ironman.uf2`
* **Objectif :** Mobiliser les variables, les structures conditionnelles (`if / else`) et les capteurs intégrés (accéléromètre, boutons) dans MakeCode pour concevoir un objet interactif ou spéculatif.
* **Réalisation :** Conception du prototype **Stop Ironman**, inspiré du répulseur palmaire d'Iron Man. Lorsqu'un geste ou une pression est détecté, le système déclenche une montée en fréquence sonore accompagnée d'un retour lumineux sur les NeoPixels.
* **Apprentissages :** Traduire un geste physique en condition logique, structurer le déroulement d'une interaction et synchroniser des effets sonores et visuels.

---

## Cours 3 — Transition vers le code textuel (`Roue_de_la_fortune`)
* **Fichiers :** `CODE/Roue_de_la_fortune.ino` (et prototype MakeCode `CODE/Roue_de_la_fortune.uf2`)
* **Objectif :** Passer de la programmation visuelle par blocs au code textuel en C++ (`setup()`, `loop()`, bibliothèque `Adafruit_CircuitPlayground`).
* **Réalisation :** Développement d'une **Roue de la fortune** interactive en code textuel. Le programme fait défiler une séquence lumineuse sur les 10 DEL NeoPixels (alternance de rouge et de blanc) accompagnée d'une mélodie progressive jusqu'à l'arrêt sur une case finale.
* **Apprentissages :** Maîtriser la syntaxe C++ (variables typées, boucles `for`, conditions `if / else if`), gérer l'indexation des DEL (`0` à `9`) et déboguer le code dans un environnement de développement textuel.

---

## Cours 4 — Interfaces tactiles textiles (*E-textiles*)
* **Fichier :** `CODE/Sound_light_touch.ino` (code fourni en classe)
* **Objectif :** Intégrer un circuit électronique sur un support textile à l'aide de fil conducteur et exploiter les broches capacitives (`readCap()`) de la Circuit Playground Express.
* **Réalisation :**
  * Couture à la main (point de devant / *running stitch* et nœuds de tailleur) de **4 boutons-pression métalliques** sur tissu reliés aux entrées capacitives (`A1`, `A3`, `A4`, `A7`) de la carte.
  * Téléversement et test du code Arduino fourni par l'enseignante permettant de calibrer la valeur capacitive de base au démarrage et d'allumer l'anneau de DEL d'une couleur distincte (rouge, vert, bleu, jaune) au toucher de chaque bouton métallique.
* **Documentation visuelle :**
  * **`IMAGES/etextile_couture.jpg`** — Vue d'ensemble du circuit cousu au fil conducteur reliant la Circuit Playground Express aux 4 zones tactiles sur tissu beige.  
    ![Circuit cousu sur tissu](IMAGES/etextile_couture.jpg)
  * **`IMAGES/etextile_test.jpg`** — Test d'interaction tactile sur le montage alimenté par boîtier à piles.  
    ![Test d'interaction e-textile](IMAGES/etextile_test.jpg)
* **Apprentissages :** Isoler les pistes conductrices pour éviter les courts-circuits sur tissu souple, assurer une connexion mécanique solide sur les pads de la carte et comprendre la calibration d'un capteur capacitif.

---

## Structure du dossier `MODULE_1/`

```text
MODULE_1/
├── README.md
├── IMAGES/
│   ├── etextile_couture.jpg
│   └── etextile_test.jpg
└── CODE/
    ├── Detecteur_de_son.uf2
    ├── Light_coin.uf2
    ├── Stop_Ironman.uf2
    ├── Roue_de_la_fortune.ino
    ├── Roue_de_la_fortune.uf2
    └── Sound_light_touch.ino