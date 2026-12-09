# TP 2 — Architectures 2-tiers et 3-tiers comparées

**Applications Client-Serveur et Web (ACSW) — Licence 2 Réseaux et Télécommunications**
UCAD · École Supérieure Polytechnique Année universitaire 2026-2027
Etudiants: ABDOU SAMBA GUEYE/FATOU NDOYE
Enseignant : Dr Keba GUEYE ·



## Architecture

```mermaid
flowchart LR
  subgraph T2["2-tiers"]
    C["Poste client<br/>présentation + logique métier"] -->|"SQL, port 3306"| DB1[("VM1 - MariaDB")]
  end
  subgraph T3["3-tiers"]
    N["Navigateur<br/>présentation"] -->|"HTTP, port 80"| A["VM2 - Apache + PHP<br/>logique métier"] -->|"SQL, port 3306"| DB2[("VM1 - MariaDB")]
  end
```

| Machine | Adresse | Rôle |
|---|---|---|
| Hôte Windows (VMnet1) | 192.168.56.1 | Tier 1 : `client_lourd.py` (2-tiers), puis navigateur (3-tiers) |
| VM1 — Ubuntu (`vm1`) | 192.168.56.11 | Serveur de données MariaDB (base `scolarite`) |
| VM2 — Ubuntu (`vm2`) | 192.168.56.12 | Serveur d'application Apache 2.4 + PHP 8.3 ; second poste client en 2-tiers |

Réalisé avec VMware Workstation, réseau « hôte uniquement » 192.168.56.0/24. La base `scolarite` (30 étudiants, 180 notes) vient du TP 1 et n'est pas incluse dans ce dépôt.

## Contenu du dépôt

```
.
├── README.md
├── compte-rendu/    Compte rendu complet (Word) : réponses Q1 à Q16
├── captures/        38 captures d'écran numérotées (fig01 à fig38)
├── sql/             utilisateurs_tp2.sql, volume.sql, volume_annuler.sql
└── src/
    ├── 2-tiers/     client_lourd.py (version 1.0 fournie)
    └── 3-tiers/app3tiers/   index.php, releve.php, classement.php, style.css, inc/ (config, metier, gabarit)
```

## Résultats principaux

| Critère | 2-tiers (client lourd) | 3-tiers (web) |
|---|---|---|
| Logiciel par poste | Python + pymysql + script | Navigateur |
| Nouvelle règle (v1.1) | À refaire sur chaque poste | 1 fichier (`inc/metier.php`) sur 1 serveur |
| Cohérence | ESP260011 : VALIDÉ (Windows v1.0) / NON VALIDÉ (VM2 v1.1) ; 18 ou 16 admis | Une seule copie de la règle : NON VALIDÉ, 16 admis pour tous |
| Volume reçu (120 180 notes) | 120 180 lignes, 2 407,3 Kio | Quelques Kio (page HTML) |
| Temps du classement | 342 ms de transfert, 0,89 s au total (tri en Python) | 486 ms (calcul SQL par le SGBD sur VM1) |
| Exposition de la base | Port 3306 ouvert aux clients, identifiants dans le programme | Port 3306 ouvert à VM2 seulement, mot de passe dans `config.php` côté serveur |
| Pare-feu sur VM1 | Le client lourd ne peut plus se connecter | L'application web fonctionne toujours |

## Reproduire le TP (résumé)



```bash
sudo mariadb < sql/utilisateurs_tp2.sql          # compte app_scolarite, autorisé depuis 192.168.56.12 seulement
```

