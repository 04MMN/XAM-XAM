# Guide PHP Complet — Tout ce qu'il faut savoir pour être autonome

---

## 1. C'est quoi PHP ?

PHP est un langage qui s'exécute **côté serveur**. Le navigateur envoie une requête, PHP tourne sur le serveur, et renvoie une réponse (HTML, JSON, etc.).

```
Navigateur → Requête HTTP → Serveur PHP → Base de données → Réponse
```

Un fichier PHP commence par `<?php`. Pas besoin de `?>` à la fin si le fichier est 100% PHP.

---

## 2. Variables et types de données

```php
// Déclaration — pas besoin de déclarer le type
$nom = "Alice";          // string (texte)
$age = 25;               // int (entier)
$prix = 9.99;            // float (décimal)
$actif = true;           // bool (true/false)
$rien = null;            // null (vide/rien)

// Afficher une variable
echo $nom;               // Alice
echo "Bonjour $nom";     // Bonjour Alice (interpolation)
echo "Bonjour " . $nom;  // Bonjour Alice (concaténation avec .)
var_dump($age);          // int(25) — utile pour déboguer, montre le type
print_r($tableau);       // Affiche un tableau lisiblement
```

### Conversions de type
```php
$x = "42";
$x = (int) $x;      // Convertit en entier → 42
$x = (float) "3.5"; // → 3.5
$x = (bool) 0;      // → false
$x = (string) 10;   // → "10"
```

---

## 3. Opérateurs

```php
// Arithmétique
$a + $b   // addition
$a - $b   // soustraction
$a * $b   // multiplication
$a / $b   // division
$a % $b   // modulo (reste de la division)
$a ** $b  // puissance

// Comparaison
$a == $b   // égal (valeur seulement) → "5" == 5 est TRUE
$a === $b  // identique (valeur ET type) → "5" === 5 est FALSE ← à préférer
$a != $b   // différent
$a !== $b  // strictement différent
$a > $b    // supérieur
$a < $b    // inférieur
$a >= $b   // supérieur ou égal
$a <= $b   // inférieur ou égal

// Logique
$a && $b   // ET
$a || $b   // OU
!$a        // NON

// Affectation rapide
$x += 5;   // $x = $x + 5
$x -= 5;
$x *= 2;
$x .= " monde"; // concatène et réassigne
$x++;      // incrémente de 1
$x--;      // décrémente de 1

// Null coalescing (très utile)
$val = $data ?? "valeur par défaut"; // si $data est null, prend "valeur par défaut"
```

---

## 4. Conditions

```php
// if / elseif / else
if ($age >= 18) {
    echo "Majeur";
} elseif ($age >= 13) {
    echo "Adolescent";
} else {
    echo "Enfant";
}

// Opérateur ternaire (raccourci if/else)
$msg = ($age >= 18) ? "Majeur" : "Mineur";

// Switch (quand on teste une seule variable contre plusieurs valeurs)
switch ($role) {
    case 'admin':
        echo "Accès total";
        break;
    case 'user':
        echo "Accès limité";
        break;
    default:
        echo "Inconnu";
        break;
}

// Match (version moderne du switch, plus strict)
$msg = match($role) {
    'admin' => "Accès total",
    'user'  => "Accès limité",
    default => "Inconnu",
};
```

---

## 5. Boucles

```php
// for — quand on connaît le nombre d'itérations
for ($i = 0; $i < 10; $i++) {
    echo $i;
}

// while — tant que la condition est vraie
$i = 0;
while ($i < 10) {
    echo $i;
    $i++;
}

// do...while — s'exécute AU MOINS une fois
do {
    echo $i;
    $i++;
} while ($i < 10);

// foreach — pour parcourir un tableau
$fruits = ["pomme", "banane", "cerise"];
foreach ($fruits as $fruit) {
    echo $fruit;
}

// foreach avec clé => valeur
$personne = ["nom" => "Alice", "age" => 25];
foreach ($personne as $cle => $valeur) {
    echo "$cle : $valeur";
}

// Contrôle de boucle
break;    // sortir de la boucle
continue; // passer à l'itération suivante
```

---

## 6. Fonctions

```php
// Déclaration simple
function direBonjour($nom) {
    return "Bonjour $nom !";
}
echo direBonjour("Alice"); // Bonjour Alice !

// Paramètre avec valeur par défaut
function saluer($nom, $titre = "M.") {
    return "Bonjour $titre $nom";
}
saluer("Dupont");         // Bonjour M. Dupont
saluer("Dupont", "Dr."); // Bonjour Dr. Dupont

// Typage (bonne pratique)
function additionner(int $a, int $b): int {
    return $a + $b;
}

// Fonction anonyme (stockée dans une variable)
$carre = function($x) {
    return $x * $x;
};
echo $carre(4); // 16

// Fonction fléchée (version courte, PHP 7.4+)
$double = fn($x) => $x * 2;
echo $double(5); // 10

// Fonction avec nombre variable d'arguments
function somme(...$nombres) {
    return array_sum($nombres);
}
somme(1, 2, 3, 4); // 10

// Passer par référence (modifie la variable originale)
function incrementer(&$valeur) {
    $valeur++;
}
$x = 5;
incrementer($x);
echo $x; // 6
```

