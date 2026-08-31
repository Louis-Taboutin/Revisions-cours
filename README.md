# 📚 Révisions Maths & Physique — Collège au Lycée

Site de révision complet : 7 niveaux, 80+ chapitres, 700+ exercices corrigés, 100+ démonstrations.

## 🚀 Déploiement automatique sur Vercel (2 minutes)

### Méthode 1 — GitHub + Vercel (recommandé)

1. **Créer le repo GitHub** :
   - Aller sur [github.com/new](https://github.com/new)
   - Nom : `revisions-maths` (ou ce que tu veux)
   - Public ou Private
   - **Ne PAS** cocher "Add README" (on a déjà le nôtre)
   - Cliquer "Create repository"

2. **Uploader les fichiers** :
   - Sur la page du repo vide, cliquer **"uploading an existing file"**
   - Glisser-déposer **TOUS les fichiers** du zip (pas le dossier, les fichiers dedans)
   - La structure doit être :
     ```
     public/
       index.html
       6eme.html
       5eme.html
       4eme.html
       3eme.html
       2nde.html
       1ere.html
       terminale.html
       physique-chimie-1ere.html
     vercel.json
     package.json
     .gitignore
     README.md
     ```
   - Cliquer "Commit changes"

3. **Connecter à Vercel** :
   - Aller sur [vercel.com](https://vercel.com) (se connecter avec GitHub)
   - Cliquer **"Add New Project"**
   - Sélectionner le repo `revisions-maths`
   - Vercel détecte automatiquement la config → cliquer **"Deploy"**
   - ✅ C'est en ligne ! URL type : `revisions-maths.vercel.app`

4. **Mises à jour automatiques** :
   - Chaque `git push` ou upload sur GitHub → Vercel redéploie automatiquement en ~10 secondes.

### Méthode 2 — Vercel CLI (terminal)

```bash
npm i -g vercel
cd revisions-maths
vercel --prod
```

## 📁 Structure

```
public/            ← Tous les fichiers HTML (servis directement)
  index.html       ← Hub central avec navigation
  6eme.html        ← Maths 6ème complet
  5eme.html        ← Maths 5ème complet
  4eme.html        ← Maths 4ème complet
  3eme.html        ← Maths 3ème + Brevet Blanc
  2nde.html        ← Maths Seconde + Récap collège
  1ere.html        ← Maths Première + 4 Bac Blancs
  terminale.html   ← Maths Terminale + Maths Expertes + 4 Bac Blancs
  physique-chimie-1ere.html ← Physique-Chimie Première
vercel.json        ← Config Vercel (zero-build, sert /public)
package.json       ← Métadonnées du projet
```

## 📊 Contenu

| Niveau | Chapitres | Exercices | Démos | Extras |
|--------|-----------|-----------|-------|--------|
| 6ème | 12 | 64 | 8 | Scratch |
| 5ème | 11 | 66 | 12 | Scratch |
| 4ème | 12 | 83 | 13 | Scratch/Python |
| 3ème | 12 | 83 | 15 | Python + Brevet Blanc |
| Seconde | 15 | 113 | 32 | Python + Récap collège |
| Première | 10 | 81 | 26 | Python + 4 Bac Blancs |
| Terminale | 19+3 ME | 132 | 23+8 | Python + Maths Expertes + 4 Bac Blancs |
| Physique-Chimie 1ère | 32 | 89 | 35 formules | — |

**Total : ~700 exercices, 100+ démonstrations, 8 examens blancs**
