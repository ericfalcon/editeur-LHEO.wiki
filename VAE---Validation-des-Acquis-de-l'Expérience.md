# VAE — Validation des Acquis de l'Expérience

## Spécificités EDOF

| Champ | Valeur |
|-------|--------|
| Code CPF | CPF200 (fixe) |
| Certifiante | Oui |
| Objectif général | 6 — Certification |
| Catégorisation | Formacode sémantique V14 (obligatoire) |

---

## Formacode sémantique (3 chiffres)

Le champ sémantique définit le **domaine** de l'accompagnement VAE.  
Il est sélectionné dans la liste des **65 champs officiels** Centre Inffo V14.

**Exemples :**
- `154` — Activité physique et sportive → NSF 411 + 335
- `440` — Action sociale → NSF 332 + 335 + 330
- `430` — Médecine → NSF 331
- `445` — Ingénierie formation → NSF 333

> Un seul Formacode par offre VAE — EDOF refuse deux offres VAE avec le même champ sémantique pour le même SIRET (erreur 30077).

---

## Codes NSF — pré-remplissage automatique

Dès la sélection du Formacode, les codes NSF correspondants sont **automatiquement ajoutés** (jusqu'à 3).

Vous pouvez ensuite :
- **Supprimer** un tag NSF en cliquant le ✕ → la liste de certifications et le filtre ROME se mettent à jour
- **Ajouter** un NSF en cliquant sur une ligne dans la liste filtrée

---

## Recherche de certifications RNCP

La liste des certifications éligibles s'affiche automatiquement à l'ouverture et au changement de Formacode.

**Filtres appliqués :**
- `SI_JURY_VAE = true` (passage devant un jury VAE prévu)
- `ACTIF = true` (certification en cours de validité)
- `CODES_NSF` correspondant aux NSF sélectionnés

**Source :** API France Compétences via [Koumoul open data](https://opendata.koumoul.com)

Cliquer sur une certification pour l'ajouter à la liste "Certifications RNCP visées" — sans fermer la liste (sélection multiple).

---

## Frais de jury / d'examen

Trois options dans le champ "Prix inclut les frais d'examen / frais de jury" :

| Option | Signification | XML |
|--------|---------------|-----|
| **Oui** | L'OF paye les frais au certificateur → saisir le montant TTC | `frais-certif-inclus = 1` |
| **Non** | Frais à charge du candidat, payés directement | `frais-certif-inclus = 0` |
| **Aucuns frais attendus** | Le certificateur ne demande pas de frais | `frais-certif-inclus = 0` |

---

## Calcul des frais pédagogiques

```
Montant HT = (prix horaire HT × heures en centre) + frais d'examen
Montant TTC = Montant HT × (1 + TVA%)
```

> Pour les accompagnements VAE, la TVA est généralement à 0% (exonéré).

---

## Résultats attendus

Générés automatiquement selon les certifications RNCP sélectionnées.  
Le texte mentionne les certifications visées et les modalités de passage devant le jury.
