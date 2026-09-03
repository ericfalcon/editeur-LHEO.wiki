# Types d'offres

L'outil supporte les 4 types d'offres éligibles au CPF sur Mon Compte Formation (art. L6323-6 du Code du travail).

## Formation certifiante

Code certification : **RNCP** ou **RS** (Répertoire Spécifique)

- Recherche automatique de la fiche RNCP/RS via l'API France Compétences
- Import des blocs de compétences
- Vérification de l'habilitation à former (Qualiopi Actions de formation)
- Calcul automatique : Montant HT = (prix horaire HT × heures centre) + frais examen

## Accompagnement VAE (CPF200)

Voir [[VAE - Validation des Acquis de l'Expérience]]

**Points clés :**
- Catégorisation obligatoire par Formacode sémantique V14
- Codes NSF pré-remplis automatiquement, modifiables
- Recherche RNCP éligibles VAE intégrée (API France Compétences)
- Qualiopi mention **VAE** obligatoire

## Bilan de compétences (CPF202)

Voir [[Bilan de compétences]]

**Points clés :**
- Non certifiant
- Durée maximum légale : 24 heures
- 3 phases obligatoires (préliminaire, investigation, conclusion)
- Qualiopi mention **Bilan de compétences** obligatoire

## Permis de conduire

Codes CPF selon la catégorie (13 catégories officielles) :

| Code CPF | Catégorie |
|----------|-----------|
| CPF219 | Permis A1 (moto légère) |
| CPF220 | Permis A2 (moto intermédiaire) |
| CPF206 | Permis B (voiture, inclut B78 boîte auto) |
| CPF221 | Permis B1 (quadricycle lourd) |
| CPF222 | Permis BE (voiture + remorque) |
| CPF210 | Permis C (poids lourd) |
| CPF211 | Permis C1 (poids lourd léger) |
| CPF212 | Permis C1E (C1 + remorque) |
| CPF213 | Permis CE (C + remorque) |
| CPF214 | Permis D (bus) |
| CPF215 | Permis D1 (minibus) |
| CPF216 | Permis D1E (D1 + remorque) |
| CPF217 | Permis DE (D + remorque) |

> Le numéro d'agrément préfectoral de l'auto-école doit être mentionné dans le champ Objectif pédagogique.
