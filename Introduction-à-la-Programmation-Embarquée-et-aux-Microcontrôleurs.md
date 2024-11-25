### 1. Introduction à la Programmation Embarquée

**Objectif : Comprendre ce qu’est la programmation embarquée et pourquoi elle est utilisée.**

- **Programmation embarquée** : Il s’agit de programmer un système électronique autonome pour accomplir des tâches spécifiques. Contrairement aux ordinateurs classiques, les systèmes embarqués n’ont souvent pas d’écran, de clavier, ni de souris.
- **Exemples d'utilisation** : Électroménagers (lave-linge, micro-ondes), équipements médicaux, voitures, et objets connectés.
- **Pourquoi c’est important** : La plupart des objets autour de nous fonctionnent grâce à la programmation embarquée. Elle permet d’automatiser des tâches, de recueillir des données, et d’interagir avec l’environnement de manière autonome.

**Exercice :** Demander aux participants d’identifier des objets autour d’eux qui pourraient utiliser des microcontrôleurs.

---

### 2. Introduction aux Microcontrôleurs

**Objectif : Comprendre le rôle d'un microcontrôleur et découvrir ses composants de base.**

- **Définition** : Un **microcontrôleur** est un petit ordinateur intégré dans un circuit qui contient un processeur, de la mémoire, et des interfaces pour se connecter à des périphériques (capteurs, moteurs, etc.).
- **Fonctionnement** : Il exécute un programme pour contrôler un ou plusieurs composants électroniques.
- **Composants de base** :
    - **Processeur** : Cerveau du microcontrôleur, il exécute les instructions.
    - **Mémoire (RAM et ROM)** : RAM pour stocker temporairement les données, ROM (ou mémoire flash) pour stocker le programme.
    - **Ports d’entrées/sorties** : Utilisés pour connecter des capteurs, des boutons, des LEDs, etc.
- **Exemples de microcontrôleurs populaires** :
    - **Arduino** (simple pour débuter),
    - **ESP32** (plus puissant et inclut Wi-Fi/Bluetooth),
    - **STM32** (utilisé dans des applications industrielles).

---

### 3. Prise en Main d’un Microcontrôleur avec Arduino

**Objectif : Expliquer la programmation d’un microcontrôleur avec un exemple simple.**

- **Pourquoi Arduino ?** Arduino est un microcontrôleur facile d’accès pour débuter, avec une interface de programmation simple.
- **Environnement de Développement (IDE)** : Le logiciel Arduino IDE est utilisé pour écrire et téléverser du code sur l'Arduino.
- **Premier Code : Clignotement d'une LED (Exemple "Blink")**
    - Ce code est souvent utilisé comme première introduction à la programmation embarquée. Il permet de faire clignoter une LED connectée à l'Arduino.

```c

// Ceci est un code Arduino pour faire clignoter une LED

void setup() {
    // configure le pin 13 comme une sortie
    pinMode(13, OUTPUT);
}

void loop() {
    digitalWrite(13, HIGH); // allume la LED
    delay(1000);            // attend 1 seconde
    digitalWrite(13, LOW);  // éteint la LED
    delay(1000);            // attend 1 seconde
}

```

**Explication du Code :**

- `setup()` : Cette fonction s’exécute une fois au démarrage. On y configure les pins (ici le pin 13) en entrée ou en sortie.
- `loop()` : Cette fonction s’exécute en boucle. On y définit les actions répétitives : allumer la LED, attendre, l’éteindre, attendre de nouveau.

**Démo Pratique :** Montrer comment brancher une LED et faire fonctionner le programme Blink.

---

### 4. Concepts Importants : Capteurs et Actionneurs

**Objectif : Comprendre les périphériques qu'on peut contrôler avec un microcontrôleur.**

- **Capteurs** : Dispositifs qui collectent des informations sur l’environnement (température, lumière, pression, etc.). Exemples :
    - **Capteur de température** : Utilisé pour réguler un chauffage ou mesurer la température ambiante.
    - **Capteur de lumière** : Utilisé pour allumer automatiquement les lumières lorsqu’il fait sombre.
- **Actionneurs** : Dispositifs qui effectuent des actions physiques (moteurs, LEDs, buzzers).
    - **Moteur** : Peut être contrôlé pour faire bouger un objet.
    - **LED** : S’allume pour indiquer une information.

---

### 5. Communication avec d'autres Systèmes

**Objectif : Introduire les protocoles de communication**

Pour des applications avancées, les microcontrôleurs communiquent avec d’autres appareils ou systèmes via des **protocoles de communication**.

- **Serial Communication (UART)** : Permet de transmettre des données entre l’ordinateur et l’Arduino, par exemple.
- **I²C et SPI** : Utilisés pour communiquer avec des capteurs ou d’autres microcontrôleurs.
- **Wi-Fi/Bluetooth** (ESP32) : Pour des projets IoT qui nécessitent une connexion sans fil.

---

### 6. Exercice Pratique : Construire une Mini-Application

Pour bien clôturer la session, il serait utile d'inclure un exercice qui combine plusieurs éléments.

### Exemple : Contrôler une LED via un Bouton

**Objectif** : Faire un exercice simple pour que les participants puissent toucher à la programmation de base et comprendre le fonctionnement d’un microcontrôleur.

```c

// Déclaration des pins pour la LED et le bouton
const int ledPin = 13;
const int buttonPin = 2;
int buttonState = 0;

void setup() {
    pinMode(ledPin, OUTPUT);      // Configure le pin de la LED en sortie
    pinMode(buttonPin, INPUT);     // Configure le pin du bouton en entrée
}

void loop() {
    buttonState = digitalRead(buttonPin);   // Lit l'état du bouton

    if (buttonState == HIGH) {              // Si le bouton est pressé
        digitalWrite(ledPin, HIGH);         // Allume la LED
    } else {
        digitalWrite(ledPin, LOW);          // Éteint la LED
    }
}

```

**Explication du Code :**

- On lit l’état du bouton (`digitalRead`).
- Si le bouton est pressé (HIGH), la LED s’allume.
- Sinon, la LED reste éteinte.

**Démo Pratique** : Brancher le bouton et la LED, puis exécuter le code.

---

### 7. Conclusion et Discussion

- **Discussion sur les applications possibles** : Demander aux participants quelles applications ils imaginent avec des microcontrôleurs.
- **Projets futurs** : Suggérer des projets plus avancés comme une station météo ou un robot simple.