---

## 7. Tableaux (Arrays)

Les tableaux sont l'une des structures les plus importantes en PHP.

```php
// Tableau indexé (liste)
$fruits = ["pomme", "banane", "cerise"];
echo $fruits[0]; // pomme

// Tableau associatif (clé => valeur)
$user = [
    "nom"   => "Alice",
    "email" => "alice@mail.com",
    "age"   => 25,
];
echo $user["nom"]; // Alice

// Tableau multidimensionnel
$users = [
    ["nom" => "Alice", "age" => 25],
    ["nom" => "Bob",   "age" => 30],
];
echo $users[0]["nom"]; // Alice

// Ajouter/modifier
$fruits[] = "mangue";          // ajoute à la fin
$fruits[0] = "fraise";         // modifie
$user["role"] = "admin";       // ajoute une clé

// Supprimer
unset($fruits[1]);       // supprime l'élément
unset($user["age"]);     // supprime la clé

// Vérifier si une clé existe
isset($user["email"]);        // true/false
array_key_exists("email", $user); // true/false

// Taille d'un tableau
count($fruits); // nombre d'éléments
```

### Fonctions essentielles sur les tableaux
```php
// Parcourir
array_map(fn($x) => $x * 2, [1,2,3]);    // [2,4,6] — applique une fonction à chaque élément
array_filter([1,2,3,4], fn($x) => $x > 2); // [3,4] — filtre les éléments
array_reduce([1,2,3], fn($carry, $x) => $carry + $x, 0); // 6 — réduit à une valeur

// Recherche
in_array("pomme", $fruits);              // true/false — est-ce que la valeur existe ?
array_search("pomme", $fruits);          // retourne l'index ou false

// Tri
sort($fruits);         // trie un tableau indexé (ordre croissant)
rsort($fruits);        // ordre décroissant
asort($user);          // trie associatif par valeur
ksort($user);          // trie associatif par clé
usort($users, fn($a, $b) => $a["age"] - $b["age"]); // tri personnalisé

// Manipulation
array_push($fruits, "kiwi");          // ajoute à la fin
array_pop($fruits);                   // retire le dernier
array_shift($fruits);                 // retire le premier
array_unshift($fruits, "fraise");     // ajoute au début
array_slice($fruits, 1, 2);           // extrait une portion (début, longueur)
array_splice($fruits, 1, 1, ["kiwi"]); // remplace une portion
array_merge($tableau1, $tableau2);    // fusionne deux tableaux
array_unique($fruits);                // supprime les doublons
array_reverse($fruits);               // inverse l'ordre
array_flip($tableau);                 // échange clés et valeurs
array_keys($user);                    // retourne toutes les clés
array_values($user);                  // retourne toutes les valeurs
array_combine($cles, $valeurs);       // crée un tableau à partir de deux tableaux
implode(", ", $fruits);               // tableau → string ("pomme, banane")
explode(", ", "pomme, banane");       // string → tableau
array_sum([1,2,3]);                   // somme = 6
array_count_values($fruits);          // compte les occurrences de chaque valeur
```

---

## 8. Strings (Chaînes de caractères)

```php
$texte = "Bonjour le monde";

// Longueur
strlen($texte);              // 17

// Recherche
strpos($texte, "monde");     // position de "monde" (11), ou false si absent
strrpos($texte, "o");        // dernière occurrence de "o"
str_contains($texte, "monde"); // true/false (PHP 8+)
str_starts_with($texte, "Bon"); // true/false (PHP 8+)
str_ends_with($texte, "onde");  // true/false (PHP 8+)

// Transformation
strtolower($texte);           // tout en minuscule
strtoupper($texte);           // tout en majuscule
ucfirst($texte);              // première lettre en majuscule
ucwords($texte);              // chaque premier mot en majuscule
trim($texte);                 // supprime espaces début/fin
ltrim($texte);                // supprime espaces à gauche
rtrim($texte);                // supprime espaces à droite
trim($texte, "/");            // supprime le caractère "/" en début/fin

// Remplacement
str_replace("monde", "PHP", $texte); // "Bonjour le PHP"
str_ireplace("MONDE", "PHP", $texte); // insensible à la casse

// Extraction
substr($texte, 8, 5);        // extrait 5 chars depuis position 8 → "le mo"
substr($texte, -5);          // 5 derniers caractères → "monde"

// Découpage / Assemblage
explode(" ", $texte);         // ["Bonjour", "le", "monde"]
implode("-", ["a","b","c"]);  // "a-b-c"

// Formatage
sprintf("Prix : %.2f €", 9.5);  // "Prix : 9.50 €"
number_format(1234567.891, 2, ',', ' '); // "1 234 567,89"

// Répétition
str_repeat("ha", 3);         // "hahaha"

// Padding
str_pad("5", 3, "0", STR_PAD_LEFT);  // "005"

// Retour à la ligne
nl2br("ligne1\nligne2");     // "ligne1<br>\nligne2" — utile pour HTML
```

