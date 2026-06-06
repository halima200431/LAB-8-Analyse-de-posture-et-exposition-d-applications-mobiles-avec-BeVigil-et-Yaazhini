# LAB 8 : Analyse de posture et exposition d'une application mobile avec BeVigil et Yaazhini

## 1. Présentation du lab

Ce rapport présente l'analyse de posture de sécurité d'une application mobile Android à l'aide de deux outils : **BeVigil** et **Yaazhini APK Scanner**.

L'objectif n'est pas d'exploiter l'application, mais de faire une analyse défensive basée sur les rapports générés par les outils.  
Les résultats sont ensuite triés, dédoublonnés et reliés aux catégories OWASP MASVS.

---

## 2. Informations générales

| Élément | Valeur |
|---|---|
| Nom de l'application | DIVA beta |
| Nom affiché | diva |
| Package Android | `jakhar.aseem.diva` |
| Version | 1.0 |
| APK analysé | `diva-beta.apk` |
| Type d'application | Application volontairement vulnérable utilisée à but pédagogique |
| Taille observée par Yaazhini | 1.4 MB |
| Android Min SDK | 15 |
| Android Target SDK | 23 |
| Outils utilisés | BeVigil, Yaazhini APK Scanner |
| Type d'analyse | Analyse statique et défensive |
| Exploitation réalisée | Non |
| Tests intrusifs réalisés | Non |

---

## 3. Règles, périmètre et éthique

L'analyse a été réalisée uniquement sur une application autorisée : **DIVA beta**, une application Android volontairement vulnérable utilisée dans un cadre pédagogique.

Le périmètre autorisé comprend :

- l'analyse statique de l'APK ;
- l'observation des permissions Android ;
- l'observation du fichier `AndroidManifest.xml` ;
- l'identification des activités, providers, bibliothèques et URLs ;
- l'analyse des vulnérabilités remontées par BeVigil et Yaazhini ;
- la rédaction d'un rapport défensif.

Le périmètre interdit comprend :

- l'exploitation des vulnérabilités ;
- les tests intrusifs ;
- le contournement de mécanismes de sécurité ;
- l'analyse d'applications non autorisées ;
- l'exposition de secrets ou données sensibles dans le rapport.

Toutes les valeurs sensibles doivent être masquées avec la notation suivante :

```text
[MASQUÉ]
```

---


## 4. Préparation de l'APK

L'APK utilisé dans ce lab est :

```text
C:\Users\halim\Downloads\diva-beta\diva-beta.apk
```
---

# Partie 1 : Analyse avec BeVigil

## 6. Objectif de BeVigil

BeVigil a été utilisé pour obtenir une première vision de la posture de sécurité de l'application.  
L'outil permet d'identifier des signaux comme :

- les vulnérabilités détectées automatiquement ;
- les secrets potentiels ;
- les URLs et chemins exposés ;
- les activités Android ;
- les providers ;
- les bibliothèques tierces ;
- les informations générales de l'APK.

Dans ce lab, l'APK `diva-beta.apk` a été soumis à BeVigil via le scan on-demand.

---

## 7. Déroulement du scan BeVigil

Le scan BeVigil est passé par les étapes suivantes :

| Étape | Statut observé |
|---|---|
| 1 | `INITIATED - App scan started` |
| 2 | `PROCESSING - Meta-data extraction complete` |
| 3 | `ANALYSING - App analysis complete` |
| 4 | `DONE - Security report is ready` |

Cela prouve que BeVigil a bien reçu l'APK, a extrait les métadonnées, a analysé l'application et a généré un rapport de sécurité.

<img width="1520" height="557" alt="image" src="https://github.com/user-attachments/assets/be389be1-7df1-421e-a65f-488b64aa8849" />


---

## 8. Résumé BeVigil

Le rapport BeVigil affiche les informations suivantes :

| Élément | Valeur |
|---|---|
| Application | Diva |
| Package | `jakhar.aseem.diva` |
| Version | 1.0 |
| Security Rating | 8.2 / 10 |
| Niveau affiché | Good |
| Total issues détectées | 2 |
| Activities | 17 |
| Services | 0 |
| Providers | 1 |
| Features | 0 |
| Receivers | 0 |

Interprétation :

- Le score **8.2 / 10** indique que BeVigil classe l'application dans un niveau global **Good**.
- Malgré ce score, deux problèmes principaux ont été détectés.
- La présence de **17 activités** montre que l'application contient plusieurs écrans ou modules.
- La présence d'un **provider** est importante à surveiller, car un Content Provider mal protégé peut exposer des données.
- L'absence de services et receivers réduit certaines surfaces d'exposition.

<img width="1907" height="817" alt="image" src="https://github.com/user-attachments/assets/0f9e6039-6080-4cfc-8678-d435c2af299e" />


## 9. Issues principales détectées par BeVigil

BeVigil a identifié deux catégories principales :

```text
1. Non-parameterized SQL Query
2. Possible Secret Detected
```

Le rapport BeVigil a aussi fourni des fichiers CSV contenant plus de détails :

