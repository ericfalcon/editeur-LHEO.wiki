# Éditeur LHEO / EDOF — Documentation

**Version 2.4.45** · Compatible EDOF 2026 · Format LHEO V14

> Outil standalone HTML pour créer et gérer des fiches de formation au format XML LHEO compatibles avec Mon Compte Formation (EDOF V14).

🔗 [Application en ligne](https://ericfalcon.github.io/editeur-LHEO/editeur-lheo-edof.html) · [Code source](https://github.com/ericfalcon/editeur-LHEO)

---

## Pages de documentation

| Page | Description |
|------|-------------|
| [[Guide de démarrage rapide]] | Installation, déblocage Windows, premier lancement |
| [[Types d'offres]] | Formation certifiante, VAE, bilan, permis |
| [[VAE - Validation des Acquis de l'Expérience]] | Formacode, NSF, recherche RNCP, frais jury |
| [[Bilan de compétences]] | Règles légales, 3 phases, durée max 24h |
| [[Format XML et export EDOF]] | Structure LHEO, encodage, import EDOF |
| [[FAQ et dépannage]] | SIRET, recherche RNCP, erreurs courantes |

---

## Types d'offres supportés

| Type | Code CPF | Certifiante |
|------|----------|-------------|
| Formation certifiante (RNCP/RS) | selon certification | Oui |
| Accompagnement VAE | CPF200 | Oui |
| Bilan de compétences | CPF202 | Non |
| Permis de conduire | CPF206+ | Non |

---

## Historique des versions

| Version | Commit | Changements principaux |
|---------|--------|------------------------|
| 2.4.45 | `11688d33` | PDF : marges 10mm, logo non coupé, page vide supprimée (fiche et catalogue), résultats attendus VAE avec liste RNCP par ligne, suppression balise `frais-jury` non conforme spec V14 |
| 2.4.0 | — | Version initiale documentée |

---

*Données de référence : [France Compétences](https://www.francecompetences.fr/) · [Centre Inffo Formacode V14](https://www.centre-inffo.fr/) · [data.gouv.fr](https://www.data.gouv.fr/)*
