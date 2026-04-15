# Guide Python Complet — Tout ce qu'il faut savoir pour être autonome

---

## 1. C'est quoi Python ?

Python est un langage polyvalent, lisible, et l'un des plus utilisés au monde. Il sert à tout :
- **Scripts et automatisation** — tâches répétitives, manipulation de fichiers
- **Web** — APIs, backends (Flask, Django, FastAPI)
- **Data Science** — analyse de données (Pandas, NumPy)
- **Machine Learning / IA** — (TensorFlow, PyTorch, scikit-learn)
- **Scripting système** — Linux, DevOps, CI/CD

```python
# Un fichier Python s'exécute directement
# Pas de ; obligatoire, pas d'accolades — l'indentation structure le code
print("Bonjour le monde")
```

```bash
# Exécuter un fichier
python fichier.py
python3 fichier.py
```

---

## 2. Variables et types de données

```python
# Pas besoin de déclarer le type — Python le devine
nom    = "Alice"        # str (texte)
age    = 25             # int (entier)
prix   = 9.99           # float (décimal)
actif  = True           # bool (True/False — majuscule obligatoire)
rien   = None           # NoneType (équivalent du null)

# Vérifier le type
type(age)           # <class 'int'>
isinstance(age, int) # True

# Afficher
print(nom)                  # Alice
print(f"Bonjour {nom}")     # f-string (recommandé) → Bonjour Alice
print("Bonjour " + nom)     # concaténation → Bonjour Alice
print(f"Age : {age + 1}")   # expression dans f-string → Age : 26

# Conversion de type
int("42")        # → 42
float("3.14")    # → 3.14
str(42)          # → "42"
bool(0)          # → False
bool(1)          # → True
list("abc")      # → ['a', 'b', 'c']

# Assignation multiple
x, y, z = 1, 2, 3
a = b = c = 0

# Déballage (unpacking)
premier, *reste = [1, 2, 3, 4, 5]
# premier = 1, reste = [2, 3, 4, 5]
```

---

## 3. Opérateurs

```python
# Arithmétique
5 + 3    # 8
5 - 3    # 2
5 * 3    # 15
5 / 3    # 1.666... (toujours float)
5 // 3   # 1 (division entière)
5 % 3    # 2 (modulo)
5 ** 3   # 125 (puissance)

# Comparaison
x == y   # égal
x != y   # différent
x > y    # supérieur
x < y    # inférieur
x >= y   # supérieur ou égal
x <= y   # inférieur ou égal

# Logique
x > 0 and x < 10   # ET
x < 0 or x > 10    # OU
not (x > 0)        # NON

# Identité et appartenance
x is None          # vérifie l'identité (pas juste la valeur)
x is not None
"chat" in ["chien", "chat"]   # True — appartenance
"z" not in "bonjour"          # True

# Affectation rapide
x += 5
x -= 5
x *= 2
x //= 2
x **= 2
x %= 3
```

---

## 4. Conditions

```python
# if / elif / else
if age >= 18:
    print("Majeur")
elif age >= 13:
    print("Adolescent")
else:
    print("Enfant")

# Ternaire (une ligne)
statut = "Majeur" if age >= 18 else "Mineur"

# match (Python 3.10+ — équivalent du switch)
match role:
    case "admin":
        print("Accès total")
    case "user":
        print("Accès limité")
    case _:              # default
        print("Inconnu")

# Vérifications utiles
if variable:             # True si non vide, non nul, non None
if not variable:         # False si vide, nul, None
if variable is None:     # vérification explicite de None
if variable is not None:
```

---

## 5. Boucles

```python
# for — parcourir une séquence
for i in range(10):        # 0 à 9
    print(i)

for i in range(2, 10, 2):  # 2, 4, 6, 8 (début, fin, pas)
    print(i)

# Parcourir une liste
fruits = ["pomme", "banane", "cerise"]
for fruit in fruits:
    print(fruit)

# Avec index
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

# Parcourir un dictionnaire
personne = {"nom": "Alice", "age": 25}
for cle, valeur in personne.items():
    print(f"{cle}: {valeur}")

for cle in personne.keys():    # clés seulement
    print(cle)
for val in personne.values():  # valeurs seulement
    print(val)

# while
i = 0
while i < 10:
    print(i)
    i += 1

# Contrôle
break      # sortir de la boucle
continue   # passer à l'itération suivante
pass       # ne rien faire (placeholder)

# for...else (s'exécute si la boucle n'a pas été interrompue par break)
for i in range(5):
    if i == 10:
        break
else:
    print("Aucun break déclenché")

# List comprehension (boucle en une ligne)
carres = [x**2 for x in range(10)]              # [0,1,4,9,16,25,36,49,64,81]
pairs  = [x for x in range(20) if x % 2 == 0]  # [0,2,4,...,18]
mots   = [m.upper() for m in ["a","b","c"]]     # ["A","B","C"]

# Dict comprehension
carre_dict = {x: x**2 for x in range(5)}  # {0:0, 1:1, 2:4, 3:9, 4:16}

# Set comprehension
uniques = {x % 3 for x in range(10)}  # {0, 1, 2}
```

---

## 6. Fonctions

```python
# Déclaration simple
def dire_bonjour(nom):
    return f"Bonjour {nom} !"

print(dire_bonjour("Alice"))  # Bonjour Alice !

# Paramètres par défaut
def saluer(nom, titre="M."):
    return f"Bonjour {titre} {nom}"

saluer("Dupont")         # Bonjour M. Dupont
saluer("Dupont", "Dr.") # Bonjour Dr. Dupont

# Arguments nommés (kwargs)
saluer(titre="Dr.", nom="Dupont")

# Typage (annotations — bonne pratique)
def additionner(a: int, b: int) -> int:
    return a + b

# *args — nombre variable d'arguments
def somme(*nombres):
    return sum(nombres)
somme(1, 2, 3, 4)  # 10

# **kwargs — arguments nommés variables
def afficher_infos(**infos):
    for cle, val in infos.items():
        print(f"{cle}: {val}")
afficher_infos(nom="Alice", age=25)

# Lambda (fonction anonyme courte)
carre  = lambda x: x * x
double = lambda x: x * 2
print(carre(4))   # 16

# Fonction imbriquée
def parent():
    def enfant():
        return "je suis l'enfant"
    return enfant()

# Décorateur (modifie une fonction)
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Appel de {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logger
def ma_fonction():
    return "résultat"

# Générateur (yield — économise la mémoire)
def compter(n):
    for i in range(n):
        yield i

for val in compter(5):
    print(val)  # 0, 1, 2, 3, 4
```