| Fichier | Rôle |
|---|---|
| `bevigil_jakhar.aseem.diva_vuln.csv` | Vulnérabilités détectées |
| `bevigil_jakhar.aseem.diva_strings.csv` | Chaînes sensibles ou secrets possibles |
| `bevigil_jakhar.aseem.diva_assets.csv` | URLs, chemins et assets exposés |
| `bevigil_jakhar.aseem.diva_tpls.csv` | Bibliothèques tierces |
| `bevigil_jakhar.aseem.diva_apkIds.csv` | Informations sur les fichiers dex |

---

## 10. Détail BeVigil : Requête SQL non paramétrée

### Constat

BeVigil a détecté une vulnérabilité de type :

```text
Non-parameterized SQL Query
```

### CWE associé

```text
CWE-89
```
<img width="851" height="408" alt="image" src="https://github.com/user-attachments/assets/056e2e54-36ca-4acb-97e9-aed3fbc25913" />

### Localisation détectée

BeVigil a identifié des traces dans les fichiers suivants :

```text
sources/jakhar/aseem/diva/SQLInjectionActivity.java
sources/jakhar/aseem/diva/InsecureDataStorage2Activity.java
```

### Exemple de preuve observée dans le CSV

```text
rawQuery("SELECT * FROM sqliuser WHERE user = '" + srchtxt.getText().toString() + "'", null)
```

Un autre exemple détecté concerne l'insertion SQL construite par concaténation dans `InsecureDataStorage2Activity.java`.

### Explication simple

Une requête SQL non paramétrée est une requête construite directement avec des chaînes de caractères.  
Si une entrée utilisateur est ajoutée directement dans la requête, un attaquant pourrait modifier la logique SQL.

Dans une application normale, cette pratique est dangereuse car elle peut mener à une injection SQL.

### Impact potentiel

- Lecture non autorisée de données.
- Modification de données.
- Contournement de logique applicative.
- Fuite de données stockées localement.

### Recommandation

Utiliser des requêtes paramétrées ou des prepared statements.

Exemple de bonne pratique :

```java
db.rawQuery("SELECT * FROM sqliuser WHERE user = ?", new String[]{username});
```

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | High |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-CODE |

---

## 11. Détail BeVigil : Secret potentiel détecté

### Constat

BeVigil a détecté une alerte :

```text
Possible Secret Detected
```

### Localisation

```text
resources/res/values/strings.xml
```

### Chaînes détectées

Le rapport mentionne des chaînes comme :

```text
Vendor API Credentials
Tveeter API Credentials
Enter 3rd party service password
```

### Explication simple

Ces chaînes ne sont pas forcément des secrets réels.  
Elles peuvent être des labels d'interface ou des exercices pédagogiques.  
Cependant, elles indiquent que l'application manipule probablement des informations sensibles comme des credentials, des mots de passe ou des clés d'API.

### Impact potentiel

Si de vrais secrets étaient stockés dans `strings.xml`, ils pourraient être récupérés facilement après décompilation de l'APK.

### Recommandation

- Ne jamais stocker de clé API, token ou mot de passe dans `strings.xml`.
- Ne jamais intégrer de secret directement dans le code source.
- Déplacer la logique sensible côté serveur.
- Utiliser Android Keystore uniquement pour des secrets locaux nécessaires.
- Masquer toute valeur sensible dans le rapport.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Moyenne |
| Statut | À confirmer |
| OWASP MASVS | MASVS-STORAGE |

---

## 12. Détail BeVigil : Informations sensibles dans les logs

### Constat

BeVigil a aussi détecté une alerte :

```text
Sensitive Information in Logs
```

### CWE associé

```text
CWE-532
```

### Localisation

```text
sources/android/support/v4/media/MediaBrowserCompat.java
```

### Exemple de preuve

```text
Log.d(TAG, "  mMediaSessionToken=" + this.mMediaSessionToken);
```

### Explication simple

Les logs sont utiles pour le développement, mais ils peuvent devenir dangereux si des informations sensibles y sont affichées.

### Impact potentiel

- Fuite d'informations techniques.
- Fuite de tokens ou identifiants si des valeurs sensibles sont loguées.
- Aide à l'analyse inverse de l'application.

### Recommandation

- Supprimer les logs sensibles.
- Désactiver les logs détaillés en production.
- Ne jamais afficher de mots de passe, tokens ou identifiants dans les logs.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Low |
| Confiance | Moyenne |
| Statut | À confirmer |
| OWASP MASVS | MASVS-PRIVACY |

---

## 13. Détail BeVigil : URI de Content Provider

### Constat

BeVigil a détecté une URL de type Content Provider :

```text
content://jakhar.aseem.diva.provider.notesprovider/notes
```

### Localisation

```text
resources/res/values/strings.xml
sources/jakhar/aseem/diva/NotesProvider.java
```

### Explication simple

Un Content Provider est un composant Android permettant de partager des données entre applications.  
S'il est mal protégé, une autre application peut potentiellement accéder à ses données.

### Impact potentiel

- Exposition de notes ou données internes.
- Accès non autorisé à une base de données locale.
- Fuite d'informations si le provider est exporté sans permission.

### Recommandation

- Vérifier `android:exported`.
- Ajouter une permission personnalisée si le provider doit être partagé.
- Bloquer l'accès externe si le provider est interne.
- Valider strictement les requêtes reçues par le provider.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-PLATFORM |

