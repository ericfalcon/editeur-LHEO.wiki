# Guide de démarrage rapide

## Option 1 — En ligne (sans installation)

Ouvrir directement : https://ericfalcon.github.io/editeur-LHEO/editeur-lheo-edof.html

> ⚠️ La vérification SIRET et la recherche RNCP nécessitent le serveur proxy local (Option 2).

---

## Option 2 — En local avec le serveur proxy (recommandé)

**Prérequis** : Python 3.8+ installé sur votre machine

### Étape 1 — Télécharger les fichiers

Télécharger depuis la [page GitHub](https://github.com/ericfalcon/editeur-LHEO) :
- `editeur-lheo-edof.html`
- `lancer-editeur.py`
- `lancer-editeur.bat`

### Étape 2 — Débloquer les fichiers (Windows — **obligatoire**)

> Windows bloque par sécurité les fichiers téléchargés depuis Internet.  
> **Sans cette étape, le `.bat` peut refuser de s'exécuter.**

Pour **chacun** des 3 fichiers (`editeur-lheo-edof.html`, `lancer-editeur.py`, `lancer-editeur.bat`) :

1. **Clic droit** sur le fichier → **Propriétés**
2. En bas de l'onglet **Général**, cocher **"Débloquer"**
3. Cliquer **OK**

Ou en une seule commande **PowerShell** (depuis le dossier contenant les fichiers) :

```powershell
Get-ChildItem . | Unblock-File
```

### Étape 3 — Lancer l'outil

Double-cliquer sur **`lancer-editeur.bat`**

Le serveur démarre et le navigateur s'ouvre automatiquement sur `http://localhost:8765`.

> Si le navigateur ne s'ouvre pas, entrer manuellement dans la barre d'adresse :  
> `http://localhost:8765/editeur-lheo-edof.html`

---

## Créer votre première fiche

1. Cliquer **+ Nouvelle fiche**
2. Renseigner le **SIRET** de votre organisme (vérification automatique NDA/Qualiopi)
3. Choisir le **type d'offre** : formation certifiante, VAE, bilan de compétences, permis
4. Remplir les sections **Certification**, **Description**, **Actions**, **Sessions**
5. Cliquer **Exporter tout** pour générer le fichier XML prêt à importer dans EDOF

---

## Mise à jour

Pour mettre à jour l'outil, il suffit de remplacer `editeur-lheo-edof.html` par la nouvelle version.  
Le serveur Python (`lancer-editeur.py`) ne nécessite généralement pas de mise à jour.

> Penser à débloquer le nouveau fichier `.html` téléchargé.