---

## 9. Gestion des erreurs

```php
// try / catch / finally
try {
    // code risqué
    $pdo = new PDO("mysql:host=localhost", "root", "");
} catch (PDOException $e) {
    // si une exception PDO se lève
    echo "Erreur BDD : " . $e->getMessage();
} catch (Exception $e) {
    // toute autre exception
    echo "Erreur : " . $e->getMessage();
} finally {
    // s'exécute TOUJOURS, erreur ou pas
    echo "Fin du bloc";
}

// Lancer sa propre exception
function diviser($a, $b) {
    if ($b === 0) {
        throw new Exception("Division par zéro impossible");
    }
    return $a / $b;
}

try {
    echo diviser(10, 0);
} catch (Exception $e) {
    echo $e->getMessage(); // Division par zéro impossible
}

// Créer sa propre classe d'exception
class MonException extends Exception {
    public function messageFormate(): string {
        return "ERREUR [{$this->getCode()}] : {$this->getMessage()}";
    }
}

// Afficher les erreurs (développement uniquement, JAMAIS en production)
ini_set('display_errors', 1);
error_reporting(E_ALL);
```

---

## 10. Formulaires et requêtes HTTP

```php
// Récupérer les données d'un formulaire POST
$nom  = $_POST['nom']  ?? '';
$email = $_POST['email'] ?? '';

// Récupérer les paramètres d'une URL (GET)
// URL : page.php?id=5&type=drone
$id   = $_GET['id']   ?? null;
$type = $_GET['type'] ?? null;

// Récupérer les données JSON envoyées en body (API REST)
$raw  = file_get_contents('php://input');
$data = json_decode($raw, true); // true = tableau associatif
$nom  = $data['nom'] ?? '';

// Sécuriser les données avant affichage (protection XSS)
echo htmlspecialchars($nom, ENT_QUOTES, 'UTF-8');

// Valider les données
if (empty($nom)) {
    echo "Le nom est requis";
}
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    echo "Email invalide";
}
if (!filter_var($age, FILTER_VALIDATE_INT)) {
    echo "Age invalide";
}

// Nettoyer/Sanitiser (supprime les balises HTML dangereuses)
$nom = strip_tags($nom);              // supprime les balises HTML
$nom = htmlspecialchars_decode($nom); // décode les entités HTML

// Vérifier la méthode HTTP
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // traiter le formulaire
}
if ($_SERVER['REQUEST_METHOD'] === 'GET') {
    // afficher la page
}
```

---

## 11. Base de données avec PDO

PDO (PHP Data Objects) est la façon moderne et sécurisée de communiquer avec MySQL.

```php
// Connexion
try {
    $pdo = new PDO(
        'mysql:host=localhost;dbname=ma_base;charset=utf8mb4',
        'root',
        'mot_de_passe',
        [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,  // lance des exceptions sur erreur
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,        // retourne des tableaux associatifs
            PDO::ATTR_EMULATE_PREPARES   => false,                   // vraies requêtes préparées
        ]
    );
} catch (PDOException $e) {
    die("Connexion impossible : " . $e->getMessage());
}

// ── SELECT ────────────────────────────────────────────────────────

// Tous les résultats
$st = $pdo->query("SELECT * FROM users ORDER BY nom");
$users = $st->fetchAll(); // tableau de tous les résultats

// Un seul résultat
$st = $pdo->query("SELECT * FROM users WHERE id = 1");
$user = $st->fetch(); // un seul tableau associatif

// Avec paramètre (TOUJOURS utiliser les requêtes préparées → évite l'injection SQL)
$st = $pdo->prepare("SELECT * FROM users WHERE email = ?");
$st->execute([$email]);
$user = $st->fetch();

// Paramètres nommés (plus lisible)
$st = $pdo->prepare("SELECT * FROM users WHERE email = :email AND role = :role");
$st->execute([':email' => $email, ':role' => 'admin']);
$users = $st->fetchAll();

// Récupérer une seule valeur
$count = $pdo->query("SELECT COUNT(*) FROM users")->fetchColumn();

// ── INSERT ───────────────────────────────────────────────────────

$st = $pdo->prepare("INSERT INTO users (nom, email, password) VALUES (?, ?, ?)");
$st->execute([$nom, $email, $password]);
$newId = (int) $pdo->lastInsertId(); // ID de la ligne insérée

// ── UPDATE ───────────────────────────────────────────────────────

$st = $pdo->prepare("UPDATE users SET nom = ?, email = ? WHERE id = ?");
$st->execute([$nom, $email, $id]);
$nbLignesModifiees = $st->rowCount(); // nombre de lignes affectées

// ── DELETE ───────────────────────────────────────────────────────

$st = $pdo->prepare("DELETE FROM users WHERE id = ?");
$st->execute([$id]);

// ── Transactions (grouper des opérations liées) ──────────────────

try {
    $pdo->beginTransaction();
    $pdo->prepare("UPDATE comptes SET solde = solde - 100 WHERE id = 1")->execute();
    $pdo->prepare("UPDATE comptes SET solde = solde + 100 WHERE id = 2")->execute();
    $pdo->commit(); // valide si tout s'est bien passé
} catch (Exception $e) {
    $pdo->rollBack(); // annule tout si une erreur survient
    throw $e;
}

// ── Jointures SQL utiles ─────────────────────────────────────────

// Récupérer des données de plusieurs tables
$sql = "
    SELECT u.nom, u.email, r.nom_mission, r.status
    FROM reservations r
    LEFT JOIN users u ON u.id = r.user_id
    WHERE r.status = ?
    ORDER BY r.created_at DESC
";
$st = $pdo->prepare($sql);
$st->execute(['attente']);
$results = $st->fetchAll();
```