---

## 7. Structures de données

### Listes (list) — ordonnées, modifiables
```python
fruits = ["pomme", "banane", "cerise"]

# Accès
fruits[0]    # pomme (premier)
fruits[-1]   # cerise (dernier)
fruits[1:3]  # ["banane", "cerise"] (slicing)
fruits[:2]   # ["pomme", "banane"]
fruits[::2]  # un sur deux

# Modification
fruits.append("mangue")       # ajoute à la fin
fruits.insert(1, "fraise")    # insère à la position 1
fruits.extend(["kiwi", "ananas"])  # ajoute plusieurs éléments
fruits[0] = "abricot"         # modifie
del fruits[0]                 # supprime par index
fruits.remove("banane")       # supprime par valeur (première occurrence)
fruits.pop()                  # retire et retourne le dernier
fruits.pop(1)                 # retire et retourne l'index 1

# Infos
len(fruits)                   # nombre d'éléments
fruits.count("pomme")         # nombre d'occurrences
fruits.index("banane")        # index de la valeur
"pomme" in fruits             # True/False

# Tri
fruits.sort()                         # tri en place (modifie la liste)
fruits.sort(reverse=True)             # ordre décroissant
sorted(fruits)                        # retourne une nouvelle liste triée
sorted(fruits, key=lambda x: len(x))  # tri par longueur

# Autres
fruits.reverse()   # inverse en place
fruits.copy()      # copie superficielle
fruits.clear()     # vide la liste

# Fonctions utiles
list(range(5))                          # [0,1,2,3,4]
list(map(lambda x: x*2, [1,2,3]))       # [2,4,6]
list(filter(lambda x: x>2, [1,2,3,4])) # [3,4]
from functools import reduce
reduce(lambda a,b: a+b, [1,2,3,4])     # 10
zip([1,2,3], ["a","b","c"])             # [(1,"a"), (2,"b"), (3,"c")]
```

### Dictionnaires (dict) — clé/valeur
```python
user = {"nom": "Alice", "email": "alice@mail.com", "age": 25}

# Accès
user["nom"]                  # Alice (KeyError si absent)
user.get("nom")              # Alice (None si absent, pas d'erreur)
user.get("role", "user")     # valeur par défaut si absent

# Modification
user["role"] = "admin"       # ajoute ou modifie
user.update({"age": 26, "ville": "Paris"})  # met à jour plusieurs clés

# Suppression
del user["age"]
user.pop("age", None)        # supprime et retourne, None si absent

# Infos
len(user)
"nom" in user               # True/False (vérifie les clés)
user.keys()                 # dict_keys([...])
user.values()               # dict_values([...])
user.items()                # dict_items([...])

# Fusion (Python 3.9+)
merged = dict1 | dict2
dict1 |= dict2

# defaultdict — valeur par défaut automatique
from collections import defaultdict
compteur = defaultdict(int)
compteur["pomme"] += 1      # pas d'erreur si clé absente

# OrderedDict — conserve l'ordre d'insertion (utile avant Python 3.7)
from collections import OrderedDict

# Counter — compter des occurrences
from collections import Counter
c = Counter(["pomme","banane","pomme","cerise","pomme"])
c.most_common(2)  # [("pomme",3), ("banane",1)]
```

### Tuples (tuple) — ordonnés, IMMUABLES
```python
coords = (10, 20)
point  = (1, 2, 3)

x, y = coords           # déballage
coords[0]               # 10
len(coords)             # 2

# Utilisé pour retourner plusieurs valeurs
def min_max(lst):
    return min(lst), max(lst)

mini, maxi = min_max([3, 1, 7, 2])
```

### Ensembles (set) — non ordonnés, sans doublons
```python
couleurs = {"rouge", "vert", "bleu"}
nombres  = {1, 2, 3, 3, 2}  # → {1, 2, 3}

couleurs.add("jaune")
couleurs.remove("rouge")     # KeyError si absent
couleurs.discard("rouge")    # pas d'erreur si absent

# Opérations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
a | b    # union → {1,2,3,4,5,6}
a & b    # intersection → {3,4}
a - b    # différence → {1,2}
a ^ b    # différence symétrique → {1,2,5,6}

# Supprimer les doublons d'une liste
sans_doublons = list(set([1,2,2,3,3,4]))
```

---

## 8. Strings (Chaînes de caractères)

```python
texte = "Bonjour le monde"

# Longueur et accès
len(texte)            # 17
texte[0]              # "B"
texte[-1]             # "e"
texte[0:7]            # "Bonjour"

# Recherche
texte.find("monde")        # 11 (index) ou -1 si absent
texte.index("monde")       # 11 (KeyError si absent)
"monde" in texte           # True
texte.startswith("Bon")    # True
texte.endswith("onde")     # True
texte.count("o")           # nombre d'occurrences

# Transformation
texte.lower()              # "bonjour le monde"
texte.upper()              # "BONJOUR LE MONDE"
texte.capitalize()         # "Bonjour le monde"
texte.title()              # "Bonjour Le Monde"
texte.strip()              # supprime espaces début/fin
texte.lstrip()             # supprime à gauche
texte.rstrip()             # supprime à droite
texte.strip("/")           # supprime "/" en début/fin
texte.replace("monde","Python")  # "Bonjour le Python"

# Découpage / Assemblage
texte.split(" ")           # ["Bonjour", "le", "monde"]
texte.split(",", 2)        # split max 2 fois
", ".join(["a","b","c"])   # "a, b, c"

# Vérifications
"123".isdigit()    # True — que des chiffres
"abc".isalpha()    # True — que des lettres
"abc123".isalnum() # True — lettres et chiffres
"  ".isspace()     # True — que des espaces

# Formatage
f"Prix : {9.5:.2f} €"       # "Prix : 9.50 €"
f"{'Alice':>10}"             # "     Alice" (aligné à droite)
f"{'Alice':<10}"             # "Alice     " (aligné à gauche)
f"{'Alice':^10}"             # "  Alice   " (centré)
f"{42:05d}"                  # "00042" (zéro-padding)

# Multilignes
texte = """
Ligne 1
Ligne 2
Ligne 3
"""

# Répétition
"ha" * 3         # "hahaha"
"-" * 30         # "------------------------------"

# Encodage
"Bonjour".encode("utf-8")         # bytes
b"Bonjour".decode("utf-8")        # str
```

