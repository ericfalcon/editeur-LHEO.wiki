# Format XML et export EDOF

## Caractéristiques du fichier

| Paramètre | Valeur |
|-----------|--------|
| Schéma | LHEO 2.3.3 |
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
      <intitule-formation>...</intitule-formation>
      <objectif-formation>...</objectif-formation>
      <resultats-attendus>...</resultats-attendus>
      <contenu-formation>...</contenu-formation>
      <parcours-de-formation>6</parcours-de-formation>
      <objectif-general-formation>6</objectif-general-formation>
      <certification>
        <code-RNCP>RNCP12345</code-RNCP>
      </certification>
      <action numero="...">
        ...
        <session numero="...">
          ...
        </session>
      </action>
      <organisme-formation-responsable>
        <SIRET-organisme-formation><SIRET>...</SIRET></SIRET-organisme-formation>
      </organisme-formation-responsable>
    </formation>
  </offres>
</lheo>
```

---

## Export

1. Remplir toutes les sections obligatoires (marquées ✱)
2. Cliquer **Exporter tout** dans la barre latérale gauche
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