---

## 14. Détail BeVigil : Chemin de fichier exposé

### Constat

BeVigil a détecté un chemin de fichier :

```text
/.uinfo.txt
```

### Localisation

```text
sources/jakhar/aseem/diva/InsecureDataStorage4Activity.java
```

### Explication simple

Un chemin de fichier hardcodé peut révéler comment l'application organise son stockage.  
Si ce fichier contient des données sensibles, cela peut devenir un risque.

### Impact potentiel

- Fuite d'information sur la structure de stockage.
- Stockage de données sensibles dans un emplacement prévisible.
- Facilitation de l'analyse de l'application.

### Recommandation

- Éviter les chemins hardcodés.
- Utiliser un stockage interne sécurisé.
- Ne jamais stocker d'informations sensibles en clair.
- Chiffrer les données sensibles.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-STORAGE |

---

## 15. Détail BeVigil : Bibliothèques tierces

BeVigil a détecté les bibliothèques suivantes :

| Bibliothèque | Catégorie |
|---|---|
| Android Support Library | Utility |
| Android Support v4 | Development Framework |
| Android Support v7 | Development Framework |

Interprétation :

Ces bibliothèques sont classiques pour les anciennes applications Android.  
Dans un audit réel, il faut vérifier si les versions utilisées sont encore maintenues et si elles ne contiennent pas de vulnérabilités connues.

Recommandations :

- Inventorier les dépendances.
- Migrer vers AndroidX si le projet est maintenu.
- Mettre à jour les bibliothèques.
- Surveiller les CVE associées aux dépendances.

---

## 16. Conclusion partielle BeVigil

L'analyse BeVigil confirme que DIVA contient plusieurs éléments intéressants d'un point de vue sécurité :

- requête SQL non paramétrée ;
- secret potentiel ;
- information dans les logs ;
- URI de Content Provider ;
- chemin de fichier exposé ;
- bibliothèques Android Support ;
- 17 activités ;
- 1 provider.

<img width="882" height="755" alt="image" src="https://github.com/user-attachments/assets/afbe137c-8a55-4e78-a712-215ef61f0dd7" />
<img width="900" height="438" alt="image" src="https://github.com/user-attachments/assets/e54f4232-99aa-4824-ba80-9613687fcee8" />

Ces résultats sont cohérents avec le rôle pédagogique de DIVA.
---

# Partie 2 : Analyse avec Yaazhini

## 17. Objectif de Yaazhini

Yaazhini APK Scanner a été utilisé pour analyser le contenu de l'APK en local.

L'outil permet d'observer :

- les vulnérabilités détectées ;
- le fichier `AndroidManifest.xml` ;
- les permissions ;
- les activités ;
- les receivers ;
- les services ;
- les URLs liées ;
- les bibliothèques ;
- une vue du code et des ressources.

Cette analyse complète la vision BeVigil avec des détails techniques visibles directement dans l'APK.

---

## 18. Résumé de l'application dans Yaazhini

Yaazhini affiche les informations suivantes :

| Élément | Valeur |
|---|---|
| App Name | diva |
| Android Package | `jakhar.aseem.diva` |
| Date of Scan | 6-JUN-2026 |
| App Version | 1.0 |
| Android Min SDK Version | 15 |
| Android Target SDK Version | 23 |
| App Size | 1.4 MB |

Interprétation :

- L'application est ancienne car elle cible Android SDK 23.
- Le Min SDK 15 indique une compatibilité avec d'anciennes versions Android.
- La taille de l'application est faible, ce qui est cohérent avec une application pédagogique.

<img width="937" height="676" alt="image" src="https://github.com/user-attachments/assets/653d3d55-ecf3-41af-b568-ffabb19963f5" />


## 19. Vulnérabilités détectées par Yaazhini

Yaazhini a affiché les résultats suivants :

| Niveau | Constat | Nombre |
|---|---|---|
| High | Insecure communication | 1 |
| Medium | Android debuggable enabled | 1 |
| Medium | Android backup vulnerability | 1 |
| Medium | Improper export of providers | 1 |
| Low | Javascript enabled in WebView | 1 |
| Warning | Android external storage | 9 |
| Information | Missing copy and paste protection from EditText fields | 34 |

<img width="1116" height="545" alt="image" src="https://github.com/user-attachments/assets/c9828f1c-548d-47c6-a533-38a6eca744ab" />


Interprétation générale :

- L'application contient une alerte critique liée à la communication non sécurisée.
- Plusieurs mauvaises configurations Android sont présentes.
- Les warnings liés au stockage externe sont importants car DIVA contient justement des exercices de stockage non sécurisé.
- Les informations sur les champs EditText ne sont pas forcément critiques, mais elles peuvent indiquer des champs sensibles sans protection contre le copier-coller.

---

## 20. Détail Yaazhini : Insecure communication

### Constat

Yaazhini classe ce problème en niveau :

```text
High
```

### Explication simple

Une communication est considérée comme non sécurisée lorsqu'une application utilise HTTP ou ne force pas correctement les communications chiffrées.

Dans les URLs détectées, Yaazhini a affiché notamment :

```text
http://payatu.com
```

### Impact potentiel

