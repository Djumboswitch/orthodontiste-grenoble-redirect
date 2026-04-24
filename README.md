# Redirection orthodontiste-grenoble.fr

Ce repo sert uniquement a rediriger `orthodontiste-grenoble.fr` vers `preve-orthodontiste-grenoble.fr` (domaine principal du site).

## Pourquoi un repo separe ?

GitHub Pages ne supporte qu'un seul domaine personnalise par repo. Comme le site principal utilise deja `preve-orthodontiste-grenoble.fr`, on utilise ce second repo pour gerer le second domaine avec SSL gratuit (Let's Encrypt fourni par GitHub).

## Contenu

- `CNAME` : indique a GitHub Pages de servir ce repo sur `orthodontiste-grenoble.fr`
- `index.html` : page de redirection (meta refresh + JavaScript)
- `404.html` : redirige aussi tous les sous-chemins (ex: `/cabinet.html`)

## Setup GitHub

1. Creer un nouveau repo sur github.com/Djumboswitch (nom : `orthodontiste-grenoble-redirect`)
2. Pousser ce dossier
3. Dans Settings → Pages :
   - Source : `main` branch, `/` root
   - Custom domain : `orthodontiste-grenoble.fr`
   - Cocher **Enforce HTTPS** (apres que le certificat soit emis)

## Setup DNS (OVH)

Dans la zone DNS de `orthodontiste-grenoble.fr`, supprimer les anciens enregistrements de redirection et ajouter :

- `A` @ → `185.199.108.153`
- `A` @ → `185.199.109.153`
- `A` @ → `185.199.110.153`
- `A` @ → `185.199.111.153`
- `CNAME` www → `djumboswitch.github.io.`
