# SYSTÈME — Contenu Instagram

Production de contenu Instagram gamifiée (thème Solo Leveling), en **une seule page HTML**, sans build, sans dépendance, sans serveur.

- **36 quêtes sur 12 semaines** — 3 posts par semaine (Lun · Mer · Ven), scripts complets prêts à tourner
- **Onglet 🎬 Tournage** — une seule quête à l'écran avec son **plan de tournage seconde par seconde**, les 5 phases de montage (hook / preuve / transformation / idée forte / CTA), le script complet et les 4 étapes à cocher
- **Onglet 🎥 B-roll** — la **session de tournage de 90 minutes** : 12 blocs chronométrés (144 plans à cocher), 15 plans de secours à 3 prises, le principe de montage voix off / image, les 5 dossiers de rushs
- **XP / niveaux / rangs** (E → S) : 4 étapes par post (script 15 · prod 25 · montage 25 · publié 35)
- **Bonus** : semaine claire 3/3 (+50 XP), donjon mensuel 12/12 (+100 XP) — trimestre parfait = 4 500 XP = rang S
- **4 piliers de contenu** suivis séparément : Constance, Mental, Processus, Identité (9 posts chacun)
- **Brief par quête** : hook, corps, CTA, hashtags, consignes de tournage — avec **copie de la légende en un clic**
- **Récompenses de niveau éditables** directement dans le tableau de progression

Les deux nouveaux onglets sont **liés dans les deux sens** : chaque bloc B-roll indique les quêtes qu'il alimente, chaque quête indique les blocs B-roll utiles.

## Données

Tout est stocké **localement dans le navigateur** (`localStorage`, clé `sl_content_v1`). Rien n'est envoyé nulle part, il n'y a pas de compte.

- **Sauvegarde / transfert** : onglet *Système* → `Exporter (JSON)` / `Importer (JSON)`.
- Aucune donnée de progression n'est embarquée dans `index.html` : l'app démarre à zéro sur un nouveau navigateur.
- La session B-roll cochée est sauvegardée avec le reste, mais **ne rapporte aucun XP** (le calibrage des 4 500 XP porte sur les 36 quêtes seules).

> ⚠️ **Dépôt public = scripts publics.** Ce ne sont pas des données personnelles, mais c'est **ta stratégie de contenu** : les 36 scripts mot pour mot, le brief de campagne (cible, offre *Force Pause-Déj*, « Phase B : on ne vend pas ») et maintenant ton plan de tournage. N'importe qui peut le lire — ou le recopier. Choix assumé côté Corentin ; l'alternative reste le dépôt privé (Pages exige alors un compte Pro).

## Publier sur GitHub Pages

1. Créer un dépôt et y déposer **le contenu de ce dossier à la racine** (`index.html`, `manifest.webmanifest`, les `.png`, `.nojekyll`).
2. Dans le dépôt : **Settings → Pages**.
3. *Source* : **Deploy from a branch** — branche `main`, dossier `/ (root)`. Enregistrer.
4. Attendre ~1 minute : le site est sur `https://<utilisateur>.github.io/<dépôt>/`.

En ligne de commande, depuis ce dossier :

```
git init
git add .
git commit -m "Contenu Instagram — v8 (tournage + b-roll)"
git branch -M main
git remote add origin https://github.com/<utilisateur>/<depot>.git
git push -u origin main
```

## Installer sur iPhone

1. Ouvrir l'URL GitHub Pages dans **Safari** (obligatoire, pas Chrome).
2. Bouton **Partager** → **Sur l'écran d'accueil**.
3. L'icône apparaît ; l'app s'ouvre en plein écran, sans barre d'adresse.

Sur Android : Chrome → menu → *Installer l'application*.

L'icône est une **caméra orange sur fond sombre**, avec un triangle « play » dans l'objectif — même famille visuelle que les autres applis (dégradé orange, fond `#14100d`), mais immédiatement identifiable à côté d'elles sur l'écran d'accueil. Elle remplace l'ancien losange + play.

> Si tu avais déjà l'ancienne version sur l'écran d'accueil, iOS garde l'icône en cache : **supprime le raccourci et refais-le** pour voir la caméra.

### Sans GitHub Pages

L'appli marche aussi en ouvrant le fichier en local (`file://`) ou via une app type Readle. Deux réserves dans ce cas :

- Les boutons **« Copier »** (légende, plan de tournage, session B-roll) basculent sur une méthode de secours (`execCommand`) car l'API presse-papier moderne exige un contexte sécurisé (`https://`). Ça fonctionne, mais Pages reste plus fiable.
- Pas de raccourci plein écran sur l'écran d'accueil : c'est Safari + une URL `https://` qui débloquent ça.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application entière (HTML + CSS + JS + les 36 scripts + les plans de tournage) |
| `manifest.webmanifest` | Métadonnées PWA (nom, couleurs, icônes, mode plein écran) |
| `icon-180.png` | Icône du raccourci iPhone (`apple-touch-icon`) |
| `icon-192.png` / `icon-512.png` | Icônes PWA (Android / Chrome) |
| `icon-512-maskable.png` | Icône *maskable* Android (avec zone de sécurité) |
| `favicon-32.png` | Icône d'onglet |
| `.nojekyll` | Désactive Jekyll sur GitHub Pages (sert les fichiers tels quels) |

## Personnaliser

Aucune compilation : ouvrir `index.html` dans un éditeur.

- **Couleurs** : variables CSS en haut (`:root { --acc, --bg, ... }`).
- **Les 36 scripts** : tableau `POSTS` — `s` (sujet), `h` (hook), `c` (corps), `cta`, `tags`, `prod` (consignes de tournage), `p` (pilier), `w` (semaine), `d` (0=Lun, 1=Mer, 2=Ven), `f` (`reel` ou `carr`).
- **Les plans de tournage** : objet `FILM`, une entrée par quête — `p` = liste `[ "0–3 s", "ce que tu filmes" ]`, `m` = note de montage. La couleur de phase d'un segment est déduite de son **milieu** (`segPhase`), pas de son début.
- **Les 5 phases de montage** : tableau `PHASES` (hook 0-3 / preuve 3-10 / transformation 10-20 / idée forte 20-27 / CTA 27-30).
- **La session B-roll** : tableau `BROLL` (12 blocs, chacun avec `min`, `g` = groupes de plans, `n` = note, `q` = quêtes alimentées), plus `FALLBACKS` (15 plans de secours), `BROLL_DEMO` et `FOLDERS`.
- **Niveaux / récompenses** : tableau `LEVELS` (ou clic direct sur une récompense dans *Progression*).
- **Piliers** : tableau `PILLARS` — le champ `target` doit rester égal au nombre de posts du pilier (actuellement 9 par pilier = 36).
- **XP** : `STEPS` (15/25/25/35), `XP_WEEK` (50), `XP_MONTH` (100).

> Le calibrage XP est **cohérent de bout en bout** : 36 × 100 + 12 × 50 + 3 × 100 = 4 500 = exactement le seuil du niveau 12 (rang S), et un mois complet = 1 500 = exactement le seuil du niveau 5 (rang C). Si tu modifies `STEPS`, `XP_WEEK` ou `XP_MONTH`, pense à réaligner `LEVELS`.

### Carrousels

Les 36 scripts sont tous des **talking heads** (`f:'reel'`). Le format `carr` (carrousel) existe dans le code et l'UI le gère, mais aucun post ne l'utilise — les compteurs carrousel se masquent tout seuls tant que le compte est à 0. Pour passer un post en carrousel, changer son `f:'reel'` en `f:'carr'` dans `POSTS`.
