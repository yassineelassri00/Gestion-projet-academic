# Academia — Plateforme de projets académiques

Application Django (projet standard) + base SQLite (`academic_platform.db`).

## Lancer sur Windows (PowerShell)

Dans le dossier du projet :

```powershell
cd "C:\Users\Céline\Desktop\academic_PYlatforme"
```

### Option recommandée (environnement virtuel)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python .\manage.py migrate --fake-initial
python .\manage.py seed_data
python .\manage.py runserver
```

Puis ouvre `http://127.0.0.1:8000/` (ou directement `http://127.0.0.1:8000/login/`).

### Comptes de test

- Enseignant : `prof` / `password123`
- Étudiant : `etudiant` / `password123`
- Jury : `jury` / `password123`

## Arrêter le serveur

Dans le terminal où il tourne : `Ctrl + C`.