---

## 12. Sessions et Cookies

```php
// ── Sessions (données côté serveur, identifiées par un cookie de session) ──

session_start(); // TOUJOURS en premier, avant tout output HTML

// Stocker des données de session
$_SESSION['user_id'] = 5;
$_SESSION['role']    = 'admin';
$_SESSION['nom']     = 'Alice';

// Lire des données de session
$userId = $_SESSION['user_id'] ?? null;

// Vérifier si l'utilisateur est connecté
if (!isset($_SESSION['user_id'])) {
    header('Location: login.php');
    exit;
}

// Détruire la session (déconnexion)
session_destroy();
unset($_SESSION); // vide toutes les variables de session

// ── Cookies (données côté navigateur) ────────────────────────────

// Créer un cookie (expire dans 30 jours)
setcookie("theme", "dark", time() + (30 * 24 * 3600), "/");

// Lire un cookie
$theme = $_COOKIE['theme'] ?? 'light';

// Supprimer un cookie (mettre une date dans le passé)
setcookie("theme", "", time() - 3600, "/");
```

---

## 13. Fichiers et dossiers

```php
// ── Lire un fichier ──────────────────────────────────────────────

$contenu = file_get_contents("fichier.txt");           // tout le fichier en string
$lignes  = file("fichier.txt", FILE_IGNORE_NEW_LINES); // tableau de lignes

// ── Écrire dans un fichier ───────────────────────────────────────

file_put_contents("fichier.txt", "Bonjour");           // crée ou écrase
file_put_contents("fichier.txt", "Suite\n", FILE_APPEND); // ajoute à la fin

// ── Vérifications ───────────────────────────────────────────────

file_exists("fichier.txt"); // true/false
is_file("fichier.txt");     // true si c'est un fichier
is_dir("dossier/");         // true si c'est un dossier
is_readable("fichier.txt"); // true si lisible
is_writable("fichier.txt"); // true si modifiable

// ── Manipulation ────────────────────────────────────────────────

copy("source.txt", "destination.txt");
rename("ancien.txt", "nouveau.txt");  // renomme ou déplace
unlink("fichier.txt");                // supprime un fichier
mkdir("nouveau_dossier", 0755, true); // crée un dossier (true = récursif)
rmdir("dossier_vide");                // supprime un dossier vide

// ── Infos sur un fichier ────────────────────────────────────────

basename("/chemin/vers/fichier.php"); // "fichier.php"
dirname("/chemin/vers/fichier.php");  // "/chemin/vers"
pathinfo("fichier.php");              // ['extension' => 'php', 'filename' => 'fichier', ...]
filesize("fichier.txt");              // taille en octets

// ── Lister les fichiers d'un dossier ────────────────────────────

$fichiers = scandir("mon_dossier");
foreach ($fichiers as $f) {
    if ($f !== '.' && $f !== '..') {
        echo $f;
    }
}

// ── Upload de fichier ────────────────────────────────────────────

// HTML : <input type="file" name="photo">
if ($_FILES['photo']['error'] === UPLOAD_ERR_OK) {
    $tmp     = $_FILES['photo']['tmp_name'];
    $nom     = basename($_FILES['photo']['name']);
    $dest    = "uploads/" . $nom;

    // Vérifications de sécurité
    $extsAutorisees = ['jpg', 'jpeg', 'png', 'gif'];
    $ext = strtolower(pathinfo($nom, PATHINFO_EXTENSION));

    if (in_array($ext, $extsAutorisees) && $_FILES['photo']['size'] < 2_000_000) {
        move_uploaded_file($tmp, $dest);
        echo "Fichier uploadé : $dest";
    } else {
        echo "Fichier non autorisé";
    }
}
```

---

## 14. JSON

