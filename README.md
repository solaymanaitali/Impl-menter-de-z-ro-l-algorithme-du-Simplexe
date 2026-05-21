# 🔢 Algorithme du Simplexe — Python + PyQt5

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)
![PyQt5](https://img.shields.io/badge/PyQt5-GUI-green?style=for-the-badge&logo=qt)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

**Implémentation complète de la méthode du Simplexe avec interface graphique interactive**

*Projet académique — ENSAO (École Nationale des Sciences Appliquées d'Oujda)*  
*Encadré par : Pr. Abderrahim Mbarkii*

</div>

---

## 📋 Table des matières

- [À propos](#-à-propos)
- [Fonctionnalités](#-fonctionnalités)
- [Démonstration](#-démonstration)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Architecture](#-architecture)
- [Algorithme](#-algorithme)
- [Cas particuliers gérés](#-cas-particuliers-gérés)
- [Équipe](#-équipe)

---

## 📖 À propos

Ce projet implémente l'**algorithme du Simplexe**, méthode fondamentale de la programmation linéaire introduite par George Dantzig en 1947. Il permet de résoudre des problèmes d'optimisation de la forme :

```
Maximiser / Minimiser  Z = c₁x₁ + c₂x₂ + ... + cₙxₙ

Sous contraintes :     a₁₁x₁ + a₁₂x₂ + ... + a₁ₙxₙ ≤ b₁
                       a₂₁x₁ + a₂₂x₂ + ... + a₂ₙxₙ ≤ b₂
                       ...
                       x₁, x₂, ..., xₙ ≥ 0
```

L'application propose une **interface graphique PyQt5** permettant de visualiser chaque itération du tableau du Simplexe de manière pédagogique et interactive.

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 🖥️ **Interface graphique** | GUI intuitive développée avec PyQt5 |
| ➕ **Maximisation & Minimisation** | Support des deux types d'objectifs |
| 📊 **Tableaux pas-à-pas** | Affichage de chaque itération du Simplexe |
| 🎯 **Pivot mis en évidence** | Élément pivot coloré dans chaque tableau |
| 🔢 **Calculs exacts** | Utilisation du module `Fraction` pour éviter les erreurs d'arrondi |
| ⚠️ **Cas particuliers** | Détection des solutions multiples, non bornées et dégénérées |
| 📐 **Standardisation** | Affichage automatique de la forme standard du problème |
| 🔄 **Réinitialisation** | Reset complet du formulaire en un clic |

---

## 🎬 Démonstration

### Exemple résolu par l'application

**Problème :**
```
Maximiser  Z = 40x₁ + 30x₂

Sous :     2x₁ +  x₂ ≤ 100
            x₁ + 3x₂ ≤  90
           x₁, x₂ ≥ 0
```

**Tableau initial :**

|       | x₁  | x₂  | s₁ | s₂ | b   |
|-------|-----|-----|----|----|-----|
| Z     | -40 | -30 | 0  | 0  | 0   |
| s₁    | 2   | 1   | 1  | 0  | 100 |
| s₂    | 1   | 3   | 0  | 1  | 90  |

**Solution optimale :** `x₁ = 42, x₂ = 16, Z_max = 2160`

---

## ⚙️ Installation

### Prérequis

- Python 3.8 ou supérieur
- pip

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/votre-username/simplexe-python.git
cd simplexe-python

# 2. Créer un environnement virtuel (recommandé)
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

# 3. Installer les dépendances
pip install PyQt5

# 4. Lancer l'application
python main.py
```

### Dépendances

```txt
PyQt5>=5.15.0
fractions  # module standard Python (aucune installation requise)
```

---

## 🚀 Utilisation

1. **Lancer** l'application avec `python main.py`
2. **Saisir** le nombre de variables de décision et de contraintes
3. **Cliquer** sur *Valider* pour accéder au formulaire de saisie
4. **Remplir** les coefficients de la fonction objectif et des contraintes
5. **Choisir** Maximiser ou Minimiser
6. **Cliquer** sur *Générer* pour lancer la résolution
7. **Visualiser** les tableaux du Simplexe itération par itération

---

## 🏗️ Architecture

```
simplexe-python/
│
├── main.py                  # Point d'entrée de l'application
├── images/
│   ├── ensao.png            # Logo de l'école
│   └── ensaotransp.png      # Logo transparent
├── README.md
└── requirements.txt
```

### Structure des méthodes principales

```
Simplexe (QWidget)
│
├── Interface graphique
│   ├── setupUI()            # Mise en place de l'interface
│   ├── setup_form_widget()  # Formulaire de saisie initiale
│   └── Saisir_Donnee()      # Formulaire des coefficients
│
├── Algorithme
│   ├── fill_matrix()        # Construction du tableau initial
│   ├── find_Pivot()         # Sélection du pivot (critères de Dantzig)
│   ├── transform_matrix()   # Opération de pivotage (règle du rectangle)
│   ├── check_Z_row()        # Critère d'optimalité
│   └── Solve_Simlexe()      # Boucle principale de résolution
│
└── Affichage & Résultats
    ├── draw_Table()          # Rendu du tableau du Simplexe
    ├── Table_Description()   # Point extrême, base, critères
    ├── Standarisation()      # Affichage de la forme standard
    ├── Solution()            # Affichage de la solution optimale
    └── No_Solution()         # Gestion des cas sans solution
```

---

## 📐 Algorithme

```
ENTRÉE : matrice A, vecteur b, vecteur c
SORTIE : solution optimale x*, valeur Z*

1. Standardiser le problème (ajout des variables d'écart)
2. Construire le tableau initial du Simplexe
3. TANT QUE ∃ coefficient négatif dans la ligne Z :
   a. Sélectionner la variable entrante  → colonne avec le min de Z
   b. Sélectionner la variable sortante  → min( bᵢ / aᵢⱼ ) avec aᵢⱼ > 0
   c. Effectuer le pivot (règle du rectangle)
   d. Mettre à jour la base
4. Lire la solution optimale dans le tableau final
```

**Règle du rectangle (pivotage) :**
```
nouveau(d) = ancien(d) - ( c / a ) × b
```

---

## ⚠️ Cas particuliers gérés

| Cas | Détection | Comportement |
|-----|-----------|--------------|
| ✅ **Solution unique** | Tous les Zⱼ - Cⱼ ≥ 0, coûts réduits non nuls | Affichage de x* et Z* |
| ♾️ **Solutions multiples** | Zⱼ - Cⱼ = 0 pour une variable hors-base | Message + solution affichée |
| 🚫 **Problème non borné** | Colonne entrante avec tous aᵢⱼ ≤ 0 | Message d'avertissement |
| 🔄 **Dégénérescence** | Variable de base avec valeur nulle | Traitement sans cyclage |
| ❌ **Absence de solution** | Domaine admissible vide | Message d'erreur explicite |

---

## 👥 Équipe

| Nom | Rôle |
|-----|------|
| AIT YHIA Mbarek | Développement & Algorithme |
| SABIRI Younes | Développement & Algorithme |
| Koujili Ayoub | Développement & Tests |
| KOULAGNA Mouhammad Soudays | Théorie & Documentation |
| AIT Ali Solayman | Théorie & Documentation |
| Mahamat Tahir Taboye | Tests & Validation |
| EL FAHSSI Iliass | Interface graphique |
| MOHAMMED Chbicheb | Interface graphique |

**Encadrant :** Pr. Abderrahim Mbarkii — ENSAO, Université Mohammed Premier, Oujda

---

## 📚 Références

- Dantzig, G.B. (1963). *Linear Programming and Extensions*. Princeton University Press.
- [PHPSimplex — Biographie de Dantzig](https://www.phpsimplex.com/fr/biographie_Dantzig.htm)
- [Wikipedia — George Dantzig](https://fr.wikipedia.org/wiki/George_Dantzig)
- [Ressources UNIT — Programmation Linéaire](https://ressources.unit.eu/cours/EnsROtice/EnsROtice-ProgLinEMSE/co/Etape07.html)

---

<div align="center">

**© 2025 — ENSAO, Université Mohammed Premier d'Oujda**

*All rights reserved*

</div>