- Interception du trafic réseau.
- Modification des données en transit.
- Attaques de type Man-in-the-Middle si des données sensibles transitent par HTTP.

### Recommandation

- Utiliser HTTPS partout.
- Bloquer le trafic clair.
- Configurer `networkSecurityConfig` pour interdire HTTP.
- Vérifier que les certificats TLS sont correctement validés.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | High |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-NETWORK |

---

## 21. Détail Yaazhini : Android debuggable enabled

### Preuve observée dans le Manifest

```xml
android:debuggable="true"
```

### Explication simple

Le mode debug est utile pendant le développement, mais il doit être désactivé dans une version de production.

### Impact potentiel

- Exposition d'informations techniques.
- Analyse plus facile de l'application.
- Risque accru si l'application est installée sur un environnement non maîtrisé.

### Recommandation

Dans une version de production, utiliser :

```xml
android:debuggable="false"
```

Ou s'assurer que le build release ne contient jamais le flag debug activé.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-CODE |

---

## 22. Détail Yaazhini : Android backup vulnerability

### Preuve observée dans le Manifest

```xml
android:allowBackup="true"
```

### Explication simple

Le backup Android permet de sauvegarder certaines données de l'application.  
Si l'application stocke des données sensibles sans protection, elles peuvent être incluses dans la sauvegarde.

### Impact potentiel

- Récupération de données applicatives.
- Fuite de données locales.
- Exposition de fichiers internes si la configuration est faible.

### Recommandation

Si le backup n'est pas nécessaire :

```xml
android:allowBackup="false"
```

Si le backup est nécessaire, il faut définir des règles de sauvegarde qui excluent les données sensibles.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-STORAGE |

---

## 23. Détail Yaazhini : Improper export of providers

### Constat

Yaazhini a détecté un problème d'export de providers.

### Corrélation avec BeVigil

BeVigil a aussi détecté un provider et une URI associée :

```text
content://jakhar.aseem.diva.provider.notesprovider/notes
```

### Explication simple

Un provider est un composant Android qui peut partager des données.  
S'il est exporté ou accessible sans permission, une autre application peut potentiellement l'utiliser.

### Impact potentiel

- Lecture de données internes.
- Modification de données.
- Accès non prévu à une base de données ou à des notes.

### Recommandation

- Vérifier si le provider doit être exporté.
- Mettre `android:exported="false"` si l'accès externe n'est pas nécessaire.
- Ajouter une permission si l'accès externe est nécessaire.
- Valider les entrées reçues par le provider.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Medium |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-PLATFORM |

---

## 24. Détail Yaazhini : Javascript enabled in WebView

### Constat

Yaazhini a détecté :

```text
Javascript enabled in WebView
```

### Explication simple

Dans Android, une WebView permet d'afficher du contenu web dans une application.  
Activer JavaScript peut être nécessaire, mais cela augmente le risque si le contenu affiché n'est pas fiable.

### Impact potentiel

- Exécution de scripts non désirés.
- Risque si la WebView charge du contenu externe non contrôlé.
- Possibilité d'exposition de données si une interface JavaScript est mal protégée.

### Recommandation

- Désactiver JavaScript si non nécessaire.
- Charger uniquement du contenu de confiance.
- Éviter les interfaces JavaScript dangereuses.
- Valider les URLs chargées dans la WebView.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Low |
| Confiance | Moyenne |
| Statut | À confirmer |
| OWASP MASVS | MASVS-PLATFORM |

---

## 25. Détail Yaazhini : Android external storage

### Constat

Yaazhini a détecté :

```text
Android external storage (9)
```

### Permissions liées

```text
android.permission.WRITE_EXTERNAL_STORAGE
android.permission.READ_EXTERNAL_STORAGE
```

### Explication simple

Le stockage externe Android peut être accessible plus largement que le stockage interne.  
Il ne doit pas contenir de données sensibles en clair.

### Impact potentiel

- Fuite de fichiers.
- Accès aux données par d'autres applications ou par un utilisateur ayant accès au stockage.
- Persistance de données sensibles même après certaines opérations.

### Recommandation

- Utiliser le stockage interne pour les données sensibles.
- Chiffrer les données si elles doivent être stockées.
- Éviter de stocker des identifiants, tokens ou mots de passe sur le stockage externe.
- Supprimer les fichiers temporaires sensibles.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Warning |
| Confiance | Forte |
| Statut | Confirmé |
| OWASP MASVS | MASVS-STORAGE |

---

## 26. Détail Yaazhini : Missing copy and paste protection from EditText fields

### Constat

Yaazhini indique :

```text
Missing copy and paste protection from EditText fields (34)
```

### Explication simple

Certains champs de saisie peuvent contenir des informations sensibles comme des mots de passe ou des tokens.  
Si le copier-coller est autorisé partout, des données sensibles peuvent être exposées via le presse-papiers.

### Impact potentiel

- Fuite d'informations via le presse-papiers.
- Copie accidentelle de données sensibles.
- Exposition de données à d'autres applications surveillant le clipboard.

### Recommandation

- Désactiver le copier-coller pour les champs sensibles.
- Utiliser `inputType="textPassword"` pour les mots de passe.
- Éviter de permettre la sélection de texte dans les champs sensibles.

### Classification