```php
// Tableau PHP → JSON (pour envoyer à un front-end ou API)
$data = ["nom" => "Alice", "age" => 25, "actif" => true];
$json = json_encode($data);
// → '{"nom":"Alice","age":25,"actif":true}'

// Options utiles
json_encode($data, JSON_UNESCAPED_UNICODE);   // pas d'échappement des accents
json_encode($data, JSON_PRETTY_PRINT);         // formaté lisiblement
json_encode($data, JSON_UNESCAPED_SLASHES);    // pas d'échappement des /

// JSON → Tableau PHP (quand on reçoit des données d'une API)
$json = '{"nom":"Alice","age":25}';
$data = json_decode($json, true);  // true = tableau associatif
echo $data['nom']; // Alice

// Sans true = objet stdClass
$obj = json_decode($json);
echo $obj->nom; // Alice

// Vérifier si le JSON est valide
json_decode($json);
if (json_last_error() !== JSON_ERROR_NONE) {
    echo "JSON invalide : " . json_last_error_msg();
}

// Lire un fichier JSON
$config = json_decode(file_get_contents("config.json"), true);
```

---

## 15. Programmation Orientée Objet (POO)

```php
// ── Classe de base ───────────────────────────────────────────────

class Voiture {
    // Propriétés
    public string $marque;
    protected int $vitesse = 0;   // accessible dans la classe et ses enfants
    private string $cle = "abc";  // accessible uniquement dans cette classe

    // Constructeur
    public function __construct(string $marque) {
        $this->marque = $marque;
    }

    // Méthodes
    public function accelerer(int $vitesse): void {
        $this->vitesse += $vitesse;
    }

    public function getVitesse(): int {
        return $this->vitesse;
    }

    // Méthode statique (appelée sans instancier)
    public static function creer(string $marque): self {
        return new self($marque);
    }
}

// Utilisation
$voiture = new Voiture("Toyota");
$voiture->accelerer(60);
echo $voiture->getVitesse(); // 60
echo $voiture->marque;       // Toyota

$v2 = Voiture::creer("BMW"); // méthode statique

// ── Héritage ─────────────────────────────────────────────────────

class VoitureElectrique extends Voiture {
    public int $batterie;

    public function __construct(string $marque, int $batterie) {
        parent::__construct($marque); // appelle le constructeur parent
        $this->batterie = $batterie;
    }

    public function accelerer(int $vitesse): void {
        $this->batterie -= 5; // consomme la batterie
        parent::accelerer($vitesse); // appelle la méthode du parent
    }
}

// ── Interface ────────────────────────────────────────────────────

interface Payable {
    public function payer(float $montant): bool;
}

class CarteBancaire implements Payable {
    public function payer(float $montant): bool {
        echo "Paiement de $montant € par carte";
        return true;
    }
}

// ── Classe abstraite ─────────────────────────────────────────────

abstract class Animal {
    abstract public function crier(): string; // doit être implémentée par les enfants

    public function dormir(): string {
        return "Zzz...";
    }
}

class Chien extends Animal {
    public function crier(): string {
        return "Woof!";
    }
}

// ── Traits (réutiliser du code dans plusieurs classes) ────────────

trait Horodatable {
    private DateTime $createdAt;

    public function setCreatedAt(): void {
        $this->createdAt = new DateTime();
    }

    public function getCreatedAt(): string {
        return $this->createdAt->format('Y-m-d H:i:s');
    }
}

class Article {
    use Horodatable;
    public string $titre;
}

// ── Méthodes magiques ────────────────────────────────────────────

class MaClasse {
    private array $data = [];

    public function __get($nom) { return $this->data[$nom] ?? null; }
    public function __set($nom, $val) { $this->data[$nom] = $val; }
    public function __isset($nom) { return isset($this->data[$nom]); }
    public function __toString() { return json_encode($this->data); }
    public function __destruct() { /* appelé quand l'objet est détruit */ }
}
```

---

## 16. Dates et heures

```php
// Date actuelle
date('Y-m-d');           // "2025-04-11"
date('d/m/Y');           // "11/04/2025"
date('H:i:s');           // "14:30:45"
date('Y-m-d H:i:s');     // "2025-04-11 14:30:45"
time();                  // timestamp Unix (secondes depuis 1970)

// Classe DateTime (recommandée)
$now  = new DateTime();
$date = new DateTime('2025-12-25');
$date = new DateTime('now', new DateTimeZone('Africa/Dakar'));

echo $date->format('d/m/Y'); // 25/12/2025

// Modifier une date
$date->modify('+7 days');
$date->modify('+1 month');
$date->modify('-2 hours');

// Créer depuis un timestamp
$date = new DateTime();
$date->setTimestamp(1700000000);

// Calculer la différence entre deux dates
$debut = new DateTime('2025-01-01');
$fin   = new DateTime('2025-12-31');
$diff  = $debut->diff($fin);
echo $diff->days;   // nombre de jours
echo $diff->months; // nombre de mois

// Comparer des dates
if ($date1 > $date2) { echo "date1 est après date2"; }

// DateInterval
$intervalle = new DateInterval('P1Y2M3D'); // 1 an, 2 mois, 3 jours
$date->add($intervalle);
$date->sub($intervalle);

// Formater timestamp
date('d/m/Y', 1700000000); // "14/11/2023"
```

