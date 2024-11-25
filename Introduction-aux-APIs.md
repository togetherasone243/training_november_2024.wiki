Reference code complet : https://github.com/togetherasone243/training_november_2024/tree/main/intro-apis

### Introduction : C'est quoi une API ?

**API** signifie **Application Programming Interface** (Interface de Programmation d’Application). Elle permet à différents logiciels de communiquer entre eux. Prenons un exemple :

- Imaginez que vous avez une application mobile de météo. Cette application doit obtenir des informations météorologiques. Plutôt que de chercher des informations partout sur internet, elle se connecte à une API météo. En appelant cette API, l’application peut obtenir les données de manière rapide et sécurisée.

**Pourquoi les APIs sont utiles ?**

- Elles permettent de séparer le front-end (interface utilisateur) du back-end (logique et données).
- Elles facilitent l’intégration avec d’autres services.
- Elles sont souvent utilisées pour créer des applications modernes, comme des applications mobiles ou des sites web dynamiques.

---

### JSON : Qu’est-ce que c’est ?

**JSON** signifie **JavaScript Object Notation**. C’est un format de données très simple, utilisé pour échanger des informations entre un serveur et un client (comme votre navigateur web ou une application mobile). Par exemple, si notre API retourne une liste de tâches, elle renverra quelque chose comme ceci en JSON :

```json

[
    { "id": 1, "title": "Faire les courses", "description": "Acheter du lait, des œufs et du pain" },
    { "id": 2, "title": "Finir le projet", "description": "Compléter la présentation pour lundi" }
]

```

**Pourquoi utiliser JSON ?**

- JSON est léger et facile à lire pour les humains et les machines.
- La majorité des langages de programmation comprennent JSON.
- JSON est devenu le format standard pour les APIs car il est simple et structuré.

---

### Plan de la Session : Construire une API en PHP pour gérer des "Tâches"

### Fonctionnalités de notre API (CRUD) :

1. **Créer** une tâche
2. **Lire** toutes les tâches ou une tâche spécifique
3. **Mettre à jour** une tâche
4. **Supprimer** une tâche

Nous allons d'abord faire cela avec du **PHP natif**, puis avec un **framework léger** comme **Slim** pour mieux structurer le code.

---

### Partie 1 : Création d'une API en PHP natif

### 1. Connexion à la base de données

Pour commencer, il nous faut une **connexion à notre base de données MySQL** où nous allons stocker nos tâches.

```php

<?php
$host = '127.0.0.1';
$db = 'tasks_db';
$user = 'root';
$pass = 'password';

try {
    $pdo = new PDO("mysql:host=$host;dbname=$db;charset=utf8", $user, $pass);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo "Erreur de connexion : " . $e->getMessage();
}
?>

```

### Explication :

- **PDO** : Une bibliothèque PHP qui facilite la connexion avec MySQL et exécute des requêtes.
- **Gestion des erreurs** : En cas d’erreur, un message d’erreur est affiché.

---

### 2. Créer une tâche (POST)

Maintenant, nous voulons que notre API puisse ajouter une nouvelle tâche dans la base de données.

```php

if ($_SERVER['REQUEST_METHOD'] == 'POST') {
    $title = $_POST['title'];
    $description = $_POST['description'];

    $stmt = $pdo->prepare("INSERT INTO tasks (title, description) VALUES (?, ?)");
    $stmt->execute([$title, $description]);

    echo json_encode(["message" => "Tâche créée avec succès !"]);
}

```

### Explication :

- **$_SERVER['REQUEST_METHOD']** : Vérifie si la requête est de type POST (indiquant que nous voulons créer une nouvelle tâche).
- **$_POST** : Récupère les données envoyées par le client (ici, le titre et la description de la tâche).
- **json_encode** : Retourne un message en format JSON pour que le client sache que l’opération a réussi.

---

### 3. Lire toutes les tâches (GET)

Pour récupérer la liste des tâches, nous utilisons une requête **GET**.

```php

if ($_SERVER['REQUEST_METHOD'] == 'GET') {
    $stmt = $pdo->query("SELECT * FROM tasks");
    $tasks = $stmt->fetchAll(PDO::FETCH_ASSOC);
    echo json_encode($tasks);
}

```

### Explication :