| Élément | Valeur |
|---|---|
| Sévérité | Information |
| Confiance | Moyenne |
| Statut | À confirmer |
| OWASP MASVS | MASVS-PRIVACY |

---

## 27. Analyse du fichier AndroidManifest.xml

Yaazhini a permis de visualiser le fichier `AndroidManifest.xml`.

### Informations observées

```xml
package="jakhar.aseem.diva"
android:versionCode="11"
android:versionName="1.0"
```

### SDK

```xml
<uses-sdk android:minSdkVersion="15" android:targetSdkVersion="23"/>
```

### Permissions

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

### Configuration de l'application

```xml
android:debuggable="true"
android:allowBackup="true"
```

### Interprétation

Le Manifest confirme plusieurs constats Yaazhini :

| Élément | Interprétation |
|---|---|
| `WRITE_EXTERNAL_STORAGE` | L'application peut écrire sur le stockage externe |
| `READ_EXTERNAL_STORAGE` | L'application peut lire le stockage externe |
| `INTERNET` | L'application peut communiquer avec Internet |
| `debuggable=true` | Mauvaise configuration pour une version de production |
| `allowBackup=true` | Risque de sauvegarde de données sensibles |

<img width="1113" height="1027" alt="image" src="https://github.com/user-attachments/assets/74805b0c-81f5-48f2-837b-a934f825f025" />

## 28. Analyse des URLs détectées par Yaazhini

Yaazhini a détecté les URLs suivantes :

| Host | URL | Interprétation |
|---|---|---|
| `schemas.android.com` | `http://schemas.android.com/apk/res/android` | Schéma Android standard |
| `schemas.android.com` | `http://schemas.android.com/apk/res-auto` | Schéma Android standard |
| `payatu.com` | `http://payatu.com` | URL externe en HTTP |

### Analyse

Les URLs `schemas.android.com` ne sont pas considérées comme vulnérabilités.  
Elles sont normales dans les fichiers Android.

En revanche, l'URL `http://payatu.com` utilise HTTP.  
Même si elle peut être simplement informative dans DIVA, dans une application réelle il faudrait privilégier HTTPS.

### Recommandation

- Remplacer HTTP par HTTPS.
- Vérifier que l'application ne transmet aucune donnée sensible via HTTP.
- Utiliser une configuration réseau qui bloque le trafic clair.

<img width="1115" height="497" alt="image" src="https://github.com/user-attachments/assets/28ba3d3c-a348-4853-981b-7df2a6de70d1" />


## 29. Analyse des bibliothèques détectées par Yaazhini

Yaazhini indique que l'application contient environ 4 bibliothèques :

| Numéro | Bibliothèque |
|---|---|
| 1 | `android.support.annotation` |
| 2 | `android.support.design` |
| 3 | `android.support.v4` |
| 4 | `android.support.v7` |

### Interprétation

Ces bibliothèques appartiennent à l'ancien écosystème Android Support Library.  
Elles sont normales pour une application ancienne, mais dans un projet moderne, il est recommandé d'utiliser AndroidX.

### Impact potentiel

- Risque de dépendances obsolètes.
- Risque de bugs non corrigés.
- Difficulté de maintenance.

### Recommandation

- Migrer vers AndroidX si le projet est maintenu.
- Vérifier les versions exactes des bibliothèques.
- Mettre à jour les dépendances.

<img width="953" height="478" alt="image" src="https://github.com/user-attachments/assets/9b4ce7dc-cb07-4b9a-8b20-e91e2bb75ace" />


## 30. Analyse des permissions Yaazhini

Yaazhini a détecté trois permissions :

| Permission | Description | Risque |
|---|---|---|
| `android.permission.WRITE_EXTERNAL_STORAGE` | Écriture sur le stockage externe | Peut exposer des fichiers |
| `android.permission.READ_EXTERNAL_STORAGE` | Lecture du stockage externe | Peut accéder à des données locales |
| `android.permission.INTERNET` | Accès réseau | Peut envoyer ou recevoir des données |

### Interprétation

Ces permissions sont cohérentes avec les exercices DIVA.  
Elles doivent être surveillées car elles touchent au stockage et au réseau.

### Recommandation

- Appliquer le principe du moindre privilège.
- Supprimer les permissions inutiles.
- Ne pas stocker de données sensibles sur le stockage externe.
- Documenter pourquoi chaque permission est nécessaire.

<img width="1120" height="517" alt="image" src="https://github.com/user-attachments/assets/b24c908e-8c86-4602-b695-3e345970adeb" />


## 31. Analyse des activités Yaazhini

Yaazhini a détecté 17 activités :