---

## 17. Sécurité — Les fondamentaux

### Injection SQL — La plus grave des failles
```php
// ❌ JAMAIS faire ça — vulnérable à l'injection SQL
$sql = "SELECT * FROM users WHERE email = '$email'"; 
// Un hacker peut entrer : ' OR '1'='1 et accéder à toute la base

// ✅ TOUJOURS utiliser les requêtes préparées
$st = $pdo->prepare("SELECT * FROM users WHERE email = ?");
$st->execute([$email]);
```

### XSS (Cross-Site Scripting)
```php
// ❌ Dangereux — affiche du code HTML brut
echo $commentaire;

// ✅ Toujours échapper avant d'afficher
echo htmlspecialchars($commentaire, ENT_QUOTES, 'UTF-8');
```

### Mots de passe — Hachage
```php
// ❌ JAMAIS stocker en clair ou avec MD5/SHA1
$pass = "monmotdepasse";
$hash = md5($pass);    // DANGEREUX, ne jamais faire ça

// ✅ Toujours hacher avec password_hash
$hash = password_hash("monmotdepasse", PASSWORD_BCRYPT);
// Le hash change à chaque appel, c'est normal

// ✅ Vérifier
if (password_verify("monmotdepasse", $hash)) {
    echo "Mot de passe correct";
}
```

### CSRF (Cross-Site Request Forgery)
```php
// Générer un token CSRF pour chaque formulaire
session_start();
if (empty($_SESSION['csrf_token'])) {
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
}

// Dans le formulaire HTML
echo '<input type="hidden" name="csrf_token" value="' . $_SESSION['csrf_token'] . '">';

// Vérifier à la soumission
if (!hash_equals($_SESSION['csrf_token'], $_POST['csrf_token'] ?? '')) {
    die("Requête invalide.");
}
```

### En-têtes de sécurité
```php
header('X-Content-Type-Options: nosniff');
header('X-Frame-Options: DENY');
header('X-XSS-Protection: 1; mode=block');

// Ne jamais afficher les erreurs en production
ini_set('display_errors', 0);
error_reporting(0);
```

---

## 18. En-têtes HTTP et redirections

```php
// Redirection
header('Location: /login.php');
exit; // TOUJOURS mettre exit après une redirection

// Redirection avec code HTTP
header('Location: /accueil.php', true, 302); // temporaire
header('Location: /nouvelle-page.php', true, 301); // permanente

// Codes HTTP courants
http_response_code(200); // OK
http_response_code(201); // Created
http_response_code(400); // Bad Request
http_response_code(401); // Unauthorized
http_response_code(403); // Forbidden
http_response_code(404); // Not Found
http_response_code(500); // Internal Server Error

// Retourner du JSON (API)
header('Content-Type: application/json; charset=utf-8');
echo json_encode(['success' => true, 'data' => $result]);
exit;

// Forcer le téléchargement d'un fichier
header('Content-Type: application/octet-stream');
header('Content-Disposition: attachment; filename="rapport.pdf"');
readfile('/path/to/rapport.pdf');
exit;
```

---

## 19. Variables superglobales — Résumé

```php
$_GET       // Paramètres de l'URL (?id=5)
$_POST      // Données d'un formulaire POST
$_REQUEST   // Fusion de $_GET + $_POST
$_SERVER    // Infos sur le serveur et la requête
$_SESSION   // Données de session
$_COOKIE    // Cookies du navigateur
$_FILES     // Fichiers uploadés
$_ENV       // Variables d'environnement
$GLOBALS    // Toutes les variables globales du script

// $_SERVER — les plus utiles
$_SERVER['REQUEST_METHOD']  // GET, POST, PUT, DELETE...
$_SERVER['REQUEST_URI']     // /page.php?id=5
$_SERVER['HTTP_HOST']       // mon-site.com
$_SERVER['REMOTE_ADDR']     // IP du visiteur
$_SERVER['SCRIPT_FILENAME'] // chemin du fichier PHP actuel
$_SERVER['DOCUMENT_ROOT']   // racine du serveur web
```

---

## 20. Fonctions mathématiques

```php
abs(-5);          // 5 — valeur absolue
ceil(4.3);        // 5 — arrondi supérieur
floor(4.9);       // 4 — arrondi inférieur
round(4.5);       // 5 — arrondi normal
round(4.567, 2);  // 4.57 — arrondi à 2 décimales
max(1, 5, 3);     // 5
min(1, 5, 3);     // 1
pow(2, 8);        // 256 — puissance
sqrt(16);         // 4 — racine carrée
rand(1, 100);     // nombre aléatoire entre 1 et 100
mt_rand(1, 100);  // plus rapide et plus aléatoire
pi();             // 3.14159...
intdiv(7, 2);     // 3 — division entière
fmod(7.5, 2.5);   // 2.5 — modulo flottant
```