---

## 9. Gestion des erreurs

```python
# try / except / else / finally
try:
    resultat = 10 / 0
except ZeroDivisionError:
    print("Division par zéro !")
except (ValueError, TypeError) as e:
    print(f"Erreur de valeur ou de type : {e}")
except Exception as e:
    print(f"Erreur inattendue : {e}")
else:
    print("Pas d'erreur !")    # s'exécute si pas d'exception
finally:
    print("Toujours exécuté")  # nettoyage, fermeture de fichier, etc.

# Lancer une exception
def diviser(a, b):
    if b == 0:
        raise ValueError("Division par zéro impossible")
    return a / b

# Exception personnalisée
class MonErreur(Exception):
    def __init__(self, message, code=None):
        super().__init__(message)
        self.code = code

raise MonErreur("Quelque chose s'est mal passé", code=404)

# Exceptions courantes à connaître
# ValueError         — mauvaise valeur ("abc" en int)
# TypeError          — mauvais type
# KeyError           — clé absente dans un dict
# IndexError         — index hors limite dans une liste
# FileNotFoundError  — fichier introuvable
# ZeroDivisionError  — division par zéro
# AttributeError     — attribut inexistant sur un objet
# ImportError        — module introuvable
# PermissionError    — permissions insuffisantes
# TimeoutError       — délai dépassé
# ConnectionError    — erreur réseau
```

---

## 10. Fichiers et dossiers

```python
import os
import shutil
from pathlib import Path

# ── Lire un fichier ──────────────────────────────────────────────

# Méthode recommandée — with ferme automatiquement le fichier
with open("fichier.txt", "r", encoding="utf-8") as f:
    contenu = f.read()       # tout le fichier en string

with open("fichier.txt", "r", encoding="utf-8") as f:
    lignes = f.readlines()   # liste de lignes

with open("fichier.txt", "r", encoding="utf-8") as f:
    for ligne in f:          # ligne par ligne (économise la mémoire)
        print(ligne.strip())

# ── Écrire dans un fichier ───────────────────────────────────────

with open("fichier.txt", "w", encoding="utf-8") as f:  # "w" crée ou écrase
    f.write("Bonjour\n")

with open("fichier.txt", "a", encoding="utf-8") as f:  # "a" ajoute à la fin
    f.write("Suite\n")

# Écrire plusieurs lignes
lignes = ["ligne 1\n", "ligne 2\n", "ligne 3\n"]
with open("fichier.txt", "w") as f:
    f.writelines(lignes)

# ── Modes d'ouverture ────────────────────────────────────────────
# "r"  — lecture (défaut)
# "w"  — écriture (écrase)
# "a"  — ajout à la fin
# "x"  — création (erreur si existe déjà)
# "rb" — lecture binaire (images, PDFs...)
# "wb" — écriture binaire

# ── Pathlib (recommandé pour les chemins) ────────────────────────

p = Path("mon_dossier/fichier.txt")
p.exists()          # True/False
p.is_file()         # True/False
p.is_dir()          # True/False
p.stem              # "fichier" (sans extension)
p.suffix            # ".txt"
p.name              # "fichier.txt"
p.parent            # Path("mon_dossier")
p.read_text(encoding="utf-8")          # lire directement
p.write_text("contenu", encoding="utf-8")  # écrire directement

# Construire des chemins (compatible Windows/Linux/Mac)
chemin = Path("dossier") / "sous_dossier" / "fichier.txt"

# Lister les fichiers
for f in Path("mon_dossier").iterdir():
    print(f)

for f in Path(".").glob("*.txt"):      # tous les .txt
    print(f)

for f in Path(".").rglob("*.py"):      # récursif — tous les .py
    print(f)

# ── os — opérations système ─────────────────────────────────────

os.path.exists("fichier.txt")
os.path.join("dossier", "fichier.txt")  # compatible Windows
os.path.abspath("fichier.txt")          # chemin absolu
os.path.basename("/chemin/fichier.txt") # "fichier.txt"
os.path.dirname("/chemin/fichier.txt")  # "/chemin"

os.getcwd()                 # dossier courant
os.chdir("/autre/dossier")  # changer de dossier
os.listdir(".")             # liste les fichiers
os.makedirs("a/b/c", exist_ok=True)   # créer dossiers imbriqués
os.remove("fichier.txt")    # supprimer un fichier
os.rename("ancien.txt", "nouveau.txt")

# ── shutil — copier/déplacer ─────────────────────────────────────

shutil.copy("source.txt", "dest.txt")         # copie fichier
shutil.copytree("dossier_src", "dossier_dst") # copie dossier entier
shutil.move("source.txt", "dest/")            # déplace
shutil.rmtree("dossier")                      # supprime dossier entier
```

---

## 11. Modules et imports

```python
# Import standard
import os
import sys
import json
import math
import random
import datetime
import time
import re

# Import spécifique (plus lisible, évite les conflits)
from os import path, getcwd
from datetime import datetime, timedelta
from math import sqrt, pi, ceil, floor

# Alias
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Import conditionnel
try:
    import ujson as json  # version rapide
except ImportError:
    import json           # fallback standard

# __name__ — exécuter du code seulement si le fichier est lancé directement
if __name__ == "__main__":
    print("Ce code tourne seulement si on lance ce fichier")
    # Pas exécuté si le fichier est importé par un autre
```

