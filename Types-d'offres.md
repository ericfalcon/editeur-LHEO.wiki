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

Codes CPF selon la catégorie :

| Code CPF | Catégorie |
|----------|-----------|
| CPF206 | Permis B (voiture) |
| CPF219 | Permis A1 (moto légère) |
| CPF220 | Permis A2 (moto intermédiaire) |
| CPF210 | Permis C (poids lourd) |
| CPF211 | Permis C1 |
| CPF214 | Permis D (bus) |
| CPF213 | Permis CE |
| CPF222 | Permis BE |