---

## 21. Inclure des fichiers

```php
// Inclure un fichier (continue si non trouvé)
include 'config.php';
include_once 'config.php';  // évite les doublons

// Inclure un fichier (erreur fatale si non trouvé)
require 'config.php';
require_once 'config.php';  // ← à préférer pour les fichiers critiques

// Bonne pratique — structure de projet
require_once __DIR__ . '/config/database.php';
require_once __DIR__ . '/includes/functions.php';
```

---

## 22. Structure d'un projet PHP typique

```
mon-projet/
├── index.php              ← Point d'entrée
├── api.php                ← API REST
├── config/
│   └── database.php       ← Connexion PDO
├── includes/
│   ├── functions.php      ← Fonctions réutilisables
│   └── auth.php           ← Gestion connexion/session
├── pages/
│   ├── login.php
│   ├── dashboard.php
│   └── profil.php
├── uploads/               ← Fichiers uploadés
└── .htaccess              ← Config Apache (réécriture d'URL, etc.)
```

**Exemple de config/database.php :**
```php
<?php
function getDB(): PDO {
    static $pdo = null;
    if ($pdo === null) {
        $pdo = new PDO(
            'mysql:host=localhost;dbname=ma_base;charset=utf8mb4',
            'root', '',
            [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
             PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC]
        );
    }
    return $pdo;
}
```

---

## 23. Cas concrets — Patterns qu'on utilise tout le temps

### Authentification complète
```php
// login.php
session_start();
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = trim($_POST['email'] ?? '');
    $pwd   = $_POST['password'] ?? '';

    $st = getDB()->prepare("SELECT * FROM users WHERE email = ? LIMIT 1");
    $st->execute([$email]);
    $user = $st->fetch();

    if ($user && password_verify($pwd, $user['password'])) {
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['role']    = $user['role'];
        header('Location: dashboard.php');
        exit;
    } else {
        $erreur = "Email ou mot de passe incorrect";
    }
}
```

### Protéger une page (middleware manuel)
```php
// auth.php — à inclure en haut de chaque page protégée
<?php
session_start();
if (!isset($_SESSION['user_id'])) {
    header('Location: /login.php');
    exit;
}
// Vérifier le rôle
function requireRole(string $role): void {
    if (($_SESSION['role'] ?? '') !== $role) {
        http_response_code(403);
        die("Accès refusé.");
    }
}
```

### API REST simple et robuste
```php
header('Content-Type: application/json');

function respond(bool $ok, string $msg = '', array $data = [], int $code = 200): void {
    http_response_code($code);
    echo json_encode(array_merge(['success' => $ok, 'message' => $msg], $data));
    exit;
}

$action = $_GET['action'] ?? '';
$body   = json_decode(file_get_contents('php://input'), true) ?? [];

switch ($action) {
    case 'get_users':
        $users = getDB()->query("SELECT id, nom, email FROM users")->fetchAll();
        respond(true, '', ['users' => $users]);
        break;
    default:
        respond(false, 'Action inconnue', [], 404);
}
```

### Pagination
```php
$page     = max(1, (int) ($_GET['page'] ?? 1));
$perPage  = 10;
$offset   = ($page - 1) * $perPage;

$total = (int) getDB()->query("SELECT COUNT(*) FROM articles")->fetchColumn();
$pages = ceil($total / $perPage);

$st = getDB()->prepare("SELECT * FROM articles ORDER BY created_at DESC LIMIT ? OFFSET ?");
$st->execute([$perPage, $offset]);
$articles = $st->fetchAll();

// Réponse
respond(true, '', [
    'articles'  => $articles,
    'page'      => $page,
    'pages'     => $pages,
    'total'     => $total,
]);
```

### Recherche dans la base
```php
$search = '%' . trim($_GET['q'] ?? '') . '%';
$st = getDB()->prepare("SELECT * FROM produits WHERE nom LIKE ? OR description LIKE ?");
$st->execute([$search, $search]);
$resultats = $st->fetchAll();
```

---

## 24. Expressions régulières (Regex)

```php
// Vérifier si un pattern est trouvé
preg_match('/^\d{4}-\d{2}-\d{2}$/', '2025-04-11'); // true = format date valide

// Extraire des données
preg_match('/(\d+)/', 'Prix : 150 euros', $matches);
echo $matches[1]; // 150

// Extraire toutes les occurrences
preg_match_all('/\d+/', 'Il y a 3 chats et 5 chiens', $matches);
print_r($matches[0]); // [3, 5]

// Remplacer
$resultat = preg_replace('/\d+/', 'X', 'J\'ai 25 ans et 3 chats');
// "J'ai X ans et X chats"

// Patterns utiles
'/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/' // email
'/^\+?[0-9\s\-]{7,15}$/'                               // téléphone
'/^(?=.*[A-Z])(?=.*[0-9]).{8,}$/'                      // mot de passe fort
'/^https?:\/\/[^\s]+$/'                                 // URL
'/^\d{4}-\d{2}-\d{2}$/'                                // date YYYY-MM-DD
```

