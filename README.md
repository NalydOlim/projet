# Projet

Ce dépôt contient le plan pour un projet collaboratif à deux.

## Description

Ce projet est en cours de planification et sera développé en collaboration entre deux personnes.

## Installation

### Prérequis
- Python 3.9+ installé sur votre Mac
- Git installé

### Étapes d'installation

1. **Créer l'environnement virtuel** :
   ```bash
   python3 -m venv venv
   ```

2. **Activer l'environnement virtuel** :
   ```bash
   source venv/bin/activate
   ```

3. **Installer les dépendances** :
   ```bash
   pip install -r requirements.txt
   ```

   Ou si `requirements.txt` n'existe pas encore :
   ```bash
   pip install Flask
   ```

4. **Lancer le serveur** :
   ```bash
   python app.py
   ```

Le serveur sera accessible sur : **http://localhost:5000**

## Développement

### Structure du projet

```
.
├── app.py              # Application Flask principale
├── requirements.txt    # Dépendances Python
├── .gitignore         # Fichiers ignorés par Git
├── README.md          # Documentation du projet
└── venv/              # Environnement virtuel (NE PAS COMMITTER)
```

### Lancer le serveur en mode développement

```bash
source venv/bin/activate
python app.py
```

Le serveur démarre en mode debug sur `localhost:5000`.

## Git

### Initialiser Git (si pas déjà fait)

```bash
git init
```

### Fichiers à committer (staged)

✅ **À COMMITTER** :
- `app.py`
- `requirements.txt`
- `.gitignore`
- `README.md`
- Tous les fichiers source Python (`.py`)
- Tous les fichiers de configuration nécessaires

### Fichiers à NE JAMAIS committer

❌ **NE JAMAIS COMMITTER** :
- `venv/` (environnement virtuel)
- `__pycache__/` (cache Python)
- `*.pyc` (fichiers compilés Python)
- `.DS_Store` (fichiers système macOS)
- `.env` (variables d'environnement sensibles)
- `instance/` (données Flask locales)

### Commandes Git de base

1. **Vérifier le statut** :
   ```bash
   git status
   ```

2. **Ajouter les fichiers** (seulement les fichiers à committer) :
   ```bash
   git add app.py requirements.txt .gitignore README.md
   ```

3. **Créer un commit** :
   ```bash
   git commit -m "Initialisation du projet Flask"
   ```

4. **Ajouter le remote GitHub** (si nécessaire) :
   ```bash
   git remote add origin https://github.com/votre-username/votre-repo.git
   ```

5. **Pousser vers GitHub** :
   ```bash
   git push -u origin main
   ```

### Checklist avant commit

- [ ] Vérifier que `venv/` n'est pas dans `git status`
- [ ] Vérifier que `__pycache__/` n'est pas dans `git status`
- [ ] Vérifier que `.DS_Store` n'est pas dans `git status`
- [ ] Tester que `python app.py` fonctionne
- [ ] Vérifier que http://localhost:5000 répond correctement

## Run local OK ✅

**Commande** :
```bash
source venv/bin/activate && python app.py
```

**URL** : http://localhost:5000

**Résultat attendu** : "Serveur Python OK 🚀"
