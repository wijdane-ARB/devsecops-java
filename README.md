# DevSecOps Java — Sécurisation d’une API REST

[![DevSecOps](https://github.com/wijdane-ARB/devsecops-java/actions/workflows/devsecops.yml/badge.svg?branch=main)](https://github.com/wijdane-ARB/devsecops-java/actions/workflows/devsecops.yml)
[![CodeQL](https://github.com/wijdane-ARB/devsecops-java/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/wijdane-ARB/devsecops-java/actions/workflows/codeql.yml)
![Java 21](https://img.shields.io/badge/Java-21-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.16-6DB33F)

| Informations académiques | |
| --- | --- |
| Réalisé par | **Wijdane AARROUB** (travail individuel) |
| Filière | Master SDIA — Systèmes distribués et intelligence artificielle |
| Établissement | ENSET Mohammedia — Université Hassan II de Casablanca |
| Encadré par | Abdelmajid BOUSSELHAM |
| Année universitaire | 2026–2027 |

## 1. Présentation et objectifs

Ce projet pédagogique illustre l’intégration de la sécurité dans le cycle de développement d’une application Java Spring Boot. Il s’appuie sur une API REST simple, des tests automatisés, l’analyse des dépendances et des secrets, l’analyse statique du code et les règles de protection GitHub.

L’objectif est de démontrer, à partir d’expériences reproductibles, qu’une vulnérabilité peut provoquer l’échec d’un pipeline et empêcher la fusion d’une Pull Request dans la branche principale.

## 2. Technologies utilisées

| Technologie | Rôle |
| --- | --- |
| Java 21 et Spring Boot 3.5.16 | Développement de l’application REST |
| Spring Security | Authentification HTTP Basic et autorisation par rôle |
| Maven | Gestion des dépendances, compilation et build |
| JUnit 5, MockMvc, Spring Security Test | Tests automatisés du contrôle d’accès |
| Git et GitHub | Versionnement et Pull Requests |
| GitHub Actions | Automatisation des contrôles |
| Trivy (action v0.36.0) | SCA et recherche de secrets |
| CodeQL (action v4) | Analyse statique de sécurité (SAST) |

## 3. Architecture et pipeline

```mermaid
flowchart TD
    A[Push ou Pull Request] --> B[Workflow DevSecOps]
    A --> C[Workflow CodeQL]
    B --> D[ci-tests : Maven et JUnit]
    B --> E[security-scan : Trivy]
    C --> F[analyze : SAST Java]
    D --> G{Contrôles obligatoires de la PR}
    E --> G
    F --> G
    G -->|Réussite| H[Fusion autorisée si autres règles respectées]
    G -->|Échec| I[Fusion bloquée vers main]
```

Les deux workflows se déclenchent sur `push` et `pull_request`. Les trois jobs sont indépendants :

- [`ci-tests`](.github/workflows/devsecops.yml) : exécution de `mvn -B clean verify` avec Java 21 (Temurin).
- [`security-scan`](.github/workflows/devsecops.yml) : analyse du répertoire courant avec Trivy (`fs`, `vuln,secret`, gravités `HIGH,CRITICAL`, code de sortie `1` en cas de détection bloquante).
- [`analyze`](.github/workflows/codeql.yml) : analyse Java avec CodeQL, `build-mode: none` et requêtes `security-extended`.

## 4. Installation et exécution

Prérequis : JDK 21, Maven 3.9.x, Git et accès aux dépôts Maven. Les commandes suivantes sont compatibles avec CMD sous Windows.

```cmd
git clone https://github.com/wijdane-ARB/devsecops-java.git
cd devsecops-java
java -version
mvn -version
mvn clean verify
mvn spring-boot:run
```

L’application démarre par défaut sur le port `8080`. Dans un second terminal :

```cmd
curl.exe -i http://localhost:8080/api/public
curl.exe -i http://localhost:8080/api/admin/report
```

Résultats observés : HTTP `200` avec `{"message":"Bienvenue"}` pour la ressource publique et HTTP `401` pour la ressource administrative sans authentification.

La configuration fournie utilise l’utilisateur de développement généré automatiquement par Spring Boot ; aucun compte ADMIN permanent n’est provisionné par le projet. Les rôles USER et ADMIN sont simulés par `@WithMockUser` dans les tests. Ne pas publier le mot de passe de développement. Pour arrêter le serveur, utiliser `Ctrl+C`.

## 5. Politique de sécurité et tests

| Endpoint (GET) | Anonyme | USER | ADMIN |
| --- | --- | --- | --- |
| `/api/public` | 200 | 200 | 200 |
| `/api/admin/report` | 401 | 403 | 200 |

La matrice décrit la politique attendue ; les cas avec rôles sont validés par MockMvc, et non par des comptes réels configurés pour une mise en production.

Le défaut initial de contrôle d’accès (Broken Access Control) permettait à un utilisateur authentifié de consulter le rapport administratif, indépendamment de son rôle. La correction dans [`SecurityConfig.java`](src/main/java/ma/enset/devsecops/SecurityConfig.java) est la suivante :

```diff
- .requestMatchers("/api/admin/**").authenticated()
+ .requestMatchers("/api/admin/**").hasRole("ADMIN")
```

Les autres chemins non explicitement autorisés sont refusés avec `anyRequest().denyAll()`.

Les quatre tests définis dans [`ApiSecurityTest.java`](src/test/java/ma/enset/devsecops/ApiSecurityTest.java) vérifient :

| Test | Résultat initial | Résultat corrigé |
| --- | --- | --- |
| `publicEndpointIsAccessible` | Réussi | Réussi |
| `anonymousCannotAccessAdmin` | Réussi | Réussi |
| `userCannotAccessAdmin` | Échec (200 au lieu de 403) | Réussi |
| `adminCanAccessReport` | Réussi | Réussi |

```cmd
mvn clean test
```

[Échec initial](captures/09_assertion_initiale.png) · [Correction du rôle](captures/11_correction_role_admin.png) · [Build final](captures/62_build_main.png)

## 6. SCA, Secret Scanning et SAST

### Analyse des dépendances (Trivy)

Une dépendance vulnérable a été ajoutée temporairement afin de démontrer la complémentarité entre tests et analyse des composants logiciels.

| Champ | Résultat observé |
| --- | --- |
| Bibliothèque | `org.apache.commons:commons-text` |
| Version vulnérable introduite | `1.9` |
| CVE | [CVE-2022-42889](https://avd.aquasec.com/nvd/cve-2022-42889) — Text4Shell |
| Gravité dans Trivy | CRITICAL |
| Première version corrigée indiquée | `1.10.0` |
| Tests JUnit | 4/4 réussis |
| Job Trivy | Échec (code de sortie 1) |
| Remédiation | Suppression de la dépendance inutilisée du `pom.xml` |

[Rapport Trivy avant correction](captures/18_trivy_cve.png) · [Suppression de la dépendance](captures/19_suppression_commons_text.png) · [Pipeline après correction](captures/22_pipeline_sca_corrigee.png)

### Recherche de secrets

Le paramètre `scanners: 'vuln,secret'` active la recherche de secrets. Le fichier [`.gitignore`](.gitignore) exclut notamment `.env`, `target/`, `.idea/` et `*.iml`. Cette exclusion ne protège pas les secrets inscrits dans des fichiers déjà suivis par Git. Aucun test d’injection d’un vrai secret n’a été réalisé.

En cas de fuite : révoquer et remplacer le secret, supprimer son exposition et traiter l’historique si nécessaire. Utiliser des variables d’environnement ou GitHub Secrets.

[Preuve des fichiers suivis et du gitignore](captures/24_gitignore_fichiers_suivis.png)

### Analyse statique (CodeQL)

CodeQL analyse les sources Java au moyen des requêtes de sécurité étendues. L’exécution finale s’est achevée avec succès et aucune alerte ouverte n’était affichée sur `main` lors de la validation du TP.

[Workflow CodeQL](captures/26_configuration_codeql.png) · [Analyse finale](captures/65_codeql_main.png) · [Alertes sur main](captures/66_alertes_main.png)

## 7. Security Gates et test de régression

La branche `main` est protégée par une règle classique GitHub : Pull Request obligatoire, contrôles requis (`ci-tests`, `security-scan`, `analyze`), branche à jour, interdiction de contourner les règles y compris pour les administrateurs, force push et suppression non autorisés. L’approbation d’un tiers n’est pas exigée pour ce travail individuel.

La régression a été réalisée dans une branche dédiée en restaurant temporairement la règle `authenticated()`. Le test `userCannotAccessAdmin` a de nouveau échoué. La PR de régression a présenté trois contrôles en échec et quatre réussis ; le bouton de fusion était désactivé. Elle a ensuite été fermée sans fusion.

| Pull Request | Résultat |
| --- | --- |
| [#1 — Correction du contrôle d’accès](https://github.com/wijdane-ARB/devsecops-java/pull/1) | Fusionnée après 7 contrôles réussis |
| [#2 — Régression de sécurité](https://github.com/wijdane-ARB/devsecops-java/pull/2) | Bloquée, puis fermée sans fusion |
| [#3 — Captures du TP](https://github.com/wijdane-ARB/devsecops-java/pull/3) | Fusionnée |

[Contrôles obligatoires](captures/39_checks_stricts.png) · [Règle créée](captures/45_regle_protection_creee.png) · [Régression bloquée](captures/49_merge_bloque.png) · [Fusion autorisée](captures/59_pr_correction_checks.png)

## 8. Organisation des branches

| Branche | Rôle |
| --- | --- |
| [`main`](https://github.com/wijdane-ARB/devsecops-java/tree/main) | Version finale intégrée et protégée |
| [`baseline/vulnerable`](https://github.com/wijdane-ARB/devsecops-java/tree/baseline/vulnerable) | Version initiale vulnérable, conservée comme référence |
| [`fix/admin-access`](https://github.com/wijdane-ARB/devsecops-java/tree/fix/admin-access) | Historique des corrections et intégration de CodeQL |
| [`test/security-regression`](https://github.com/wijdane-ARB/devsecops-java/tree/test/security-regression) | Expérience de régression, jamais fusionnée |
| [`docs/captures`](https://github.com/wijdane-ARB/devsecops-java/tree/docs/captures) | Ajout des preuves visuelles |

Les branches volontairement vulnérables sont réservées à la démonstration pédagogique et ne doivent pas être déployées.

## 9. Résultats des expériences

| Étape | JUnit | Trivy | CodeQL | Résultat |
| --- | --- | --- | --- | --- |
| Version initiale (baseline) | 3/4 | Réussi sur baseline | Non configuré | Échec |
| Correction du rôle ADMIN | 4/4 | Réussi | Non configuré | Réussite |
| Ajout de Commons Text 1.9 | 4/4 | Échec : 1 CRITICAL | Non configuré | Échec |
| Suppression de Commons Text | 4/4 | Réussi | Non configuré | Réussite |
| Régression (PR #2) | 3/4 | Échec | Réussi | Fusion bloquée |
| Version finale intégrée | 4/4 | Réussi | Réussi | Fusion effectuée |

La validation finale du 11 décembre 2026 est attestée par le [workflow DevSecOps](https://github.com/wijdane-ARB/devsecops-java/actions/runs/48883153234) et le [workflow CodeQL](https://github.com/wijdane-ARB/devsecops-java/actions/runs/48883152782), sur le commit `43703b1`. Le scan Trivy final a signalé zéro vulnérabilité bloquante dans le POM. Le dernier état des workflows est disponible dans les badges en haut de cette page.

**Limites :** certaines exécutions antérieures de Trivy ont signalé des vulnérabilités supplémentaires sur des dépendances transitives (Jackson, Tomcat et Spring Web MVC), avec des résultats variables entre exécutions. La cause exacte de cette variation n’a pas été établie. Le succès des derniers contrôles ne démontre donc pas l’absence de toute vulnérabilité. La version Spring Boot fournie dans le TP a été conservée ; une revue des avis de sécurité, des mises à jour et de la reproductibilité du scan est nécessaire avant toute mise en production. De même, un job CodeQL réussi ne signifie pas à lui seul qu’aucune alerte n’existe.

## 10. Structure du dépôt et preuves

```text
devsecops-java/
├── .github/workflows/
│   ├── devsecops.yml
│   └── codeql.yml
├── src/
│   ├── main/java/ma/enset/devsecops/
│   │   ├── ApiController.java
│   │   ├── DevsecopsApplication.java
│   │   └── SecurityConfig.java
│   └── test/java/ma/enset/devsecops/
│       └── ApiSecurityTest.java
├── captures/
│   ├── 01_environnement.png ... 66_alertes_main.png
│   └── index.csv
├── .gitignore
├── pom.xml
└── README.md
```

Les **66 captures d’écran** sont disponibles dans [`captures/`](captures/) avec leur [index CSV](captures/index.csv).

### Preuves principales

| Étape | Capture |
| --- | --- |
| Environnement Java / Maven / Git | [01](captures/01_environnement.png) |
| Échec initial du contrôle d’accès | [09](captures/09_assertion_initiale.png) |
| Détection de la CVE par Trivy | [18](captures/18_trivy_cve.png) |
| Blocage de la régression | [49](captures/49_merge_bloque.png) |
| Réponse REST publique (200) | [55](captures/55_endpoint_public.png) |
| Réponse REST sans authentification (401) | [56](captures/56_endpoint_admin.png) |
| Fusion de la correction | [60](captures/60_pr_correction_fusionnee.png) |
| Pipeline DevSecOps final | [64](captures/64_devsecops_main.png) |
| CodeQL final | [65](captures/65_codeql_main.png) |

<details>
<summary>Afficher les captures de synthèse</summary>

**Détection de la dépendance vulnérable**

![Trivy détecte CVE-2022-42889](captures/18_trivy_cve.png)

**Blocage de la fusion de la régression**

![Security Gates : fusion bloquée](captures/49_merge_bloque.png)

**Pipeline final**

![DevSecOps final sur main](captures/64_devsecops_main.png)

</details>

## Conclusion

L’atelier démontre l’intérêt de la combinaison des tests de sécurité, de la SCA, de la recherche de secrets, de la SAST et des règles de protection des branches. L’échec d’un contrôle obligatoire empêche l’intégration de la régression, tandis que la version corrigée a été intégrée après validation. La surveillance des dépendances et la vérification régulière des contrôles restent indispensables.

---

**Wijdane AARROUB** · Master SDIA · ENSET Mohammedia · 2026–2027
