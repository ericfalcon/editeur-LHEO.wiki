# Guide de démarrage rapide

> 💡 Un mode d'emploi complet et illustré est aussi directement accessible depuis l'éditeur (bouton "📖 Mode d'emploi") — voir [guide.html](https://ericfalcon.github.io/editeur-LHEO/guide.html). Cette page wiki reste la référence technique détaillée.

## Utilisation — aucune installation requise

Ouvrir directement : https://ericfalcon.github.io/editeur-LHEO/editeur-lheo-edof.html

C'est tout. La vérification SIRET, la recherche RNCP/RS et la recherche de certifications VAE fonctionnent directement, sans rien installer — l'outil s'appuie sur un relais Cloudflare Worker permanent pour contourner les restrictions CORS des API publiques (France Compétences, Koumoul).

Vous pouvez aussi télécharger `editeur-lheo-edof.html` et l'ouvrir en local en double-cliquant dessus (`file://...`) : toutes les fonctionnalités restent disponibles de la même façon, tant que vous avez une connexion Internet.

> ℹ️ Avant la version 2.5, l'outil nécessitait un serveur Python local (`lancer-editeur.py`) pour ces fonctionnalités. Ce n'est plus le cas depuis juillet 2026.

---

## Créer votre première fiche

1. Cliquer **+ Nouvelle fiche**
2. Renseigner le **SIRET** de votre organisme (vérification automatique NDA/Qualiopi)
3. Choisir le **type d'offre** : formation certifiante, VAE, bilan de compétences, permis
4. Remplir les sections **Certification**, **Description**, **Actions**, **Sessions**
5. Cliquer **Exporter tout** pour générer le fichier XML prêt à importer dans EDOF

---

## Recherche de certifications VAE

Pour la recherche par mot-clé (bouton "🔍 Rechercher certifications" dans l'écran VAE), sélectionnez d'abord un **Formacode / domaine d'activité**. Sans domaine sélectionné, la recherche porte sur l'ensemble des ~17 000 certifications RNCP actives, ce qui peut être lent ou échouer (timeout) — un avertissement s'affiche dans ce cas.

---

## Mise à jour

Pour mettre à jour l'outil, il suffit de remplacer `editeur-lheo-edof.html` par la nouvelle version (ou de recharger la page en ligne).
