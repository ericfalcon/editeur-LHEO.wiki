# Format XML et export EDOF

## Caractéristiques du fichier

| Paramètre | Valeur |
|-----------|--------|
| Schéma | LHEO — CDC EDOF V15 (09/07/2026) |
| Namespace | `https://www.of.moncompteformation.gouv.fr` |
| Encodage | **ISO-8859-1 réel** (déclaré *et* effectif — voir avertissement ci-dessous) |
| XSD | `lheo_import_fichier_xml_optimise_v5r2.xsd` |

> ⚠️ **Piège classique** : déclarer `encoding="ISO-8859-1"` dans le prologue ne suffit pas — si les octets réels du fichier sont en UTF-8 (cas de nombreux éditeurs de texte ou d'anciens exports), EDOF corrompt tous les caractères accentués à l'import. L'éditeur encode désormais réellement en Latin-1 (fonction `toLatin1Bytes`), avec translittération des caractères hors-répertoire (guillemets typographiques, œ, tirets longs...).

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
      <parcours-de-formation>2</parcours-de-formation>
      <objectif-general-formation>6</objectif-general-formation>
      <certification>
        <code-RNCP>RNCP12345</code-RNCP>
      </certification>
      <action numero="...">
        <niveau-entree-obligatoire>0</niveau-entree-obligatoire>
        <modalites-enseignement>1</modalites-enseignement>
        <lieu-de-formation>...</lieu-de-formation>
        <modalites-entrees-sorties>0</modalites-entrees-sorties>
        <session numero="...">
          ...
        </session>
        <acces-handicapes>...</acces-handicapes>
        <langue-formation>FR</langue-formation>
        <nombre-heures-centre>...</nombre-heures-centre>
        <extras info="action">
          <extra info="contact-information">...</extra>
          <extras info="codes-modalites-admission">...</extras>
          <extra info="code-gfe">18</extra>
          <extras info="codes-rythme-formation">...</extras>
          <extra info="frais-anpec">150.00</extra>
          <extra info="frais-certif-inclus-frais-anpec">0</extra>
          <extra info="detail-frais-anpec">Frais de jury à régler directement au certificateur.</extra>
          <extras info="frais-pedagogiques">
            <extra info="taux-tva">0.0</extra>
            <extra info="frais-ht">1500.00</extra>
            <extra info="frais-ttc">1500.00</extra>
          </extras>
          <extra info="existence-prerequis">1</extra>
        </extras>
      </action>
      <organisme-formation-responsable>
        <SIRET-organisme-formation><SIRET>...</SIRET></SIRET-organisme-formation>
      </organisme-formation-responsable>
      <extras info="formation">
        <extra info="resume-contenu">...</extra>
        <!-- Pour VAE uniquement : -->
        <extra info="categorisation-offre">440</extra>
        <!-- Uniquement si certification RNCP : -->
        <extras info="blocs-competences">
          <extra info="code-bloc">RNCP12345BC01</extra>
        </extras>
      </extras>
    </formation>
  </offres>
</lheo>
```

> ⚠️ **Balises obsolètes à ne jamais régénérer** : `<domaine-formation>`, `<certifiante>`, `<individuelle-collective>` — supprimées du schéma depuis la version 1.5 (22/08/2019) du CDC. Si vous voyez ces balises dans un ancien fichier, elles doivent être retirées avant réimport, sinon rejet XSD immédiat.
>
> ⚠️ **`<extras info="blocs-competences">` prend un "s"** (conteneur pluriel), contrairement à ce que suggère son unique enfant `<extra info="code-bloc">`. Erreur de frappe historique du CDC officiel lui-même, corrigée dans la version V15 (09/07/2026).

---

## L'adresse et la "ligne 4" (erreur EDOF 30013)

EDOF reconstitue une 4ᵉ ligne d'adresse à partir de trois champs distincts, qui doivent être cohérents entre eux :

```xml
<adresse numero="1">
  <ligne>13 Rue Edith Piaf</ligne>
  <codepostal>63100</codepostal>
  <ville>CLERMONT-FERRAND</ville>
  <extras info="adresse">
    <extra info="numero-voie">13</extra>
    <extra info="code-nature-voie">RUE</extra>
    <extra info="libelle-voie">Edith Piaf</extra>
    <extra info="conformite-reglementaire">1</extra>
  </extras>
</adresse>
```

Si `numero-voie`, `code-nature-voie` et `libelle-voie` ne sont pas **tous les trois** renseignés de façon cohérente, EDOF rejette l'adresse avec l'erreur **30013** ("La quatrième ligne... ou la cinquième ligne est obligatoire sur une adresse en France"). L'éditeur analyse désormais automatiquement l'adresse saisie en texte libre pour en extraire ces trois éléments, avec une table de correspondance couvrant les types de voie courants (rue, avenue, boulevard, chemin, impasse, allée, place, route...). Si l'adresse ne peut pas être décomposée avec confiance, l'éditeur bascule automatiquement sur `<extra info="ligne5-adresse">` en secours plutôt que de générer une reconstitution fausse.

---

## Champs extras EDOF V15 — référence

### extras info="action"

| Balise | Type | Obligatoire | Description |
|--------|------|-------------|--------------|
| `contact-information` | Coordonnées | **Oui** | Contact de l'action (nom/prénom obligatoires) |
| `modalites-handicap` | Texte | Non | Pédagogie adaptée handicap |
| `info-admission` | Texte (250) | Non | Précisions sur l'admission |
| `codes-modalites-admission` | Liste | **Oui** | Codes admission (au moins un) |
| `code-gfe` | Texte | Non | Groupe Formation Emploi |
| `duree-apprentissage` | Num | Non | Durée totale heures (recalculée automatiquement par l'éditeur : centre + entreprise) |
| `codes-rythme-formation` | Liste | **Oui** | Codes rythme (au moins un) |
| `frais-anpec` | Décimal | Non | Montant des frais additionnels **non pris en charge** (ex. frais de jury à la charge du candidat) |
| `frais-certif-inclus-frais-anpec` | Num (0/1) | **Oui** | Frais de certification inclus dans le prix pédagogique |
| `detail-frais-anpec` | Texte (3000) | Non | Détail des frais additionnels non pris en charge |
| `frais-pedagogiques/taux-tva`, `frais-ht`, `frais-ttc` | Décimal | **Oui** | Tarification |
| `existence-prerequis` | Num (0/1) | **Oui** | Présence de conditions spécifiques (0 est une réponse valide, seule l'absence de valeur est fautive) |

> **Montant des frais de jury** : contrairement à ce qui était vrai jusqu'à V13, le CDC prévoit désormais une balise dédiée (`frais-anpec` / `detail-frais-anpec`) pour les frais **non inclus** dans le prix. Si les frais sont inclus dans le prix affiché, ils ne se transmettent toujours pas séparément — seul `frais-certif-inclus-frais-anpec=1` l'indique.

### extras info="formation"

| Balise | Type | Obligatoire | Description |
|--------|------|-------------|--------------|
| `resume-contenu` | Texte (255) | Oui | Points forts / résumé |
| `categorisation-offre` | Texte (3) | **Oui pour CPF200** | Formacode sémantique VAE — une seule offre par valeur et par SIRET |
| `blocs-competences` (pluriel `extras`) | Liste | Non | Uniquement si certification RNCP |
| `blocs-modifiables` | Num (0/1) | Non | Uniquement si au moins un bloc renseigné |

---

## Export

1. Remplir toutes les sections obligatoires (marquées ✱)
2. Cliquer **✔ Valider** pour vérifier les erreurs bloquantes et avertissements avant export
3. Cliquer **Exporter** (fiche courante) ou **📤 Exporter tout** (catalogue complet)
4. Le fichier XML est téléchargé, prêt à importer dans EDOF

> ⚠️ **Toujours utiliser "Exporter tout"** pour un envoi sur EDOF, jamais une fiche isolée : EDOF applique une logique "annule et remplace" — toute formation absente du fichier déposé est automatiquement archivée de votre catalogue en ligne, même si l'omission est involontaire.

---

## Import dans EDOF

Sur Mon Compte Formation → votre espace OF :
1. Aller dans **Catalogue** → **Importer un catalogue**
2. Sélectionner le fichier XML généré
3. Valider — les erreurs éventuelles sont listées avec leur code dans un compte-rendu CSV téléchargeable

---

## Codes d'erreurs EDOF fréquents

| Code | Message | Solution |
|------|---------|----------|
| 20005 | Certification inexistante | Vérifier le code RNCP/RS |
| 20009 | Code type de parcours de formation inexistant (table PF7N) | `parcours-de-formation` doit valoir 1 à 4 (Collectif/Individualisé/Modulaire/Mixte) |
| 20090 | Certification non éligible CPF | Certification expirée ou non active |
| 20091 | Non habilité à former | Contacter le certificateur |
| **30013** | **4ᵉ ou 5ᵉ ligne d'adresse obligatoire** | Voir la section dédiée ci-dessus — numéro/type/libellé de voie incohérents ou incomplets |
| 30019 | Frais pédagogiques obligatoires | Renseigner HT et TTC |
| 30046 | Qualiopi insuffisante | Vérifier la mention Qualiopi |
| 30075 | Catégorisation VAE inattendue | Catégorisation réservée au CPF200 |
| 30077 | Catégorisation VAE déjà utilisée | Un seul Formacode par SIRET — regrouper les certifications du même domaine dans une seule fiche |
| 30078 | Catégorisation VAE manquante | Obligatoire pour CPF200 |