| N° | Activité |
|---|---|
| 1 | `jakhar.aseem.diva.MainActivity` |
| 2 | `jakhar.aseem.diva.LogActivity` |
| 3 | `jakhar.aseem.diva.HardcodeActivity` |
| 4 | `jakhar.aseem.diva.InsecureDataStorage1Activity` |
| 5 | `jakhar.aseem.diva.InsecureDataStorage2Activity` |
| 6 | `jakhar.aseem.diva.InsecureDataStorage3Activity` |
| 7 | `jakhar.aseem.diva.InsecureDataStorage4Activity` |
| 8 | `jakhar.aseem.diva.SQLInjectionActivity` |
| 9 | `jakhar.aseem.diva.InputValidation2URISchemeActivity` |
| 10 | `jakhar.aseem.diva.AccessControl1Activity` |
| 11 | `jakhar.aseem.diva.APICredsActivity` |
| 12 | `jakhar.aseem.diva.AccessControl2Activity` |
| 13 | `jakhar.aseem.diva.APICreds2Activity` |
| 14 | `jakhar.aseem.diva.AccessControl3Activity` |
| 15 | `jakhar.aseem.diva.Hardcode2Activity` |
| 16 | `jakhar.aseem.diva.AccessControl3NotesActivity` |
| 17 | `jakhar.aseem.diva.InputValidation3Activity` |

### Interprétation

Les noms des activités montrent que DIVA couvre plusieurs thèmes pédagogiques :

| Groupe | Activités liées |
|---|---|
| Logs | `LogActivity` |
| Hardcoding | `HardcodeActivity`, `Hardcode2Activity` |
| Stockage non sécurisé | `InsecureDataStorage1Activity` à `InsecureDataStorage4Activity` |
| Injection SQL | `SQLInjectionActivity` |
| Validation d'entrée | `InputValidation2URISchemeActivity`, `InputValidation3Activity` |
| Contrôle d'accès | `AccessControl1Activity`, `AccessControl2Activity`, `AccessControl3Activity` |
| Credentials API | `APICredsActivity`, `APICreds2Activity` |
| Notes Provider | `AccessControl3NotesActivity` |

Cette liste confirme que DIVA est bien une application pédagogique orientée sécurité mobile.

<img width="1112" height="1043" alt="image" src="https://github.com/user-attachments/assets/a386b19e-bad6-43b4-a65e-6848ea8afc8d" />


# Partie 3 : Corrélation BeVigil et Yaazhini

## 32. Pourquoi corréler les deux outils ?

BeVigil et Yaazhini ne donnent pas exactement les mêmes informations.

- BeVigil donne une vue synthétique et catégorise rapidement les problèmes.
- Yaazhini donne plus de détails techniques sur l'APK, le Manifest, les permissions et les composants.

La corrélation permet de confirmer les résultats et de réduire les faux positifs.

---

## 33. Tableau de corrélation

| Élément | BeVigil | Yaazhini | Conclusion |
|---|---|---|---|
| Package `jakhar.aseem.diva` | Confirmé | Confirmé | Même cible analysée |
| Version 1.0 | Confirmé | Confirmé | Métadonnées cohérentes |
| 17 activités | Confirmé | Confirmé | Constat fiable |
| Provider | 1 provider détecté | Improper export of providers | Risque confirmé |
| Requête SQL non paramétrée | Détectée | Activité SQLInjection visible | Risque cohérent |
| Secret potentiel | Détecté dans strings | Activités APICreds présentes | À confirmer |
| Communication non sécurisée | Non détaillée | Insecure communication High | Risque confirmé par Yaazhini |
| Debug activé | Non détaillé | `debuggable=true` | Confirmé par Manifest |
| Backup activé | Non détaillé | `allowBackup=true` | Confirmé par Manifest |
| Stockage externe | Chemin fichier détecté | Permissions READ/WRITE external storage | Risque cohérent |
| Bibliothèques support | Détectées | Détectées | Inventaire confirmé |

---

## 34. Interprétation de la corrélation

Les résultats les plus fiables sont ceux confirmés par les deux outils ou directement visibles dans le Manifest.

Constats très fiables :

- 17 activités ;
- package `jakhar.aseem.diva` ;
- présence de permissions de stockage externe ;
- debug activé ;
- backup activé ;
- provider détecté ;
- bibliothèques Android Support.

Constats à confirmer :

- secret potentiel ;
- risque réel lié à l'URL `http://payatu.com` ;
- information sensible dans les logs ;
- WebView avec JavaScript activé.

---

# Partie 4 : Triage détaillé

## 35. Tableau de triage