---

## 12. Modules standards essentiels

### os et sys
```python
import os, sys

os.environ.get("DB_HOST", "localhost")  # variables d'environnement
sys.argv                                # arguments de la ligne de commande
sys.exit(0)                             # quitter le programme
sys.path                                # chemins de recherche des modules
print(f"Version Python : {sys.version}")
```

### datetime
```python
from datetime import datetime, date, timedelta

maintenant = datetime.now()
aujourd_hui = date.today()

maintenant.strftime("%d/%m/%Y %H:%M:%S")  # formater
datetime.strptime("2025-04-11", "%Y-%m-%d")  # parser

# Calculs
dans_7_jours = maintenant + timedelta(days=7)
hier         = maintenant - timedelta(days=1)
duree        = datetime(2025,12,31) - datetime.now()
duree.days   # nombre de jours
```

### json
```python
import json

# Dict → JSON string
json_str = json.dumps({"nom": "Alice", "age": 25})
json_str = json.dumps(data, ensure_ascii=False, indent=2)  # lisible, UTF-8

# JSON string → Dict
data = json.loads(json_str)

# Lire/écrire un fichier JSON
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
```

### random
```python
import random

random.randint(1, 100)           # entier aléatoire entre 1 et 100
random.random()                  # float entre 0 et 1
random.choice(["a","b","c"])     # élément aléatoire
random.choices(["a","b"], k=5)   # 5 éléments avec répétition
random.sample(range(100), 10)    # 10 éléments sans répétition
random.shuffle(liste)            # mélange en place
random.seed(42)                  # fixer le hasard (reproductible)
```

### math
```python
import math

math.sqrt(16)      # 4.0
math.pow(2, 8)     # 256.0
math.ceil(4.3)     # 5
math.floor(4.9)    # 4
math.pi            # 3.14159...
math.e             # 2.71828...
math.log(100, 10)  # 2.0 (log base 10)
math.log2(8)       # 3.0
math.factorial(5)  # 120
math.inf           # infini
math.isnan(x)      # True si NaN
math.isinf(x)      # True si infini
```

### re (expressions régulières)
```python
import re

# Chercher
re.search(r'\d+', 'Prix 150 euros')        # premier match
re.findall(r'\d+', 'Il y a 3 chats et 5 chiens')  # ['3','5']
re.match(r'^\d{4}', '2025-04-11')          # match depuis le début

# Remplacer
re.sub(r'\d+', 'X', 'J\'ai 25 ans')        # "J'ai X ans"

# Vérifier
bool(re.match(r'^[\w.]+@\w+\.\w+$', 'test@mail.com'))  # True

# Groupes
m = re.search(r'(\d{4})-(\d{2})-(\d{2})', '2025-04-11')
m.group(0)  # "2025-04-11"
m.group(1)  # "2025"
m.group(2)  # "04"

# Patterns utiles
r'^\S+@\S+\.\S+$'                    # email basique
r'^\+?[\d\s\-]{7,15}$'              # téléphone
r'^https?://[^\s]+'                  # URL
r'^\d{4}-\d{2}-\d{2}$'              # date YYYY-MM-DD
r'^(?=.*[A-Z])(?=.*\d).{8,}$'       # mot de passe fort
```

### collections
```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict

# Counter — compter
c = Counter("aabbcccddd")
c.most_common(2)   # [('d',3), ('c',3)]
c['a']             # 2

# defaultdict — dict avec valeur par défaut
dd = defaultdict(list)
dd["cle"].append(1)  # pas d'erreur si "cle" absent

# deque — file double (efficace pour ajouter/supprimer en début)
d = deque([1, 2, 3])
d.appendleft(0)
d.popleft()

# namedtuple — tuple avec des noms
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
p.x  # 10
```

### itertools
```python
import itertools

itertools.chain([1,2], [3,4])              # 1,2,3,4 — enchaîner
itertools.product([1,2], ['a','b'])        # (1,'a'),(1,'b'),(2,'a'),(2,'b')
itertools.combinations([1,2,3], 2)        # (1,2),(1,3),(2,3)
itertools.permutations([1,2,3], 2)        # toutes les permutations
itertools.groupby(sorted_data, key=...)   # grouper par clé
itertools.islice(range(100), 10)          # premiers 10 éléments
itertools.cycle([1,2,3])                  # 1,2,3,1,2,3,... (infini)
```

---

## 13. Programmation Orientée Objet (POO)