---

## 25. Variables d'environnement et configuration

```php
// .env (ne jamais commiter dans git)
// DB_HOST=localhost
// DB_PASS=secret123

// Charger les variables d'environnement
$dbHost = getenv('DB_HOST') ?: 'localhost';
$dbPass = getenv('DB_PASS') ?: '';

// Avec une librairie (vlucas/phpdotenv — Composer)
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();
$dbPass = $_ENV['DB_PASS'];
```

---

## 26. Composer — Gestionnaire de paquets PHP

```bash
# Installer composer
curl -sS https://getcomposer.org/installer | php

# Créer un projet
composer init

# Installer un paquet
composer require vlucas/phpdotenv
composer require phpmailer/phpmailer

# Autoloader — charger automatiquement les classes
composer dump-autoload
```

```php
// En haut de index.php
require_once __DIR__ . '/vendor/autoload.php';
```

---

## 27. Envoyer des emails

```php
// Avec PHPMailer (recommandé)
use PHPMailer\PHPMailer\PHPMailer;

$mail = new PHPMailer(true);
try {
    $mail->isSMTP();
    $mail->Host       = 'smtp.gmail.com';
    $mail->SMTPAuth   = true;
    $mail->Username   = 'toi@gmail.com';
    $mail->Password   = 'ton_mot_de_passe_app';
    $mail->SMTPSecure = 'tls';
    $mail->Port       = 587;

    $mail->setFrom('toi@gmail.com', 'Mon Site');
    $mail->addAddress('destinataire@mail.com', 'Destinataire');
    $mail->Subject = 'Sujet du mail';
    $mail->Body    = '<h1>Bonjour</h1><p>Contenu HTML</p>';
    $mail->isHTML(true);

    $mail->send();
    echo 'Email envoyé';
} catch (Exception $e) {
    echo "Erreur : {$mail->ErrorInfo}";
}
```

---

## 28. Débogage

```php
// Afficher une variable lisiblement
var_dump($variable);  // type + valeur
print_r($tableau);    // tableau lisible
var_export($data);    // format réutilisable comme code PHP

// Logger dans un fichier
error_log("Message d'erreur", 3, '/var/log/mon_app.log');
error_log(print_r($data, true), 3, '/var/log/debug.log');

// Afficher toutes les erreurs (DÉVELOPPEMENT SEULEMENT)
ini_set('display_errors', 1);
error_reporting(E_ALL);

// Arrêter le script à un endroit précis
die("Arrêt ici"); // ou die(var_dump($data));

// Mesurer le temps d'exécution
$start = microtime(true);
// ... code à mesurer
$duree = microtime(true) - $start;
echo "Durée : " . round($duree * 1000, 2) . " ms";
```

---

## 29. Ce qu'il ne faut JAMAIS faire

| ❌ À éviter | ✅ À faire |
|---|---|
| `"SELECT * WHERE id = $id"` | Requêtes préparées avec `?` |
| `md5($password)` | `password_hash()` + `password_verify()` |
| `echo $_POST['nom']` | `echo htmlspecialchars($_POST['nom'])` |
| Stocker les mots de passe en clair | Hacher avec bcrypt |
| `display_errors = On` en production | Logs serveur uniquement |
| `eval($input)` | Ne jamais utiliser eval avec des données utilisateur |
| `mysql_*` (ancien) | PDO ou MySQLi |

---

## 30. Résumé ultra-rapide — La feuille de triche

```php
<?php
// Variables
$x = 5; $s = "texte"; $t = [1,2,3]; $o = null;

// Condition
if ($x > 3) { ... } else { ... }
$val = $x > 3 ? "oui" : "non";
$val = $data ?? "défaut";

// Boucles
for ($i=0; $i<10; $i++) { }
foreach ($tableau as $k => $v) { }
while ($condition) { }

// Fonctions
function nom($param = "défaut"): string { return "valeur"; }

// Tableau
$t[] = "ajout";
count($t); in_array($v, $t); array_push/pop/shift/unshift
implode(",", $t); explode(",", $s);
array_map/filter/reduce

// String
strlen trim strtolower strtoupper substr str_replace str_contains

// BDD
$st = $pdo->prepare("SELECT * FROM t WHERE id = ?");
$st->execute([$id]);
$row = $st->fetch();
$rows = $st->fetchAll();
$pdo->lastInsertId();
$st->rowCount();

// JSON
json_encode($data); json_decode($json, true);

// Sécurité
password_hash($pwd, PASSWORD_BCRYPT);
password_verify($pwd, $hash);
htmlspecialchars($input, ENT_QUOTES, 'UTF-8');

// Session
session_start(); $_SESSION['key'] = $val; session_destroy();

// Réponse HTTP
header('Content-Type: application/json');
http_response_code(200);
header('Location: /page.php'); exit;
```

---

*Guide généré pour être autonome en PHP — du basique au professionnel.*