| ID | Source | Élément | Preuve | Confiance | Sévérité | Impact | Recommandation | OWASP | Statut |
|---|---|---|---|---|---|---|---|---|---|
| FIND-001 | BeVigil | Requête SQL non paramétrée | `SQLInjectionActivity.java` | Forte | High | Injection SQL possible | Requêtes paramétrées | MASVS-CODE | Confirmé |
| FIND-002 | BeVigil | Secret potentiel | `strings.xml` | Moyenne | Medium | Fuite de credentials | Ne pas stocker de secrets dans l'APK | MASVS-STORAGE | À confirmer |
| FIND-003 | BeVigil | Logs sensibles | `MediaBrowserCompat.java` | Moyenne | Low | Fuite dans logcat | Supprimer logs sensibles | MASVS-PRIVACY | À confirmer |
| FIND-004 | BeVigil | URI provider | `NotesProvider.java` | Forte | Medium | Accès non autorisé possible | Protéger provider | MASVS-PLATFORM | Confirmé |
| FIND-005 | BeVigil | Chemin fichier exposé | `/.uinfo.txt` | Forte | Medium | Fuite de structure de stockage | Éviter chemins hardcodés | MASVS-STORAGE | Confirmé |
| FIND-006 | Yaazhini | Insecure communication | Onglet Vulnerabilities | Forte | High | Interception possible | HTTPS/TLS | MASVS-NETWORK | Confirmé |
| FIND-007 | Yaazhini | Debug activé | Manifest | Forte | Medium | Analyse facilitée | Désactiver debug | MASVS-CODE | Confirmé |
| FIND-008 | Yaazhini | Backup activé | Manifest | Forte | Medium | Sauvegarde de données sensibles | Désactiver backup | MASVS-STORAGE | Confirmé |
| FIND-009 | Yaazhini | Improper export of providers | Onglet Vulnerabilities | Forte | Medium | Provider exposé | Ajouter permissions | MASVS-PLATFORM | Confirmé |
| FIND-010 | Yaazhini | JavaScript WebView | Onglet Vulnerabilities | Moyenne | Low | Risque WebView | Désactiver JS si inutile | MASVS-PLATFORM | À confirmer |
| FIND-011 | Yaazhini | Stockage externe | Permissions | Forte | Warning | Fuite de fichiers | Utiliser stockage interne | MASVS-STORAGE | Confirmé |
| FIND-012 | Yaazhini | Champs EditText sans protection | Information | Moyenne | Info | Presse-papiers sensible | Protéger champs sensibles | MASVS-PRIVACY | À confirmer |
| FIND-013 | BeVigil + Yaazhini | Bibliothèques Android Support | TPLs/Libraries | Forte | Info | Dépendances anciennes | Migrer vers AndroidX | MASVS-CODE | Confirmé |
| FIND-014 | BeVigil + Yaazhini | Activités nombreuses | Activities | Forte | Info | Surface applicative riche | Vérifier exposition | MASVS-PLATFORM | Confirmé |

---

# Partie 5 : Mapping OWASP MASVS

## 36. Mapping des constats

| ID | Constat | Catégorie OWASP | Justification |
|---|---|---|---|
| FIND-001 | Requête SQL non paramétrée | MASVS-CODE | Problème de validation d'entrée et de qualité du code |
| FIND-002 | Secret potentiel | MASVS-STORAGE | Les secrets ne doivent pas être stockés dans l'APK |
| FIND-003 | Logs sensibles | MASVS-PRIVACY | Les logs ne doivent pas exposer d'informations sensibles |
| FIND-004 | URI provider | MASVS-PLATFORM | Les composants Android doivent être protégés |
| FIND-005 | Chemin fichier exposé | MASVS-STORAGE | Le stockage local doit être sécurisé |
| FIND-006 | Insecure communication | MASVS-NETWORK | Les communications doivent être protégées |
| FIND-007 | Debug activé | MASVS-CODE | Les builds de production doivent être durcis |
| FIND-008 | Backup activé | MASVS-STORAGE | Les données sauvegardées peuvent être exposées |
| FIND-009 | Provider exporté | MASVS-PLATFORM | Un provider exposé doit être contrôlé |
| FIND-010 | JavaScript WebView | MASVS-PLATFORM | Les interactions WebView doivent être sécurisées |
| FIND-011 | Stockage externe | MASVS-STORAGE | Les données sensibles ne doivent pas être stockées en clair |
| FIND-012 | EditText sans protection | MASVS-PRIVACY | Les données sensibles doivent être protégées dans l'interface |
| FIND-013 | Bibliothèques anciennes | MASVS-CODE | Les dépendances doivent être maintenues |
| FIND-014 | Activités nombreuses | MASVS-PLATFORM | Les composants Android doivent être inventoriés |

---

# Partie 6 : Top 5 constats détaillés

## 37. FIND-001 : Requête SQL non paramétrée

### Source

BeVigil

### Preuve

```text
SQLInjectionActivity.java
InsecureDataStorage2Activity.java
```

### Analyse

L'application contient des requêtes SQL construites avec des chaînes concaténées.  
Ce type de construction est dangereux si une entrée utilisateur est intégrée directement dans la requête.

### Risque

Un attaquant pourrait modifier la requête SQL prévue par l'application.

### Impact

- Lecture de données non autorisée.
- Modification de données.
- Contournement de logique applicative.

### Remédiation

- Utiliser des requêtes paramétrées.
- Valider les entrées utilisateur.
- Ne pas concaténer directement les entrées dans les requêtes SQL.

---

## 38. FIND-006 : Communication non sécurisée

### Source

Yaazhini

### Preuve

```text
High - Insecure communication
http://payatu.com
```

### Analyse

L'application contient au moins une URL HTTP.  
HTTP ne chiffre pas les données échangées.

### Risque

Si des informations sensibles transitent via HTTP, elles peuvent être interceptées.

### Impact

- Perte de confidentialité.
- Modification de trafic.
- Attaque Man-in-the-Middle.

### Remédiation

- Utiliser HTTPS.
- Interdire le cleartext traffic.
- Configurer une politique réseau sécurisée.

---

## 39. FIND-007 : Mode debug activé

### Source

Yaazhini

### Preuve

```xml
android:debuggable="true"
```

### Analyse

Le mode debug est activé dans le Manifest.  
C'est acceptable pour un lab pédagogique, mais pas pour une application de production.

### Risque

