# Portfolio — Farouk Sellai

Site portfolio statique (HTML/CSS/JS pur, pas de build nécessaire).

## Mettre en ligne (GitHub + Vercel)

1. **Créer le repo GitHub**
   - Va sur https://github.com/new
   - Nom suggéré : `portfolio` (ou `farouk-portfolio`)
   - Laisse-le vide (pas de README auto), clique "Create repository"

2. **Pousser ces fichiers dans le repo**
   Depuis ce dossier (`portfolio/`), dans un terminal :
   ```bash
   git init
   git add .
   git commit -m "Portfolio initial"
   git branch -M main
   git remote add origin https://github.com/<ton-pseudo>/<nom-du-repo>.git
   git push -u origin main
   ```

3. **Connecter à Vercel**
   - Va sur https://vercel.com et connecte-toi avec ton compte GitHub
   - Clique "Add New... → Project"
   - Sélectionne le repo que tu viens de créer
   - Framework Preset : "Other" (site statique, aucune config nécessaire)
   - Clique "Deploy"

4. **C'est en ligne !**
   Vercel te donne un lien du type `https://ton-repo.vercel.app`.
   À chaque fois que tu fais un `git push` sur `main`, le site se redéploie automatiquement.

   Tu peux aussi brancher un nom de domaine personnalisé plus tard depuis
   l'onglet "Domains" du projet Vercel.

## Modifier le contenu

- `index.html` : texte, sections, projets
- `styles.css` : couleurs, espacements, mise en page
- `script.js` : menu mobile, animations au scroll
- `assets/photo.jpg` : ta photo (remplace-la par une autre du même nom pour la changer)
- `assets/CV_Farouk_Sellai.pdf` : le CV téléchargeable depuis le bouton "CV" du site