```python
# ── Classe de base ───────────────────────────────────────────────

class Voiture:
    # Variable de classe (partagée par toutes les instances)
    nombre_total = 0

    # Constructeur
    def __init__(self, marque: str, vitesse: int = 0):
        self.marque  = marque      # attribut public
        self._vitesse = vitesse    # _ = convention "protégé"
        self.__cle   = "secret"    # __ = pseudo-privé (name mangling)
        Voiture.nombre_total += 1

    # Méthode classique
    def accelerer(self, val: int) -> None:
        self._vitesse += val

    # Propriété (getter)
    @property
    def vitesse(self):
        return self._vitesse

    # Setter
    @vitesse.setter
    def vitesse(self, val):
        if val < 0:
            raise ValueError("La vitesse ne peut pas être négative")
        self._vitesse = val

    # Méthode de classe
    @classmethod
    def creer_electrique(cls, marque):
        return cls(marque, vitesse=0)

    # Méthode statique (pas d'accès à self ou cls)
    @staticmethod
    def valider_marque(marque: str) -> bool:
        return len(marque) > 0

    # Représentation
    def __repr__(self):
        return f"Voiture(marque={self.marque!r}, vitesse={self._vitesse})"

    def __str__(self):
        return f"{self.marque} à {self._vitesse} km/h"

    def __eq__(self, other):
        return self.marque == other.marque

    def __lt__(self, other):
        return self._vitesse < other._vitesse

v = Voiture("Toyota", 50)
v.accelerer(30)
print(v)             # Toyota à 80 km/h
print(v.vitesse)     # 80
v.vitesse = 100      # passe par le setter

# ── Héritage ─────────────────────────────────────────────────────

class VoitureElectrique(Voiture):
    def __init__(self, marque, batterie=100):
        super().__init__(marque)
        self.batterie = batterie

    def accelerer(self, val):
        self.batterie -= val * 0.1
        super().accelerer(val)   # appelle la méthode du parent

# ── Héritage multiple ────────────────────────────────────────────

class A:
    def bonjour(self):
        return "A"

class B(A):
    pass

class C(A):
    def bonjour(self):
        return "C"

class D(B, C):   # MRO : D → B → C → A
    pass

d = D()
d.bonjour()  # "C" (suit le MRO)

# ── Classe abstraite ─────────────────────────────────────────────

from abc import ABC, abstractmethod

class Forme(ABC):
    @abstractmethod
    def aire(self) -> float:
        pass

    def description(self):
        return f"Forme d'aire {self.aire()}"

class Cercle(Forme):
    def __init__(self, rayon):
        self.rayon = rayon

    def aire(self):
        return 3.14159 * self.rayon ** 2

# ── Dataclass (Python 3.7+) — moins de boilerplate ───────────────

from dataclasses import dataclass, field

@dataclass
class Produit:
    nom:   str
    prix:  float
    stock: int = 0
    tags:  list = field(default_factory=list)

    def est_disponible(self):
        return self.stock > 0

p = Produit("Laptop", 999.99, stock=10)
print(p)  # Produit(nom='Laptop', prix=999.99, stock=10, tags=[])

# ── Méthodes magiques (dunder methods) ───────────────────────────

class MaListe:
    def __init__(self):
        self.data = []

    def __len__(self):          return len(self.data)
    def __getitem__(self, i):   return self.data[i]
    def __setitem__(self, i, v): self.data[i] = v
    def __contains__(self, v):  return v in self.data
    def __iter__(self):         return iter(self.data)
    def __add__(self, other):
        result = MaListe()
        result.data = self.data + other.data
        return result
```

---

## 14. Gestion des packages — pip et venv

```bash
# Installer un package
pip install requests
pip install pandas numpy matplotlib
pip install flask fastapi uvicorn

# Versions
pip install requests==2.31.0     # version exacte
pip install "requests>=2.28"     # version minimale

# Lister les packages installés
pip list
pip show requests                # infos sur un package

# Exporter / restaurer
pip freeze > requirements.txt
pip install -r requirements.txt

# Environnement virtuel (TOUJOURS utiliser dans un projet)
python -m venv env               # créer
source env/bin/activate          # activer (Linux/Mac)
env\Scripts\activate             # activer (Windows)
deactivate                       # désactiver
```

---

## 15. Requêtes HTTP — requests

```python
import requests

# GET
r = requests.get("https://api.exemple.com/users")
r.status_code           # 200
r.json()                # dict Python
r.text                  # texte brut
r.headers               # en-têtes de réponse

# GET avec paramètres d'URL
r = requests.get("https://api.exemple.com/search", params={"q": "python", "page": 1})
# → https://api.exemple.com/search?q=python&page=1

# POST JSON
r = requests.post(
    "https://api.exemple.com/users",
    json={"nom": "Alice", "email": "alice@mail.com"}  # sérialise automatiquement
)

# POST formulaire
r = requests.post(url, data={"nom": "Alice"})

# En-têtes personnalisés
headers = {"Authorization": "Bearer mon_token", "Accept": "application/json"}
r = requests.get(url, headers=headers)

# Timeout
r = requests.get(url, timeout=5)       # 5 secondes max

# Gestion des erreurs
try:
    r = requests.get(url, timeout=10)
    r.raise_for_status()  # lève une exception si 4xx ou 5xx
    data = r.json()
except requests.exceptions.HTTPError as e:
    print(f"Erreur HTTP : {e}")
except requests.exceptions.ConnectionError:
    print("Erreur de connexion")
except requests.exceptions.Timeout:
    print("Délai dépassé")

# Session (réutilise la connexion, gère les cookies)
with requests.Session() as s:
    s.headers.update({"Authorization": "Bearer token"})
    r1 = s.get("https://api.exemple.com/profil")
    r2 = s.get("https://api.exemple.com/posts")
```

---

## 16. Base de données

### SQLite (inclus, aucune installation)
```python
import sqlite3

conn = sqlite3.connect("ma_base.db")   # crée le fichier si inexistant
conn.row_factory = sqlite3.Row         # accès par nom de colonne
cursor = conn.cursor()

# Créer une table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id    INTEGER PRIMARY KEY AUTOINCREMENT,
        nom   TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        age   INTEGER
    )
""")

# Insérer
cursor.execute("INSERT INTO users (nom, email, age) VALUES (?, ?, ?)", ("Alice", "alice@mail.com", 25))
conn.commit()  # valider

# Sélectionner
cursor.execute("SELECT * FROM users WHERE age > ?", (18,))
rows = cursor.fetchall()   # tous les résultats
row  = cursor.fetchone()   # un seul résultat

# Mettre à jour / Supprimer
cursor.execute("UPDATE users SET age = ? WHERE id = ?", (26, 1))
cursor.execute("DELETE FROM users WHERE id = ?", (1,))
conn.commit()

conn.close()

# Avec context manager (recommandé)
with sqlite3.connect("ma_base.db") as conn:
    conn.row_factory = sqlite3.Row
    rows = conn.execute("SELECT * FROM users").fetchall()
    for row in rows:
        print(dict(row))
```

### MySQL avec mysql-connector
```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost", database="ma_base",
    user="root", password="secret"
)
cursor = conn.cursor(dictionary=True)  # retourne des dicts

cursor.execute("SELECT * FROM users WHERE id = %s", (1,))
user = cursor.fetchone()

cursor.execute("INSERT INTO users (nom, email) VALUES (%s, %s)", ("Bob", "bob@mail.com"))
conn.commit()
print(cursor.lastrowid)  # ID inséré

cursor.close()
conn.close()
```