Le mode debug facilite l'analyse et peut exposer des informations techniques.

### Remédiation

Mettre :

```xml
android:debuggable="false"
```

dans les builds de production.

---

## 40. FIND-008 : Backup Android activé

### Source

Yaazhini

### Preuve

```xml
android:allowBackup="true"
```

### Analyse

L'application autorise la sauvegarde Android.  
Cela peut être risqué si des données sensibles sont stockées localement.

### Risque

Des fichiers internes peuvent être inclus dans une sauvegarde.

### Remédiation

Mettre :

```xml
android:allowBackup="false"
```

ou configurer des règles de sauvegarde qui excluent les données sensibles.

---

## 41. FIND-009 : Provider exporté ou mal protégé

### Source

BeVigil + Yaazhini

### Preuve

```text
content://jakhar.aseem.diva.provider.notesprovider/notes
Improper export of providers
```

### Analyse

La présence d'un Content Provider doit être vérifiée avec attention.  
Dans une application mobile, un provider peut exposer des données à d'autres applications.

### Risque

- Accès externe non autorisé.
- Fuite de notes ou données internes.
- Modification de contenu.

### Remédiation

- Mettre `android:exported="false"` si le provider est interne.
- Ajouter une permission si le provider est partagé.
- Valider les requêtes reçues.

---

# Partie 7 : Faux positifs et limites

## 42. Faux positifs possibles

Certains résultats ne doivent pas être considérés automatiquement comme des vulnérabilités confirmées.

| Élément | Pourquoi c'est potentiellement un faux positif |
|---|---|
| `schemas.android.com` | URL normale utilisée par Android |
| `Possible Secret Detected` | Peut être un label pédagogique et non un vrai secret |
| `Missing copy and paste protection` | Important seulement sur champs sensibles |
| Bibliothèques Android Support | Informative si aucune CVE précise n'est liée |
| Activités nombreuses | Normal pour DIVA car chaque activité correspond à un exercice |

---

## 43. Limites de l'analyse

Cette analyse présente certaines limites :

- Elle repose principalement sur de l'analyse statique.
- Aucun test dynamique n'a été réalisé.
- Aucun endpoint n'a été testé.
- Aucun provider n'a été interrogé.
- Les secrets potentiels n'ont pas été validés par exécution.
- Les résultats automatiques peuvent contenir des faux positifs.

Ces limites sont acceptables dans le cadre du lab, car l'objectif est la posture et l'exposition, pas l'exploitation.

---

# Partie 8 : Recommandations finales

## 44. Recommandations techniques prioritaires

### 1. Corriger les requêtes SQL non paramétrées

Utiliser des prepared statements ou des requêtes paramétrées.

### 2. Sécuriser les communications réseau

Remplacer les URLs HTTP par HTTPS et bloquer le trafic en clair.

### 3. Désactiver le mode debug

Le debug ne doit jamais être actif dans une version de production.

### 4. Désactiver ou contrôler le backup

Si l'application stocke des données sensibles, `allowBackup` doit être désactivé ou strictement configuré.

### 5. Protéger les Content Providers

Un provider doit être privé ou protégé par permission.

### 6. Réduire les permissions

Les permissions de stockage externe doivent être supprimées si elles ne sont pas indispensables.

### 7. Éviter les secrets dans l'APK

Aucune clé API, token ou mot de passe ne doit être stocké dans le code ou les ressources.

### 8. Contrôler les logs

Ne jamais afficher de données sensibles dans les logs.

### 9. Moderniser les dépendances

Migrer les anciennes bibliothèques Android Support vers AndroidX.

### 10. Sécuriser les champs sensibles

Limiter le copier-coller sur les champs contenant des mots de passe ou tokens.

---


# Partie 9 : Conclusion générale

L'analyse de l'application **DIVA beta** avec **BeVigil** et **Yaazhini** a permis de produire une vision complète de la posture de sécurité de l'APK.

BeVigil a fourni une vue globale avec :

- un score de sécurité de **8.2 / 10** ;
- deux issues principales ;
- une liste de 17 activités ;
- un provider détecté ;
- des fichiers CSV exploitables.

Yaazhini a fourni une analyse plus technique avec :

- le fichier `AndroidManifest.xml` ;
- les permissions ;
- les activités ;
- les URLs ;
- les bibliothèques ;
- les vulnérabilités classées par sévérité.

Les principaux risques identifiés concernent :

- les requêtes SQL non paramétrées ;
- les communications non sécurisées ;
- le mode debug activé ;
- le backup Android activé ;
- l'export incorrect d'un provider ;
- l'utilisation du stockage externe ;
- les secrets potentiels ;
- les logs sensibles.

Ces résultats sont cohérents avec la nature de DIVA, qui est une application volontairement vulnérable conçue pour l'apprentissage de la sécurité mobile.

L'analyse a été réalisée dans un cadre strictement pédagogique, légal et défensif.  
Aucune exploitation, aucun contournement et aucun test intrusif n'ont été réalisés.

---

Je certifie que cette analyse a été réalisée uniquement dans un cadre pédagogique et défensif.  
Aucune donnée sensible réelle n'a été exposée et aucune exploitation n'a été effectuée.

**Analyste** : Halima  
**Date** : 2026-06-06
