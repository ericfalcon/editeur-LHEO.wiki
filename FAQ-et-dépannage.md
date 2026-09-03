# FAQ et dépannage

## Recherche RNCP / VAE

### La recherche de certifications VAE ne fonctionne pas ou est très lente

**Cause 1 (la plus fréquente) :** Aucun Formacode sémantique sélectionné avant de lancer une recherche par mot-clé.  
**Solution :** Choisir un domaine dans "Catégorisation offre VAE" avant de chercher. Sans domaine, la recherche porte sur l'ensemble des ~17 000 certifications RNCP actives et peut échouer (erreur 504/520) — un avertissement orange s'affiche dans ce cas.

**Cause 2 :** Panne temporaire du service de relais (Cloudflare Worker) ou de l'API Koumoul/France Compétences elle-même.  
**Solution :** Réessayer après quelques minutes. Si le problème persiste, vérifier que le message d'erreur affiché mentionne bien la source (Worker, ou "Koumoul indisponible").

### La liste de certifications affiche "0 résultats"

**Cause :** Aucune certification active avec jury VAE pour ce NSF dans France Compétences.

**Solution :** Essayer un Formacode sémantique voisin, ou utiliser le champ de recherche par mot-clé.

---

## Habilitations à former (CSV EDOF)

### Où trouver le fichier CSV des habilitations sur EDOF ?

Sur EDOF : **Tableau de bord → Votre organisme de formation → Habilitations à former → bouton "Exporter les certifications"**

Importez ensuite ce fichier via le bouton "🎓 Importer habilitations EDOF (.csv)" dans la barre latérale de l'éditeur — cela permet de vérifier automatiquement que les codes RNCP/RS saisis correspondent bien à une habilitation active.

---

## Vérification SIRET

### Le SIRET n'est pas reconnu / pas de NDA associé

**Cause :** Le NDA (Numéro de Déclaration d'Activité) n'est pas lié au SIRET dans le référentiel DGEFP, ou il est expiré.

**Solution :** Vérifier sur [Mon Compte Formation - Portail OF](https://of.moncompteformation.gouv.fr) ou auprès de la DREETS.

### Qualiopi non détectée alors que vous êtes certifié

**Cause :** La mention Qualiopi n'est pas encore enregistrée dans le référentiel DGEFP (délai de quelques jours après obtention).

**Solution :** Attendre la mise à jour du référentiel ou contacter votre certificateur Qualiopi.


---

## Export XML

### L'import dans EDOF retourne une erreur 30077

**Cause :** Une autre offre VAE avec ce même Formacode sémantique existe déjà pour votre SIRET.

**Solution :** Chaque SIRET ne peut avoir qu'une seule offre VAE par champ sémantique (un seul Formacode à 3 chiffres).

### L'import dans EDOF retourne une erreur 30013 (adresse)

**Cause :** La "ligne 4" que reconstitue EDOF (numéro de voie + type de voie + libellé) n'est pas cohérente ou complète.

**Solution :** Depuis la v2.7.3, l'éditeur analyse automatiquement l'adresse saisie pour reconstituer ces trois champs, avec repli automatique sur une ligne 5 si l'adresse ne peut pas être décomposée avec confiance (adresse sans numéro en tête, type de voie non reconnu...). Réexportez avec la dernière version de l'outil.

> ✅ Ce correctif a été confirmé par un import réel réussi sur EDOF (statut OK sur formation/action/session).

### L'import dans EDOF retourne une erreur d'encodage

**Cause :** Le fichier n'est pas en ISO-8859-1 (si modifié manuellement avec un éditeur tiers).

**Solution :** Toujours utiliser le bouton "Exporter tout" de l'outil — l'encodage ISO-8859-1 est garanti.

---

## Sauvegarde et données

### Mes fiches ont disparu après une mise à jour du navigateur

**Cause :** Les fiches sont sauvegardées dans le localStorage du navigateur, qui peut être vidé.

**Solution :** Utiliser régulièrement **"Sauvegarder fiches"** pour exporter un fichier de sauvegarde JSON local.  
Restaurer via **"Restaurer fiches"**.
