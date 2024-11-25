## 1. Introduction à l’Intégration des APIs avec un Microcontrôleur

---

**Objectif : Comprendre pourquoi et comment un microcontrôleur peut communiquer avec un serveur distant.**

- **Pourquoi utiliser des APIs** :
    - Les APIs permettent aux appareils d'envoyer et de recevoir des données depuis un serveur ou une application distante.
    - Dans un contexte IoT, cela permet de centraliser les données pour les analyser, les afficher ou les utiliser à distance.
- **Avantage pour le projet** : En envoyant des données en temps réel (état d’un capteur de mouvement) via une API, on peut surveiller et interagir avec notre système à distance.

---

### 2. Préparation du Matériel et Configuration de Base

**Matériel requis :**

- **NodeMCU ESP8266**
- **Capteur de mouvement (PIR)** : Pour détecter la présence de mouvement.
- **Résistances et câbles** : Pour le branchement.

**Connexion du matériel :**

- Connecter le **capteur PIR** au **NodeMCU** :
    - **VCC** du capteur PIR au **3.3V** du NodeMCU
    - **GND** du capteur PIR au **GND** du NodeMCU
    - **Pin de sortie (OUT)** du capteur PIR à un pin digital du NodeMCU, par exemple **D2**.

---

### 3. Configuration de l'Environnement de Développement Arduino pour NodeMCU

- **Installer les bibliothèques nécessaires** : Assurez-vous que la carte NodeMCU ESP8266 est configurée dans l’IDE Arduino.
- **Ajouter la bibliothèque `ESP8266WiFi`** pour gérer la connexion Wi-Fi.

### 4. Écrire le Code de Base pour Connecter le NodeMCU au Wi-Fi et Envoyer des Données via HTTP

**Objectif** : Connecter le NodeMCU au réseau Wi-Fi, lire les données du capteur PIR et envoyer les données vers une API chaque fois qu’un mouvement est détecté.

1. **Configuration de la connexion Wi-Fi** :
    
    ```cpp
    
    #include <ESP8266WiFi.h>#include <ESP8266HTTPClient.h>const char* ssid = "Votre_SSID";          // Nom de votre réseau Wi-Fi
    const char* password = "Votre_MotDePasse"; // Mot de passe de votre Wi-Fi
    
    void setup() {
        Serial.begin(115200);
        WiFi.begin(ssid, password);
        Serial.print("Connexion au Wi-Fi");
        while (WiFi.status() != WL_CONNECTED) {
            delay(500);
            Serial.print(".");
        }
        Serial.println("Connecté !");
    }
    
    ```
    
2. **Lecture de l'état du capteur PIR et envoi via HTTP** :
    
    ```cpp
    
    const int pirPin = D2;         // Pin du capteur PIR
    int lastState = LOW;           // Dernier état du capteur
    
    void loop() {
        int motionState = digitalRead(pirPin);  // Lit l'état du capteur PIR
    
        // Si un mouvement est détecté (HIGH) ou s'il change d'état
        if (motionState != lastState) {
            lastState = motionState;
    
            if (WiFi.status() == WL_CONNECTED) {  // Vérifie si le Wi-Fi est connecté
                HTTPClient http;
                String serverURL = "http://votre_api_endpoint.com/etat_capteur";
    
                // Prépare les données JSON à envoyer
                String jsonData = "{\"etat\":" + String(motionState) + "}";
    
                // Configurer la requête HTTP POST
                http.begin(serverURL);
                http.addHeader("Content-Type", "application/json");
                int httpResponseCode = http.POST(jsonData);
    
                if (httpResponseCode > 0) {
                    String response = http.getString();
                    Serial.println("Reponse du serveur: " + response);
                } else {
                    Serial.println("Erreur de requête");
                }
    
                http.end();
            }
        }
    
        delay(500);  // Petit délai pour éviter d'envoyer trop de requêtes
    }
    
    ```
    

**Explication du code :**

- Le NodeMCU se connecte au réseau Wi-Fi.
- Il lit l’état du capteur PIR. Si un changement d'état est détecté, le NodeMCU envoie l’information sous forme de requête **HTTP POST** au serveur.
- L’état (0 ou 1) est envoyé en format JSON (`{"etat":1}` pour mouvement détecté, `{"etat":0}` pour aucun mouvement).

---

### 5. Mise en Place du Serveur API pour Recevoir les Données

Pour faciliter la gestion des requêtes, nous utiliserons **PHP** pour créer un serveur API basique qui recevra et stockera l’état du détecteur de mouvement.

**Code PHP (api_etat.php)** :

```php

<?php
// Code pour recevoir les données de NodeMCU
header("Content-Type: application/json");

// Récupère les données envoyées
$donnees = json_decode(file_get_contents("php://input"), true);

if (isset($donnees["etat"])) {
    $etat = $donnees["etat"];
    // Enregistrer ou traiter l'état ici
    file_put_contents("etat_capteur.txt", "Etat actuel : " . $etat);
    echo json_encode(["status" => "success", "etat_recu" => $etat]);
} else {
    echo json_encode(["status" => "error", "message" => "Etat non fourni"]);
}
?>

```

**Explication du Code PHP** :

- Le serveur reçoit les données en JSON et les décode pour en extraire l’état du capteur.
- Il stocke cet état dans un fichier (ou dans une base de données si nécessaire).
- Ensuite, il répond au NodeMCU avec un message de succès.

---

### 6. Exercice Pratique : Tester la Communication en Temps Réel

**But de l’exercice** :

1. Exécuter le code NodeMCU pour envoyer l’état du capteur.
2. Vérifier que l’état est correctement enregistré sur le serveur.

**Vérifications** :

- Activer le capteur de mouvement et observer les logs du NodeMCU.
- Consulter le fichier `etat_capteur.txt` ou la réponse JSON renvoyée par l'API pour voir si l'état est bien mis à jour.

---

### 7. Résumé et Discussion

- **Bilan de la session** :
    - Comment un microcontrôleur peut se connecter à un réseau et communiquer avec un serveur.
    - L’importance des APIs pour partager des données en temps réel.
- **Discussion** :
    - Cas d'utilisation pratiques de cette technologie : surveillance de sécurité, gestion d’objets connectés, etc.

En suivant ce programme, tes participants auront une vue claire sur l’intégration des microcontrôleurs dans des systèmes IoT connectés, et seront prêts à explorer des applications plus avancées. Bon succès avec ta session !