### SQLAlchemy (ORM — recommandé pour les projets)
```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import DeclarativeBase, Session

engine = create_engine("sqlite:///ma_base.db")

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id    = Column(Integer, primary_key=True)
    nom   = Column(String(100), nullable=False)
    email = Column(String(200), unique=True)

Base.metadata.create_all(engine)

with Session(engine) as session:
    # Créer
    user = User(nom="Alice", email="alice@mail.com")
    session.add(user)
    session.commit()

    # Lire
    users = session.query(User).all()
    user  = session.query(User).filter_by(email="alice@mail.com").first()
    user  = session.get(User, 1)

    # Modifier
    user.nom = "Alicia"
    session.commit()

    # Supprimer
    session.delete(user)
    session.commit()
```

---

## 17. Web avec Flask (API REST légère)

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

# Route GET
@app.route("/users", methods=["GET"])
def get_users():
    users = [{"id": 1, "nom": "Alice"}]
    return jsonify({"success": True, "users": users})

# Route POST
@app.route("/users", methods=["POST"])
def create_user():
    data = request.get_json()
    nom  = data.get("nom", "")
    if not nom:
        return jsonify({"error": "nom requis"}), 400
    # ... insérer en base
    return jsonify({"success": True, "id": 1}), 201

# Route avec paramètre dans l'URL
@app.route("/users/<int:user_id>", methods=["GET"])
def get_user(user_id):
    return jsonify({"id": user_id, "nom": "Alice"})

# Lancer le serveur
if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

---

## 18. Web avec FastAPI (API REST moderne, recommandée)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

# Schéma de données
class UserCreate(BaseModel):
    nom:   str
    email: str
    age:   int = None

class UserResponse(BaseModel):
    id:  int
    nom: str
    email: str

# Route GET
@app.get("/users", response_model=list[UserResponse])
def get_users():
    return [{"id": 1, "nom": "Alice", "email": "alice@mail.com"}]

# Route POST
@app.post("/users", response_model=UserResponse, status_code=201)
def create_user(user: UserCreate):
    if not user.nom:
        raise HTTPException(status_code=400, detail="nom requis")
    return {"id": 2, **user.dict()}

# Route avec paramètre
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"id": user_id, "nom": "Alice"}

# Lancer : uvicorn main:app --reload
```

---

## 19. Data Science — Pandas

```python
import pandas as pd

# Créer un DataFrame
df = pd.DataFrame({
    "nom": ["Alice", "Bob", "Charlie"],
    "age": [25, 30, 35],
    "ville": ["Paris", "Lyon", "Marseille"]
})

# Lire des fichiers
df = pd.read_csv("data.csv", encoding="utf-8", sep=",")
df = pd.read_excel("data.xlsx", sheet_name="Feuille1")
df = pd.read_json("data.json")

# Aperçu
df.head(5)         # 5 premières lignes
df.tail(5)         # 5 dernières
df.info()          # types et valeurs manquantes
df.describe()      # statistiques
df.shape           # (lignes, colonnes)
df.columns         # liste des colonnes
df.dtypes          # types de chaque colonne

# Accès
df["nom"]                    # colonne
df[["nom", "age"]]           # plusieurs colonnes
df.loc[0]                    # ligne par index
df.loc[0, "nom"]             # valeur précise
df.iloc[0:5, 0:2]            # par position

# Filtrage
df[df["age"] > 25]
df[(df["age"] > 25) & (df["ville"] == "Paris")]
df[df["nom"].str.contains("Ali")]
df[df["age"].isin([25, 30])]

# Modification
df["age"] = df["age"] + 1                    # modifier une colonne
df["adulte"] = df["age"] >= 18               # nouvelle colonne
df.rename(columns={"nom": "name"}, inplace=True)
df.drop(columns=["ville"], inplace=True)
df.drop(index=[0, 1], inplace=True)

# Valeurs manquantes
df.isnull().sum()             # count des NaN par colonne
df.dropna()                   # supprime les lignes avec NaN
df.fillna(0)                  # remplace NaN par 0
df.fillna(df.mean())          # remplace par la moyenne

# Tri
df.sort_values("age", ascending=False)
df.sort_values(["ville", "age"])

# Groupement
df.groupby("ville")["age"].mean()
df.groupby("ville").agg({"age": ["mean","max"], "nom": "count"})

# Jointures
pd.merge(df1, df2, on="id", how="left")  # left, right, inner, outer

# Exporter
df.to_csv("sortie.csv", index=False, encoding="utf-8")
df.to_excel("sortie.xlsx", index=False)
df.to_json("sortie.json", orient="records", force_ascii=False)
```

---

## 20. Data Science — NumPy

```python
import numpy as np

# Créer des tableaux
a = np.array([1, 2, 3, 4, 5])
b = np.zeros((3, 4))           # matrice 3x4 de zéros
c = np.ones((2, 3))            # matrice 2x3 de uns
d = np.eye(3)                  # matrice identité 3x3
e = np.arange(0, 10, 0.5)     # de 0 à 9.5, pas de 0.5
f = np.linspace(0, 1, 100)    # 100 points entre 0 et 1
g = np.random.rand(3, 3)      # matrice aléatoire

# Informations
a.shape       # (5,) — dimensions
a.dtype       # dtype('int64') — type
a.ndim        # 1 — nombre de dimensions
a.size        # 5 — nombre total d'éléments

# Opérations (vectorisées — très rapides)
a + 10        # ajoute 10 à chaque élément
a * 2
a ** 2
np.sqrt(a)
np.log(a)
np.exp(a)

# Opérations entre tableaux
a + b         # addition élément par élément
a @ b         # produit matriciel (ou np.dot(a, b))

# Statistiques
np.sum(a)
np.mean(a)
np.std(a)
np.min(a)
np.max(a)
np.argmin(a)  # index du minimum
np.argmax(a)  # index du maximum

# Reshape
a.reshape(5, 1)
a.flatten()

