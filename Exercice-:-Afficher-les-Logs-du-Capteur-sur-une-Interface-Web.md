### Objectifs

1. Récupérer les logs d’états du capteur stockés dans un fichier ou une base de données.
2. Afficher ces logs sur une interface web, en mettant en place une mise à jour automatique pour suivre l’état en temps réel.

---

### Étape 1 : Stockage des Logs dans une Base de Données MySQL

Pour cet exercice, nous allons utiliser une base de données MySQL pour stocker les logs. Assure-toi d'avoir une base de données prête et crée une table pour les logs.

**Table `logs_capteur` :**

```sql

CREATE TABLE logs_capteur (
    id INT AUTO_INCREMENT PRIMARY KEY,
    etat INT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

**Explication** :

- **`id`** : Identifiant unique pour chaque log.
- **`etat`** : État du capteur (1 pour mouvement détecté, 0 pour aucun mouvement).
- **`timestamp`** : Date et heure de chaque enregistrement.

---

### Étape 2 : Modifier le Serveur PHP pour Enregistrer les Logs dans la Base de Données

Mise à jour du fichier `api_etat.php` pour insérer chaque état reçu dans la base de données.

**Code PHP mis à jour (`api_etat.php`) :**

```php

<?php
header("Content-Type: application/json");

// Connexion à la base de données
$servername = "localhost";
$username = "votre_username";
$password = "votre_password";
$dbname = "votre_nom_de_base";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die(json_encode(["status" => "error", "message" => "Erreur de connexion à la base de données"]));
}

// Récupération des données JSON envoyées
$donnees = json_decode(file_get_contents("php://input"), true);

if (isset($donnees["etat"])) {
    $etat = $donnees["etat"];

    // Enregistrement de l'état dans la base de données
    $stmt = $conn->prepare("INSERT INTO logs_capteur (etat) VALUES (?)");
    $stmt->bind_param("i", $etat);
    $stmt->execute();
    $stmt->close();

    echo json_encode(["status" => "success", "etat_recu" => $etat]);
} else {
    echo json_encode(["status" => "error", "message" => "Etat non fourni"]);
}

$conn->close();
?>

```

---

### Étape 3 : Créer l'Interface Web pour Afficher les Logs

Nous allons créer une page web simple qui interroge l'API pour récupérer les logs et les affiche sous forme de tableau.

1. **Code HTML/CSS/JavaScript** pour l'interface (`logs.html`) :
    
    ```html
    
    <!DOCTYPE html>
    <html lang="fr">
    <head>
        <meta charset="UTF-8">
        <title>Logs du Capteur</title>
        <style>
            body { font-family: Arial, sans-serif; }
            table { width: 100%; border-collapse: collapse; }
            th, td { padding: 8px; text-align: left; border-bottom: 1px solid #ddd; }
            th { background-color: #f2f2f2; }
        </style>
    </head>
    <body>
        <h2>Logs du Capteur de Mouvement</h2>
        <table id="logsTable">
            <thead>
                <tr>
                    <th>ID</th>
                    <th>État</th>
                    <th>Timestamp</th>
                </tr>
            </thead>
            <tbody></tbody>
        </table>
    
        <script>
            // Fonction pour charger les logs depuis l'API
            async function chargerLogs() {
                try {
                    const response = await fetch('api_get_logs.php');
                    const logs = await response.json();
    
                    const tbody = document.querySelector('#logsTable tbody');
                    tbody.innerHTML = ""; // Réinitialiser le tableau
    
                    logs.forEach(log => {
                        const row = document.createElement('tr');
                        row.innerHTML = `<td>${log.id}</td><td>${log.etat ? "Mouvement détecté" : "Pas de mouvement"}</td><td>${log.timestamp}</td>`;
                        tbody.appendChild(row);
                    });
                } catch (error) {
                    console.error("Erreur lors du chargement des logs:", error);
                }
            }
    
            // Charger les logs toutes les 5 secondes
            setInterval(chargerLogs, 5000);
            chargerLogs();
        </script>
    </body>
    </html>
    
    ```
    
2. **Explications du Code** :
    - **Structure HTML** : Un tableau simple avec des en-têtes pour ID, État, et Timestamp.
    - **JavaScript** : La fonction `chargerLogs` envoie une requête à une API PHP qui renvoie les logs au format JSON. Ces logs sont ensuite ajoutés dynamiquement dans le tableau.
    - **setInterval** : Cette fonction permet de rafraîchir les données toutes les 5 secondes, pour afficher les nouveaux états en temps réel.

---

### Étape 4 : Créer l’API PHP pour Récupérer les Logs (`api_get_logs.php`)

Ce fichier va interroger la base de données et renvoyer les logs en JSON pour être affichés sur l’interface.

```php

<?php
header("Content-Type: application/json");

$servername = "localhost";
$username = "votre_username";
$password = "votre_password";
$dbname = "votre_nom_de_base";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die(json_encode(["status" => "error", "message" => "Erreur de connexion à la base de données"]));
}

// Récupère les logs
$sql = "SELECT * FROM logs_capteur ORDER BY timestamp DESC LIMIT 50"; // Limiter pour les performances
$result = $conn->query($sql);

$logs = [];

if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        $logs[] = [
            "id" => $row["id"],
            "etat" => $row["etat"],
            "timestamp" => $row["timestamp"]
        ];
    }
}

echo json_encode($logs);
$conn->close();
?>

```

**Explication** :

- **Requête SQL** : Récupère les 50 derniers logs du capteur.
- **JSON** : Encode les résultats en JSON pour que `logs.html` puisse les interpréter et afficher les informations.

---

### Résultats attendus

Après avoir configuré le système :

1. L’interface `logs.html` se met à jour toutes les 5 secondes.
2. Elle affiche les dernières entrées du capteur, permettant ainsi une visualisation en temps réel de l’état du détecteur de mouvement.

---

### Discussion et Améliorations

- **Optimisation** : On pourrait paginer les résultats pour afficher les anciens logs ou ajouter un filtre de dates.
- **Alertes** : Envoyer des notifications en cas de détection de mouvement peut être une extension utile.
- **Design Responsive** : Ajouter du CSS pour une meilleure lisibilité sur les appareils mobiles.

En réalisant cet exercice, les participants renforceront leur compréhension de l’intégration des microcontrôleurs avec une application web, tout en apprenant à exploiter des données en temps réel de façon interactive.