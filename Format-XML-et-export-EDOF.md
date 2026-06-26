# Format XML et export EDOF

## Caractéristiques du fichier

| Paramètre | Valeur |
|-----------|--------|
| Schéma | LHEO V14 |
| Namespace | `https://www.of.moncompteformation.gouv.fr` |
| Encodage | **ISO-8859-1** (obligatoire pour EDOF) |
| XSD | `lheo_import_fichier_xml_optimise_v5r2.xsd` |

---

## Structure générale

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<lheo xmlns="https://www.of.moncompteformation.gouv.fr">
  <offres>
    <formation numero="..." datecrea="AAAAMMJJ" datemaj="AAAAMMJJ">
      <domaine-formation>
        <code-NSF>332</code-NSF>
        <code-ROME>K1101</code-ROME>
      </domaine-formation>
      <certifiante>O</certifiante>
      <intitule-formation>...</intitule-formation>
      <objectif-formation>...</objectif-formation>
      <resultats-attendus>...</resultats-attendus>
      <contenu-formation>...</contenu-formation>
      <parcours-de-formation>5</parcours-de-formation>
      <objectif-general-formation>6</objectif-general-formation>
      <certification>
        <code-RNCP>RNCP12345</code-RNCP>
      </certification>
      <action numero="...">
        <modalites-entrees-sorties>0</modalites-entrees-sorties>
        ...
        <session numero="...">
          ...
        </session>
        <acces-handicapes>...</acces-handicapes>
        <extras info="action">
          <extras info="frais-pedagogiques">
            <extra info="taux-tva">0.0</extra>
            <extra info="frais-ht">1500.00</extra>
            <extra info="frais-ttc">1500.00</extra>
          </extras>
          <extra info="frais-certif-inclus-frais-anpec">1</extra>
        </extras>
      </action>
      <organisme-formation-responsable>
        <SIRET-organisme-formation><SIRET>...</SIRET></SIRET-organisme-formation>
      </organisme-formation-responsable>
      <extras info="formation">
        <extra info="resume-contenu">...</extra>
        <!-- Pour VAE uniquement : -->
        <extra info="categorisation-offre">440</extra>
      </extras>
    </formation>
  </offres>
</lheo>
```

---

## Champs extras EDOF V14 — référence

### extras info="action"

| Balise | Type | Obligatoire | Description |
|--------|------|-------------|-------------|
| `frais-pedagogiques/taux-tva` | Décimal | Oui | Taux TVA (ex: `0.0`) |
| `frais-pedagogiques/frais-ht` | Décimal | Oui | Montant HT |
| `frais-pedagogiques/frais-ttc` | Décimal | Oui | Montant TTC |
| `frais-certif-inclus-frais-anpec` | Num (0/1) | Non | Frais certification inclus |
| `existence-prerequis` | Num (0/1) | Non | Conditions spécifiques |
| `modalites-handicap` | Texte | Non | Pédagogie adaptée handicap |
| `code-gfe` | Texte | Non | Groupe Formation Emploi |
| `duree-apprentissage` | Num | Non | Durée totale heures |
| `codes-modalites-admission` | Liste | Non | Codes admission |
| `codes-rythme-formation` | Liste | Non | Codes rythme |

> **Note :** Le montant des frais de jury n'a pas de balise dédiée dans la spec V14. Il n'est pas transmissible par XML — seul `frais-certif-inclus-frais-anpec` (0 ou 1) l'est.

### extras info="formation"

| Balise | Type | Obligatoire | Description |
|--------|------|-------------|-------------|
| `resume-contenu` | Texte (255) | Oui | Points forts / résumé |
| `categorisation-offre` | Texte (3) | **Oui pour CPF200** | Formacode sémantique VAE |

---

## Export

1. Remplir toutes les sections obligatoires (marquées ✱)
2. Cliquer **Exporter** (fiche courante) ou **Exporter tout** (catalogue)
3. Le fichier XML est téléchargé, prêt à importer dans EDOF

---

## Import dans EDOF

Sur Mon Compte Formation → votre espace OF :
1. Aller dans **Catalogue** → **Importer un catalogue**
2. Sélectionner le fichier XML généré
3. Valider — les erreurs éventuelles sont listées avec leur code

---

## Codes d'erreurs EDOF fréquents

| Code | Message | Solution |
|------|---------|----------|
| 20005 | Certification inexistante | Vérifier le code RNCP/RS |
| 20090 | Certification non éligible CPF | Certification expirée ou non active |
| 20091 | Non habilité à former | Contacter le certificateur |
| 30019 | Frais pédagogiques obligatoires | Renseigner HT et TTC |
| 30046 | Qualiopi insuffisante | Vérifier la mention Qualiopi |
| 30075 | Catégorisation VAE inattendue | Catégorisation réservée au CPF200 |
| 30077 | Catégorisation VAE déjà utilisée | Un seul Formacode par SIRET |
| 30078 | Catégorisation VAE manquante | Obligatoire pour CPF200 |
