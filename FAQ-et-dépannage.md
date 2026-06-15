# FAQ et dépannage

## Installation

### Le `.bat` ne s'ouvre pas ou se ferme immédiatement

**Cause :** Le fichier est bloqué par Windows (téléchargé depuis Internet).

**Solution :** Clic droit → Propriétés → cocher **"Débloquer"** → OK.  
Faire de même pour `lancer-editeur.py` et `editeur-lheo-edof.html`.

### "Python n'est pas reconnu comme commande interne"

**Cause :** Python n'est pas installé ou pas dans le PATH.

**Solution :** Télécharger Python depuis [python.org](https://www.python.org/downloads/).  
Lors de l'installation, cocher **"Add Python to PATH"**.

---

## Vérification SIRET

### Le SIRET n'est pas reconnu / pas de NDA associé

**Cause :** Le NDA (Numéro de Déclaration d'Activité) n'est pas lié au SIRET dans le référentiel DGEFP, ou il est expiré.

**Solution :** Vérifier sur [Mon Compte Formation - Portail OF](https://of.moncompteformation.gouv.fr) ou auprès de la DREETS.

### Qualiopi non détectée alors que vous êtes certifié

**Cause :** La mention Qualiopi n'est pas encore enregistrée dans le référentiel DGEFP (délai de quelques jours après obtention).

**Solution :** Attendre la mise à jour du référentiel ou contacter votre certificateur Qualiopi.

---

## Recherche RNCP

### La recherche de certifications VAE ne fonctionne pas

**Cause 1 :** Le serveur proxy local n'est pas démarré.  
**Solution :** Lancer `lancer-editeur.bat` et utiliser `http://localhost:8765`.

**Cause 2 :** Aucun Formacode sémantique sélectionné.  
**Solution :** Choisir un domaine dans "Catégorisation offre VAE".

### La liste de certifications affiche "0 résultats"

**Cause :** Aucune certification active avec jury VAE pour ce NSF dans France Compétences.

**Solution :** Essayer un Formacode sémantique voisin, ou utiliser le champ de recherche par mot-clé.

---

## Export XML

### L'import dans EDOF retourne une erreur 30077

**Cause :** Une autre offre VAE avec ce même Formacode sémantique existe déjà pour votre SIRET.

**Solution :** Chaque SIRET ne peut avoir qu'une seule offre VAE par champ sémantique (un seul Formacode à 3 chiffres).

### L'import dans EDOF retourne une erreur d'encodage

**Cause :** Le fichier n'est pas en ISO-8859-1 (si modifié manuellement avec un éditeur tiers).

**Solution :** Toujours utiliser le bouton "Exporter tout" de l'outil — l'encodage ISO-8859-1 est garanti.

---

## Sauvegarde et données

### Mes fiches ont disparu après une mise à jour du navigateur

**Cause :** Les fiches sont sauvegardées dans le localStorage du navigateur, qui peut être vidé.

**Solution :** Utiliser régulièrement **"Sauvegarder fiches"** pour exporter un fichier de sauvegarde JSON local.  
Restaurer via **"Restaurer fiches"**.
