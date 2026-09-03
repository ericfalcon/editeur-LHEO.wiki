# Éditeur LHEO / EDOF — Documentation

**Version 2.7.3** · Compatible EDOF 2026 · Format LHEO V15 (09/07/2026)

> Outil standalone HTML pour créer et gérer des fiches de formation au format XML LHEO compatibles avec Mon Compte Formation (EDOF V15).

🔗 [Application en ligne](https://ericfalcon.github.io/editeur-LHEO/editeur-lheo-edof.html) · [📖 Mode d'emploi intégré](https://ericfalcon.github.io/editeur-LHEO/guide.html) · [Code source](https://github.com/ericfalcon/editeur-LHEO)

---

## Pages de documentation

| Page | Description |
|------|-------------|
| [[Guide de démarrage rapide]] | Utilisation en ligne, aucune installation requise |
| [[Types d'offres]] | Formation certifiante, VAE, bilan, permis |
| [[VAE - Validation des Acquis de l'Expérience]] | Formacode, NSF, recherche RNCP, frais jury |
| [[Bilan de compétences]] | Règles légales, 3 phases, durée max 24h |
| [[Format XML et export EDOF]] | Structure LHEO, encodage, import EDOF |
| [[FAQ et dépannage]] | SIRET, recherche RNCP, erreurs courantes |

> Un **mode d'emploi complet, orienté utilisateur** (plutôt que technique) est aussi directement accessible depuis l'éditeur via le bouton "📖 Mode d'emploi" — voir [guide.html](https://ericfalcon.github.io/editeur-LHEO/guide.html).

---

## Types d'offres supportés

| Type | Code CPF | Certifiante |
|------|----------|-------------|
| Formation certifiante (RNCP/RS) | selon certification | Oui |
| Accompagnement VAE | CPF200 | Oui |
| Bilan de compétences | CPF202 | Non |
| Permis de conduire (13 catégories) | CPF206 à CPF222 | Non |

---

## Historique des versions

| Version | Changements principaux |
|---------|------------------------|
| **2.7.3** | **Premiers imports réels validés OK par EDOF.** Correction de l'erreur bloquante 30013 (adresse) via un analyseur d'adresse (numéro-voie/code-nature-voie/libellé-voie). Conformité au CDC EDOF V15 (09/07/2026) validée directement avec le XSD officiel : balise `blocs-competences` (pluriel `extras`), `nom`/`prenom` obligatoires dans les coordonnées. Ajout des champs "frais additionnels non pris en charge" (montant + détails). Prérequis toujours en choix libre Oui/Non (conforme CDC : seule la présence de la réponse est obligatoire, pas la valeur). Recalcul systématique de la durée totale et resynchronisation du bouton Valider. Mode d'emploi utilisateur intégré (`guide.html`). |
| 2.6.0–2.7.2 | Encodage ISO-8859-1 réel (export et import), ordre des balises dans `extras info="action"` conforme au XSD, référentiel permis complet (13 catégories), SIRET dans la personnalisation PDF, sécurisation XSS/CSV |
| 2.5.0 | **Suppression de la dépendance à Python** : remplacée par un relais Cloudflare Worker permanent (recherche RNCP, blocs de compétences, recherche VAE). Retrait de `lancer-editeur.py`/`.bat`. Correction de bugs critiques d'export XML (`domaine-formation`, `certifiante`, `individuelle-collective` — balises obsolètes depuis 2019, absentes du XSD, faisaient échouer l'import), de référentiels erronés (`parcours-de-formation`, `modalites-enseignement`, GFE) |
| 2.4.45 | PDF : marges 10mm, logo non coupé, résultats attendus VAE avec liste RNCP par ligne |
| 2.4.0 | Version initiale documentée |

---

*Données de référence : [France Compétences](https://www.francecompetences.fr/) · [Centre Inffo Formacode V14](https://www.centre-inffo.fr/) · [data.gouv.fr](https://www.data.gouv.fr/)*