**VM2** (serveur d'application) :

```bash
sudo apt install -y apache2 php libapache2-mod-php php-mysql
sudo cp -r src/3-tiers/app3tiers /var/www/html/scolarite
```

Puis ouvrir `http://192.168.56.12/scolarite/` depuis le navigateur de Windows.

**Poste client** (2-tiers) :

```bash
py -m pip install pymysql          # Windows ; sous Linux : sudo apt install python3-pymysql
py src/2-tiers/client_lourd.py
```

**Volume de données** (partie 4) : `sudo mariadb scolarite < sql/volume.sql`, mesures, puis `sudo mariadb scolarite < sql/volume_annuler.sql`.
**Pare-feu** (partie 5) : règles `ufw` détaillées dans le compte rendu.

## Évolution de la règle métier (version 1.1)

Règle : une note strictement inférieure à 8 dans un EC empêche la validation (`NOTE_ELIMINATOIRE = 8.0`).

**2-tiers — `client_lourd.py`** (à modifier sur chaque poste) :

```python
VERSION = "1.1"
NOTE_ELIMINATOIRE = 8.0          # règle métier n°3 (v1.1)

def valide(notes):
    return moyenne(notes) >= SEUIL_VALIDATION and all(float(v) >= NOTE_ELIMINATOIRE for v, _ in notes)

# dans releve()      : decision = "VALIDÉ" if valide(notes) else "NON VALIDÉ"
# dans classement()  : admis = sum(1 for n in par_etudiant.values() if valide(n))
```

**3-tiers — `inc/metier.php`** (un seul fichier, sur VM2) :

```php
const VERSION_APPLI = '1.1';
const NOTE_ELIMINATOIRE = 8.0;   // règle métier n°3 (v1.1)

// dans releve() :
$eliminatoire = false;
foreach ($etu['notes'] as $n) { if ((float) $n['valeur'] < NOTE_ELIMINATOIRE) $eliminatoire = true; }
$etu['decision'] = ($etu['moyenne'] >= SEUIL_VALIDATION && !$eliminatoire) ? 'VALIDÉ' : 'NON VALIDÉ';

// dans classement() : bilan calculé par le SGBD
// SELECT COUNT(*) AS total, SUM(m >= ? AND mini >= ?) AS admis FROM
//   (SELECT <moyenne> AS m, MIN(n.valeur) AS mini FROM note n JOIN ec e ON e.code = n.ec GROUP BY n.matricule) t
```

## Captures d'écran

### Préparation de l'environnement
<p align="center"><img src="captures/fig01_p0_ping-vm1-vm2.png" width="640" alt="Figure 1"><br><em>Figure 1 — Windows joint VM1 (192.168.56.11) et VM2 (192.168.56.12).</em></p>
<p align="center"><img src="captures/fig02_p0_port3306-ouvert.png" width="640" alt="Figure 2"><br><em>Figure 2 — Avant le pare-feu : port 3306 de VM1 joignable depuis Windows.</em></p>
<p align="center"><img src="captures/fig03_p0_vm1-reseau-mariadb.png" width="640" alt="Figure 3"><br><em>Figure 3 — VM1 : IP 192.168.56.11, droits du compte `etudiant`, MariaDB sur 0.0.0.0:3306.</em></p>

### Partie 1 — 2-tiers (client lourd)
<p align="center"><img src="captures/fig04_p1_windows-python-pymysql.png" width="640" alt="Figure 4"><br><em>Figure 4 — Windows : Python 3.13, pymysql, lancement du client lourd.</em></p>
<p align="center"><img src="captures/fig05_p1_windows-liste.png" width="640" alt="Figure 5"><br><em>Figure 5 — Windows, option 1 : liste des 30 étudiants.</em></p>
<p align="center"><img src="captures/fig06_p1_windows-releve-ESP260001.png" width="640" alt="Figure 6"><br><em>Figure 6 — Windows, option 2 : relevé de ESP260001 (10,75 — VALIDÉ).</em></p>
<p align="center"><img src="captures/fig07_p1_windows-classement.png" width="640" alt="Figure 7"><br><em>Figure 7 — Windows, option 3 : 180 lignes, 5 ms, 4,2 Kio, 18 admis / 30.</em></p>
<p align="center"><img src="captures/fig08_p1_vm2-liste.png" width="640" alt="Figure 8"><br><em>Figure 8 — VM2, option 1 : liste des étudiants.</em></p>
<p align="center"><img src="captures/fig09_p1_vm2-releve-ESP260001.png" width="640" alt="Figure 9"><br><em>Figure 9 — VM2, option 2 : même résultat qu'en Windows.</em></p>
<p align="center"><img src="captures/fig10_p1_vm2-classement.png" width="640" alt="Figure 10"><br><em>Figure 10 — VM2, option 3 : classement identique.</em></p>

### Partie 2 — 3-tiers (application web PHP)
<p align="center"><img src="captures/fig11_p2_vm2-arborescence-app.png" width="640" alt="Figure 11"><br><em>Figure 11 — VM2 : arborescence de l'application (dossier `inc/`).</em></p>
<p align="center"><img src="captures/fig12_p2_vm2-apache-actif.png" width="640" alt="Figure 12"><br><em>Figure 12 — VM2 : Apache actif.</em></p>
<p align="center"><img src="captures/fig13_p2_vm2-php-version.png" width="640" alt="Figure 13"><br><em>Figure 13 — VM2 : PHP 8.3.6.</em></p>
<p align="center"><img src="captures/fig14_p2_vm1-utilisateurs-tp2-sql.png" width="640" alt="Figure 14"><br><em>Figure 14 — VM1 : `utilisateurs_tp2.sql` (compte limité à 192.168.56.12).</em></p>
<p align="center"><img src="captures/fig15_p2_vm1-comptes-mariadb.png" width="640" alt="Figure 15"><br><em>Figure 15 — VM1 : comptes MariaDB après le script.</em></p>
<p align="center"><img src="captures/fig16_p2_vm1-grants-app-scolarite.png" width="640" alt="Figure 16"><br><em>Figure 16 — VM1 : droits de `app_scolarite` (SELECT sur scolarite).</em></p>
<p align="center"><img src="captures/fig17_p2_web-liste-v1.0.png" width="640" alt="Figure 17"><br><em>Figure 17 — Navigateur : liste des étudiants, page produite par vm2, version 1.0.</em></p>
<p align="center"><img src="captures/fig18_p2_web-classement-v1.0.png" width="640" alt="Figure 18"><br><em>Figure 18 — Navigateur : classement v1.0, 18 admis / 30.</em></p>
<p align="center"><img src="captures/fig19_p2_curl-config-php.png" width="640" alt="Figure 19"><br><em>Figure 19 — `curl -i` sur `config.php` : HTTP 200, Content-Length 0 (le fichier est exécuté, jamais envoyé).</em></p>

### Partie 3 — Évolution d'une règle métier (v1.1)
<p align="center"><img src="captures/fig20_p3_2tiers-vm2-modifs-v1.1.png" width="640" alt="Figure 20"><br><em>Figure 20 — VM2 : lignes modifiées de `client_lourd.py` (v1.1).</em></p>
<p align="center"><img src="captures/fig21_p3_2tiers-windows-ESP260011-v1.0.png" width="640" alt="Figure 21"><br><em>Figure 21 — Windows (v1.0) : ESP260011 VALIDÉ.</em></p>
<p align="center"><img src="captures/fig22_p3_2tiers-vm2-ESP260011-v1.1.png" width="640" alt="Figure 22"><br><em>Figure 22 — VM2 (v1.1) : ESP260011 NON VALIDÉ, 16 admis / 30.</em></p>
<p align="center"><img src="captures/fig23_p3_2tiers-cote-a-cote.png" width="640" alt="Figure 23"><br><em>Figure 23 — Les deux postes côte à côte : décisions contradictoires.</em></p>
<p align="center"><img src="captures/fig24_p3_3tiers-php-l-metier.png" width="640" alt="Figure 24"><br><em>Figure 24 — VM2 : `php -l` et lignes modifiées de `metier.php`.</em></p>
<p align="center"><img src="captures/fig25_p3_3tiers-web-ESP260011-v1.0.png" width="640" alt="Figure 25"><br><em>Figure 25 — Navigateur, avant : ESP260011 VALIDÉ (v1.0).</em></p>
<p align="center"><img src="captures/fig26_p3_3tiers-web-ESP260011-v1.1.png" width="640" alt="Figure 26"><br><em>Figure 26 — Navigateur, après : ESP260011 NON VALIDÉ (v1.1), rien changé sur le poste.</em></p>
<p align="center"><img src="captures/fig27_p3_3tiers-web-classement-v1.1.png" width="640" alt="Figure 27"><br><em>Figure 27 — Navigateur : classement v1.1, 16 admis / 30.</em></p>
<p align="center"><img src="captures/fig28_p3_3tiers-curl-vm2-v1.1.png" width="640" alt="Figure 28"><br><em>Figure 28 — VM2 (curl) : même résultat v1.1.</em></p>

### Partie 4 — Volume de données et réseau
<p align="center"><img src="captures/fig29_p4_vm1-compte-initial.png" width="640" alt="Figure 29"><br><em>Figure 29 — VM1 : 30 étudiants, 180 notes.</em></p>
<p align="center"><img src="captures/fig30_p4_vm1-compte-apres-volume.png" width="640" alt="Figure 30"><br><em>Figure 30 — VM1 : 20 030 étudiants, 120 180 notes après `volume.sql`.</em></p>
<p align="center"><img src="captures/fig31_p4_2tiers-volume-120180-lignes.png" width="640" alt="Figure 31"><br><em>Figure 31 — Client lourd : 120 180 lignes en 342 ms (2 407,3 Kio).</em></p>
<p align="center"><img src="captures/fig32_p4_2tiers-temps-total.png" width="640" alt="Figure 32"><br><em>Figure 32 — Client lourd : 0,89 s au total.</em></p>
<p align="center"><img src="captures/fig33_p4_3tiers-volume-486ms.png" width="640" alt="Figure 33"><br><em>Figure 33 — Web : classement calculé par le SGBD en 486 ms.</em></p>
<p align="center"><img src="captures/fig34_p4_vm1-retour-etat-initial.png" width="640" alt="Figure 34"><br><em>Figure 34 — VM1 : retour à 30 / 180 après `volume_annuler.sql`.</em></p>

### Partie 5 — Sécurité (pare-feu)
<p align="center"><img src="captures/fig35_p5_vm1-ufw-regles.png" width="640" alt="Figure 35"><br><em>Figure 35 — VM1 : règles ufw (3306 autorisé depuis VM2 seulement).</em></p>
<p align="center"><img src="captures/fig36_p5_windows-port3306-ferme.png" width="640" alt="Figure 36"><br><em>Figure 36 — Windows : port 3306 fermé (TcpTestSucceeded False).</em></p>
<p align="center"><img src="captures/fig37_p5_2tiers-connexion-impossible.png" width="640" alt="Figure 37"><br><em>Figure 37 — Client lourd : connexion impossible (timed out).</em></p>
<p align="center"><img src="captures/fig38_p5_3tiers-web-fonctionne.png" width="640" alt="Figure 38"><br><em>Figure 38 — Navigateur : l'application web fonctionne toujours.</em></p>

## Compte rendu

Le compte rendu complet (réponses aux questions Q1 à Q16, tableaux de mesures, synthèse) est dans [`compte-rendu/CR_TP2_Architectures_2tiers_3tiers.docx`](compte-rendu/CR_TP2_Architectures_2tiers_3tiers.docx).

## Avertissement sécurité

Les fichiers `client_lourd.py` et `inc/config.php` contiennent les **identifiants de laboratoire fournis par le TP** (comptes `etudiant` et `app_scolarite`, valables uniquement sur des VM d'un réseau privé « hôte uniquement »). C'est précisément le défaut du 2-tiers étudié dans ce TP. Ne réutilisez jamais ces mots de passe ailleurs et, de préférence, gardez ce dépôt **privé**.

## Crédits

Énoncé, scripts SQL et code de départ : Dr Keba GUEYE, ESP/UCAD (ACSW L2 RT, 2026-2027). Compte rendu et captures : l'auteur de ce dépôt.
