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

## Certifications RNCP visées

Les codes RNCP ne sont **pas saisis dans la section "Certification et codes"** de la fiche.  
Ils sont renseignés dans la section **Résultats attendus**, via la liste de certifications RNCP de l'accompagnement.

**Ce champ n'apparaît pas dans le PDF dans la section "Certification et codes" — il est uniquement visible dans les Résultats attendus.**

### Recherche de certifications RNCP

La liste des certifications éligibles s'affiche automatiquement à l'ouverture et au changement de Formacode.

**Filtres appliqués :**
- `SI_JURY_VAE = true` (passage devant un jury VAE prévu)
- `ACTIF = true` (certification en cours de validité)
- `CODES_NSF` correspondant aux NSF sélectionnés

**Source :** API France Compétences via [Koumoul open data](https://opendata.koumoul.com)

Cliquer sur une certification pour l'ajouter à la liste — sélection multiple possible.

---

## Frais de jury / d'examen

Trois options dans le champ "Prix inclut les frais d'examen / frais de jury" :

| Option | Signification | XML |
|--------|---------------|-----|
| **Oui** | L'OF paye les frais au certificateur → saisir le montant TTC | `frais-certif-inclus-frais-anpec = 1` |
| **Non** | Frais à charge du candidat, payés directement | `frais-certif-inclus-frais-anpec = 0` |
| **Aucuns frais attendus** | Le certificateur ne demande pas de frais | `frais-certif-inclus-frais-anpec = 0` |

> **Important :** Le montant des frais de jury n'est **pas transmis dans le XML** (non prévu dans la spec EDOF V14). Il est utilisé uniquement dans le calculateur de prix interne et apparaît dans la section **Résultats attendus** du PDF sous la forme "Les frais de jury sont inclus dans le prix du parcours."

### Autres frais VAE (calculateur interne uniquement)

Ces champs servent au calcul du prix total affiché dans l'éditeur — ils ne génèrent pas de balise XML :

- **Frais de recevabilité** — frais d'instruction du dossier de faisabilité
- **Frais post-jury** — entretien post-jury le cas échéant
- **Formation obligatoire** — actes formatifs complémentaires obligatoires

---

## Calcul des frais pédagogiques

```
Montant HT = (prix horaire HT × heures en centre) + frais d'examen
Montant TTC = Montant HT × (1 + TVA%)
```

> Pour les accompagnements VAE, la TVA est généralement à 0% (exonéré).

---

## Résultats attendus (PDF et XML)

Générés automatiquement depuis la liste des certifications RNCP sélectionnées.

**Format dans le PDF et le XML :**
```
Passage devant un jury pour les certifications :
- RNCP38565 - Accompagnant éducatif petite enfance
- RNCP39643 - Moniteur éducateur
...
Les frais de jury sont inclus dans le prix du parcours.
```

Chaque certification est affichée sur une ligne distincte.
