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

> Un seul Formacode par offre VAE — EDOF refuse deux offres VAE avec le même champ sémantique pour le même SIRET (erreur 30077). **Exemples réels en production (INFREP 63)** : `154` (sport, plusieurs BPJEPS/CQP), `440` (action sociale, CAFERUIS...), `434` (santé, CQP Assistant Médical + Secrétaire médico-administratif regroupés dans une seule fiche).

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

> **Mise à jour V15 :** contrairement à ce qui était vrai jusqu'à V13, un montant de frais **non inclus** dans le prix peut désormais être transmis dans le XML via le champ **"Montant des frais additionnels non pris en charge"** (`extra info="frais-anpec"`), avec son détail texte associé (`detail-frais-anpec`). Utile en particulier quand le certificateur ne publie pas de tarif fixe de jury — vous pouvez alors indiquer un texte explicatif plutôt qu'un montant non confirmé.
>
> Si les frais sont **inclus** dans le prix affiché (option "Oui"), leur montant précis n'est toujours pas transmis séparément — seule la mention "Les frais de jury sont inclus dans le prix du parcours" apparaît dans les résultats attendus.

### Autres frais VAE (calculateur interne uniquement)

Ces champs servent au calcul du prix total affiché dans l'éditeur — ils ne génèrent pas de balise XML propre (ils sont intégrés au total `frais-ht`/`frais-ttc`) :

- **Frais de recevabilité** — frais d'instruction du dossier de faisabilité
- **Frais post-jury** — entretien post-jury le cas échéant
- **Formation obligatoire** — actes formatifs complémentaires obligatoires

---

## Prérequis (obligatoire pour toute offre, VAE incluse)

Le champ **"Conditions spécifiques et prérequis ?"** est un choix libre Oui/Non (le CDC exige uniquement qu'une valeur soit renseignée — 0 "Non" est une réponse valide). Pour une VAE à distance, la pratique courante est de répondre "Oui" avec un texte du type :

```
Accès à un ordinateur.
Possibilité d'utiliser un outil de visio-conférence
```

Si vous répondez "Oui", le détail devient obligatoire (le bouton Valider bloque sinon l'export).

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