# Indexage avancé
a[a > 3]            # [4, 5] — filtrage booléen
a[(a > 1) & (a < 4)] # [2, 3]
```

---

## 21. Visualisation — Matplotlib

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)

# Graphique linéaire
plt.figure(figsize=(10, 6))
plt.plot(x, np.sin(x), label="sin(x)", color="blue")
plt.plot(x, np.cos(x), label="cos(x)", color="red", linestyle="--")
plt.title("Fonctions trigonométriques")
plt.xlabel("x")
plt.ylabel("y")
plt.legend()
plt.grid(True)
plt.savefig("graphique.png", dpi=150, bbox_inches="tight")
plt.show()

# Histogramme
data = np.random.randn(1000)
plt.hist(data, bins=30, color="steelblue", edgecolor="white")
plt.title("Distribution")
plt.show()

# Nuage de points
plt.scatter(x_data, y_data, c=couleurs, s=tailles, alpha=0.6)

# Graphique en barres
plt.bar(categories, valeurs, color="steelblue")

# Plusieurs sous-graphiques
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
axes[0,0].plot(x, np.sin(x))
axes[0,1].plot(x, np.cos(x))
axes[1,0].hist(np.random.randn(100))
axes[1,1].scatter(x[:20], np.random.rand(20))
plt.tight_layout()
plt.show()
```

---

## 22. Machine Learning — scikit-learn

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix
import pandas as pd

# Charger les données
df = pd.read_csv("data.csv")
X  = df.drop("cible", axis=1)  # features
y  = df["cible"]               # label

# Séparer train / test
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Normaliser
scaler  = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test  = scaler.transform(X_test)

# Entraîner un modèle
modele = RandomForestClassifier(n_estimators=100, random_state=42)
modele.fit(X_train, y_train)

# Prédire et évaluer
y_pred = modele.predict(X_test)
print(f"Précision : {accuracy_score(y_test, y_pred):.2%}")
print(classification_report(y_test, y_pred))

# Sauvegarder / charger un modèle
import joblib
joblib.dump(modele, "modele.pkl")
modele_charge = joblib.load("modele.pkl")

# Pipeline (enchaîner étapes)
from sklearn.pipeline import Pipeline
pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("modele", RandomForestClassifier())
])
pipeline.fit(X_train, y_train)
```

---

## 23. Automatisation et scripting

### Exécuter des commandes système
```python
import subprocess

# Lancer une commande
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
print(result.stderr)
print(result.returncode)  # 0 = succès

# Shell command
result = subprocess.run("echo Bonjour", shell=True, capture_output=True, text=True)

# Commande interactive
subprocess.run(["python", "script.py"], check=True)  # lève une exception si erreur
```

### Planifier des tâches
```python
import schedule
import time

def ma_tache():
    print("Tâche exécutée !")

schedule.every(10).seconds.do(ma_tache)
schedule.every().hour.do(ma_tache)
schedule.every().day.at("10:30").do(ma_tache)
schedule.every().monday.do(ma_tache)

while True:
    schedule.run_pending()
    time.sleep(1)
```

### Web scraping
```python
import requests
from bs4 import BeautifulSoup

r = requests.get("https://exemple.com", headers={"User-Agent": "Mozilla/5.0"})
soup = BeautifulSoup(r.text, "html.parser")

# Extraire des éléments
titre   = soup.find("h1").text
liens   = [a["href"] for a in soup.find_all("a", href=True)]
prix    = soup.select(".prix")[0].text          # sélecteur CSS
articles = soup.select("article.post")

# Naviguer dans la structure
parent   = element.parent
enfants  = element.children
suivant  = element.next_sibling
```

### Variables d'environnement
```python
import os
from dotenv import load_dotenv  # pip install python-dotenv

load_dotenv()  # charge le fichier .env

DB_HOST = os.getenv("DB_HOST", "localhost")
API_KEY = os.getenv("API_KEY")
```

### Arguments en ligne de commande
```python
import argparse

parser = argparse.ArgumentParser(description="Mon script")
parser.add_argument("fichier", help="Fichier d'entrée")
parser.add_argument("-o", "--output", default="sortie.csv", help="Fichier de sortie")
parser.add_argument("-v", "--verbose", action="store_true", help="Mode verbeux")
parser.add_argument("-n", "--nombre", type=int, default=10)

args = parser.parse_args()
print(args.fichier)    # argument positionnel
print(args.output)     # -o ou --output
print(args.verbose)    # True/False
```

---

## 24. Concurrence et asynchronisme

### Threading
```python
import threading

def tache(nom):
    print(f"Thread {nom} démarré")

threads = []
for i in range(5):
    t = threading.Thread(target=tache, args=(f"T{i}",))
    threads.append(t)
    t.start()

for t in threads:
    t.join()  # attendre la fin de tous les threads
```

### asyncio (I/O asynchrone — recommandé pour les API)
```python
import asyncio
import aiohttp  # pip install aiohttp

async def fetch(session, url):
    async with session.get(url) as r:
        return await r.json()

async def main():
    urls = ["https://api.exemple.com/1", "https://api.exemple.com/2"]
    async with aiohttp.ClientSession() as session:
        taches = [fetch(session, url) for url in urls]
        resultats = await asyncio.gather(*taches)  # en parallèle !
    return resultats

asyncio.run(main())

# Fonction async simple
async def attendre():
    await asyncio.sleep(1)  # attend sans bloquer
    return "fait"

# Avec FastAPI (tout est async)
@app.get("/lent")
async def route_lente():
    await asyncio.sleep(2)
    return {"message": "terminé"}
```

---

## 25. Tests

```python
# ── unittest (inclus) ────────────────────────────────────────────

import unittest

def additionner(a, b):
    return a + b

class TestAddition(unittest.TestCase):
    def test_entiers(self):
        self.assertEqual(additionner(2, 3), 5)

    def test_negatif(self):
        self.assertEqual(additionner(-1, 1), 0)

    def test_type(self):
        self.assertIsInstance(additionner(1, 2), int)

    def test_exception(self):
        with self.assertRaises(TypeError):
            additionner("a", 1)

if __name__ == "__main__":
    unittest.main()

# ── pytest (recommandé — pip install pytest) ─────────────────────

# fichier test_fonctions.py
def test_addition():
    assert additionner(2, 3) == 5

def test_addition_negative():
    assert additionner(-1, 1) == 0

def test_avec_fixture():
    # pytest fixtures pour partager des données
    pass