- **query()** : Exécute une requête SQL pour obtenir toutes les tâches.
- **fetchAll(PDO::FETCH_ASSOC)** : Récupère toutes les lignes sous forme de tableau associatif.
- **json_encode($tasks)** : Retourne la liste des tâches en format JSON.

---

### Partie 2 : Utiliser Slim Framework pour organiser notre API

Slim est un micro-framework PHP qui permet de créer facilement des APIs. Il est très léger et parfait pour les petites applications.

### Installation de Slim Framework

1. **Installer Composer** si ce n’est pas déjà fait ([getcomposer.org](http://getcomposer.org/)).
2. **Créer un projet Slim** :
    
    ```bash
    
    composer require slim/slim:"^4.0"
    composer require slim/psr7
    composer require vlucas/phpdotenv
    
    ```
    

---

### Structure du Projet Slim

1. **index.php** : Point d’entrée de l’API.
2. **src/** : Pour les routes et les contrôleurs.
3. **config/db.php** : Fichier de connexion à la base de données.

### 1. Configurer la base de données avec Slim

Dans `config/db.php` :

```php
<?php

class DB {
    public static function connect() {
        $host = $_ENV['DB_HOST'];
        $db = $_ENV['DB_NAME'];
        $user = $_ENV['DB_USER'];
        $pass = $_ENV['DB_PASS'];

        $dsn = "mysql:host=$host;dbname=$db;charset=utf8mb4";
        $pdo = new \PDO($dsn, $user, $pass);
        $pdo->setAttribute(\PDO::ATTR_ERRMODE, \PDO::ERRMODE_EXCEPTION);
        return $pdo;
    }
}

```

---

### 2. Créer les Routes CRUD avec Slim

Dans `index.php` :

```php
<?php
require 'vendor/autoload.php';

use Slim\Factory\AppFactory;

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

require 'config/db.php';

$app = AppFactory::create();

$app->addErrorMiddleware(true, true, true);
$app->addRoutingMiddleware();

// 1. Récupérer toutes les tâches
$app->get('/tasks', function ($request, $response) {
    $db = DB::connect();
    $stmt = $db->query("SELECT * FROM tasks");
    $tasks = $stmt->fetchAll(PDO::FETCH_ASSOC);
    $response->getBody()->write(json_encode($tasks));
    return $response->withHeader('Content-Type', 'application/json');
});

// 2. Ajouter une nouvelle tâche
$app->post('/tasks', function ($request, $response) {
    $db = DB::connect();
    $data = json_decode(file_get_contents('php://input'), true);
    $stmt = $db->prepare("INSERT INTO tasks (title, description) VALUES (?, ?)");
    $stmt->execute([$data['title'], $data['description']]);
    $response->getBody()->write(json_encode(["message" => "Task created successfully !"]));
    return $response->withHeader('Content-Type', 'application/json');
});

// 3. Mettre à jour une tâche
$app->put('/tasks/{id}', function ($request, $response, $args) {
    $db = DB::connect();
    $data = json_decode(file_get_contents('php://input'), true);
    $stmt = $db->prepare("UPDATE tasks SET title = ?, description = ? WHERE id = ?");
    $stmt->execute([$data['title'], $data['description'], $args['id']]);
    $response->getBody()->write(json_encode(["message" => "Task updated successfully !"]));
    return $response->withHeader('Content-Type', 'application/json');
});

// 4. Supprimer une tâche
$app->delete('/tasks/{id}', function ($request, $response, $args) {
    $db = DB::connect();
    $stmt = $db->prepare("DELETE FROM tasks WHERE id = ?");
    $stmt->execute([$args['id']]);
    $response->getBody()->write(json_encode(["message" => "Task deleted successfully !"]));
    return $response->withHeader('Content-Type', 'application/json');
});

$app->run();

```

fichier SQL de base : 
```sql
CREATE TABLE IF NOT EXISTS tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Optional: Insert some sample data
INSERT INTO tasks (title, description) VALUES
    ('First task', 'Description of the first task'),
    ('Second task', 'Description of the second task');
```
Pour démarrer le serveur `php -S localhost:7000` puis visiter `http://localhost:7000/tasks` pour voir la liste des tasks
---

### Conclusion

Avec PHP natif, nous avons vu comment créer une API simple. Slim Framework nous permet de structurer notre code plus proprement et de gérer facilement les routes, rendant le code plus lisible et facile à maintenir.