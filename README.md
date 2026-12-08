# Documentation — EL-HADJ10 Finance

Documentation de l'application Android **EL-HADJ10 Finance** (v3.1.1), tableau de bord financier
personnel, 100 % hors ligne. Ce dépôt rassemble les documents de référence du projet ; le code et
l'APK restent dans le dépôt principal `El-hadj10/EL-HADJ10_Finance`.

## Sommaire

| Document | Contenu |
|---|---|
| [README de l'application](app/README.md) | installation, fonctionnalités, données, compilation, sécurité, versions |
| [Guide de personnalisation](PERSONNALISATION.md) | accueil au premier lancement, profil local, 158 devises, portefeuille multi-devises, migration |
| [Journal des modifications](CHANGELOG.md) | versions publiées, du plus récent au plus ancien |
| [Feuille de route](ROADMAP.md) | cotations en direct (après la v3.0), fournisseurs et décisions ouvertes |
| [Principes de design](app/design-principles.md) | règles visuelles et composants de l'interface |
| [Profil GitHub](PROFIL-GITHUB.md) | présentation du créateur et de ses projets |

## Version

- **3.1.1** — `versionCode 30101`, paquet `com.elhadj10.finance`, licence **MIT**
- Personnalisation au premier lancement (nom, marque, devise personnelle, devise principale)
- **Franc CFA garanti** (`Franc CFA (BCEAO)`, `Franc CFA (BEAC)`, symbole `FCFA`) même si le WebView ne fournit pas son libellé
- **Écran « À propos »** : version, build, développeur, licence MIT, stockage local, liens publics
- **Partage PDF de chaque entrée** (opération, note, position, tontine) par Mail, WhatsApp, Quick Share…
- 158 devises ISO 4217 dans toute l'interface
- Portefeuille multi-devises, tontines sans données préremplies
- Bandeau, icône et écran de démarrage neutres
- Aucune permission `INTERNET` ni stockage, aucune donnée envoyée

## Vérifications de la 3.1.1

- **Franc CFA** : présence vérifiée dans le sélecteur (`Franc CFA (BCEAO) (XOF · FCFA)` et
  `Franc CFA (BEAC) (XAF · FCFA)`), noms explicites indépendants du moteur ;
- **À propos** : version 3.1.1 / build 30101, développeur, licence MIT, liens et mentions de
  confidentialité vérifiés dans un Chromium réel, mobile 390×844 sans débordement ;
- 33 contrôles d'interface dans un Chromium réel (onboarding, devises, opérations, tontines,
  portefeuille, mobile, injection HTML, migration 2.4, absence de requête externe) ;
- **4 PDF contrôlés** (`pdfinfo`/`pdftotext`) : opération, note, position, tontine de 60 mois sur
  3 pages A4, accents et montants corrects ; sélecteur Android réel sur Galaxy S24 Ultra (WhatsApp,
  Gmail, Quick Share…) avec le fichier `operation-….pdf` ;
- APK release signée de 3,9 Mo, `versionCode 30000`, signature `CN=OUSMANE KONE` ;
- installation et parcours réels sur tablette Samsung Galaxy Tab A9+ (`SM-X210`, Android 16) :
  personnalisation, naira, opération, tontine, rotation paysage, mise à jour `adb install -r` sans
  perte de données ;
- `npm audit --omit=dev` : 0 vulnérabilité.

---

*Documents synchronisés depuis `El-hadj10/EL-HADJ10_Finance` (version 3.1.1). Dépôt public sous licence MIT.*