# Lancer les tests
# pytest test_fonctions.py
# pytest -v                   (verbeux)
# pytest -k "test_addition"  (filtrer)
# pytest --cov               (couverture)
```

---

## 26. Logging

```python
import logging

# Configuration de base
logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s [%(levelname)s] %(name)s : %(message)s",
    handlers=[
        logging.FileHandler("app.log", encoding="utf-8"),
        logging.StreamHandler()  # aussi dans la console
    ]
)

logger = logging.getLogger(__name__)

# Niveaux (du moins au plus critique)
logger.debug("Détail de débogage")      # DEBUG
logger.info("Information normale")      # INFO
logger.warning("Avertissement")         # WARNING
logger.error("Erreur récupérable")      # ERROR
logger.critical("Erreur fatale")        # CRITICAL

# En production : level=logging.WARNING ou ERROR
# En développement : level=logging.DEBUG
```

---

## 27. Gestion de configuration

```python
# config.ini
import configparser

config = configparser.ConfigParser()
config.read("config.ini")

db_host = config["database"]["host"]
debug   = config.getboolean("app", "debug")

# config.json
import json
with open("config.json") as f:
    config = json.load(f)

# .env avec python-dotenv
from dotenv import load_dotenv
import os
load_dotenv()
DB_URL = os.getenv("DATABASE_URL")

# pydantic-settings (recommandé pour FastAPI)
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    db_host: str = "localhost"
    db_name: str
    secret_key: str
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
print(settings.db_host)
```

---

## 28. Décorateurs avancés

```python
import functools
import time

# Décorateur de timing
def timer(func):
    @functools.wraps(func)  # préserve le nom et la docstring
    def wrapper(*args, **kwargs):
        debut = time.perf_counter()
        result = func(*args, **kwargs)
        fin = time.perf_counter()
        print(f"{func.__name__} : {(fin-debut)*1000:.2f} ms")
        return result
    return wrapper

# Décorateur avec paramètres
def retry(fois=3, delai=1):
    def decorateur(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for tentative in range(fois):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if tentative == fois - 1:
                        raise
                    time.sleep(delai)
        return wrapper
    return decorateur

@timer
@retry(fois=3, delai=2)
def appel_api():
    # ...
    pass

# Décorateur de cache
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

fibonacci(100)  # ultra-rapide grâce au cache
```

---

## 29. Context Managers (with)

```python
# Créer son propre context manager
class Chronometre:
    def __enter__(self):
        self.debut = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.duree = time.perf_counter() - self.debut
        print(f"Durée : {self.duree*1000:.2f} ms")
        return False  # ne supprime pas les exceptions

with Chronometre() as c:
    time.sleep(0.1)
# Durée : 100.xx ms

# Avec contextlib (plus simple)
from contextlib import contextmanager

@contextmanager
def ouvrir_connexion(url):
    conn = creer_connexion(url)
    try:
        yield conn
    finally:
        conn.fermer()

with ouvrir_connexion("localhost") as conn:
    conn.executer("SELECT 1")
```

---

## 30. Ce qu'il ne faut JAMAIS faire

| ❌ À éviter | ✅ À faire |
|---|---|
| `exec(input())` | Jamais exec/eval avec données utilisateur |
| `password = "secret"` dans le code | Variables d'environnement + `.env` |
| `except:` (attrape tout) | `except Exception as e:` |
| `import *` | Imports explicites |
| Fichiers ouverts sans `with` | Toujours utiliser `with open(...)` |
| `== None` | `is None` |
| Concaténer dans une boucle : `s += x` | `"".join(liste)` |
| `l = []` comme paramètre par défaut | `def f(l=None): l = l or []` |
| Stocker mots de passe en clair | `hashlib` ou `bcrypt` |
| Requêtes SQL en f-string | Paramètres `?` ou `%s` |

---

## 31. Résumé ultra-rapide — La feuille de triche

```python
# Types
x = 42; f = 3.14; s = "texte"; b = True; n = None
lst = [1,2,3]; dct = {"k":"v"}; tpl = (1,2); st = {1,2,3}

# Conditions
if x > 0: ...
val = "oui" if x > 0 else "non"

# Boucles
for i in range(10): ...
for i, v in enumerate(lst): ...
for k, v in dct.items(): ...
[x*2 for x in lst if x > 0]  # list comprehension

# Fonctions
def f(a, b=0, *args, **kwargs): return a + b
lambda x: x * 2

# String
f"Bonjour {nom}"
s.split() s.join() s.strip() s.replace() s.startswith() s.find()
s.lower() s.upper() s.format()

# Listes
lst.append() lst.pop() lst.remove() lst.sort() sorted(lst)
len() sum() min() max() zip() enumerate() map() filter()

# Dict
d.get(k, default) d.items() d.keys() d.values()
d.update() d.pop() {**d1, **d2}

# Fichiers
with open("f.txt", "r") as f: contenu = f.read()
with open("f.txt", "w") as f: f.write("...")

# JSON
import json
json.dumps(data, ensure_ascii=False)
json.loads(json_str)

# HTTP
import requests
r = requests.get(url, params={}, headers={}, timeout=10)
r = requests.post(url, json={})
r.json() r.status_code r.raise_for_status()

# BDD SQLite
import sqlite3
with sqlite3.connect("db.sqlite3") as conn:
    conn.row_factory = sqlite3.Row
    rows = conn.execute("SELECT * FROM t WHERE id=?", (id,)).fetchall()

# Erreurs
try: ...
except ValueError as e: print(e)
finally: ...

# Classes
class Truc:
    def __init__(self, x): self.x = x
    def __repr__(self): return f"Truc({self.x})"
    @property
    def val(self): return self.x
    @classmethod
    def creer(cls): return cls(0)
    @staticmethod
    def valider(x): return x > 0

# Décorateurs
@property @classmethod @staticmethod
@functools.wraps @lru_cache(maxsize=128)

# Async
async def f(): await asyncio.sleep(1)
asyncio.run(f())
```

---

*Guide généré pour être autonome en Python — du scripting basique au Machine Learning en passant par les APIs et la Data Science.*
