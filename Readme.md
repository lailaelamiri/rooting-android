# Rapport de Lab — Android Rooting & Intégrité Système



---

## Étape 1 — Rooting de l'AVD

### Commandes exécutées

```bash
emulator -avd Pixel_6 -writable-system
adb root
adb remount
adb reboot
adb root
adb remount
```

### Résultats

```
adb shell id
→ uid=0(root) gid=0(root) groups=0(root)... context=u:r:su:s0

adb shell getprop ro.boot.verifiedbootstate
→ orange

adb shell "su -c id"
→ su: invalid uid/gid '-c'  (normal sur image Google APIs)
```
<img width="1830" height="803" alt="Screenshot 2026-04-25 110408" src="https://github.com/user-attachments/assets/a3d80c8a-669c-48a2-97e1-56a247547152" />

### Interprétation

- `uid=0(root)` : privilèges root obtenus avec succès
- `verifiedbootstate=orange` : verity désactivé, système modifiable
- `su -c` non disponible : comportement attendu sur émulateur Google APIs
- Preuve journalisée : `logcat_root_check.txt` (68 788 octets, 25/04/2026 11:03)

---

## Étape 2 — Fiche Périmètre

Sans périmètre défini, pas d'audit fiable. Cette fiche encadre le test et protège le testeur.

| Champ | Valeur |
|---|---|
| App + version | OWASP UnCrackable1 |
| Support | AVD Pixel_6, API 37, propre |
| Objectif | Comprendre rooting et impacts |
| Données | Fictives |
| Réseau | Test |

---

## Étape 3 — AVD Propre

- AVD utilisé : Pixel_6, API 37 (Google APIs PS16K x86_64)
- Lancé avec `-writable-system` depuis PowerShell
- Aucun compte personnel configuré
- Vérification : `adb devices` → `emulator-5554 device`

---

## Étape 4 — Installation de l'App de Test

```bash
adb install -t app\build\intermediates\apk\debug\app-debug.apk
# → Success

adb shell monkey -p owasp.mstg.uncrackable1 -c android.intent.category.LAUNCHER 1
# → Events injected: 1
```

<img width="1794" height="475" alt="image" src="https://github.com/user-attachments/assets/68fbda0f-fac0-4a61-940f-a2d1515d6813" />


App installée et lancée : OWASP UnCrackable1 (app de test de sécurité MSTG).

---

## Étape 5 — 3 Scénarios Répétables

| # | Action | Entrée exacte | Résultat observé |
|---|---|---|---|
| 1 | Lancer UnCrackable1 | — | Écran d'accueil avec champ "Enter the Secret String" |
| 2 | Saisir une chaîne fictive → VERIFY | `1234` | Dialog "Nope... That's not it. Try again." |
| 3 | Fermer le dialog | Appui sur OK | Retour à l'écran d'accueil |


---

## Étape 6 — Sécurité Android (résumé)

Source : https://source.android.com/docs/security

- **Sandboxing** : chaque application est isolée dans son propre processus avec un UID unique, l'empêchant d'accéder aux données des autres apps.
- **Modèle de permissions** : contrôle d'accès déclaratif aux ressources sensibles (caméra, contacts, localisation) — l'utilisateur doit accorder chaque permission.
- **Intégrité système** : les partitions système sont montées en lecture seule et vérifiées au démarrage pour empêcher les modifications non autorisées.

---

## Étape 7 — Verified Boot

Source : https://source.android.com/docs/security/features/verifiedboot

**Objectif principal** : garantir que le système qui démarre est exactement celui prévu par le fabricant, sans modification malveillante.

**Chain of trust (2 lignes)** : série de vérifications où chaque composant (bootloader → kernel → système) vérifie l'authenticité du suivant avant de lui faire confiance. Si un maillon est compromis, la chaîne s'arrête.

**Pourquoi l'intégrité au démarrage est critique** : un bootloader compromis annule toutes les protections ultérieures — c'est la porte d'entrée de toute la sécurité du système.

### Vérification AVD

```bash
adb shell getprop ro.boot.verifiedbootstate
→ orange
```

État orange = système modifié mais fonctionnel (attendu sur AVD rooté).

---

## Étape 8 — AVB (Android Verified Boot 2.0)

Source : https://source.android.com/docs/security/features/verifiedboot/avb

AVB ajoute une vérification cryptographique moderne de chaque partition au démarrage, indépendamment des autres. La protection anti-rollback empêche de revenir à une version ancienne du système contenant des failles connues — comme empêcher de remplacer une serrure moderne par un ancien modèle vulnérable.

### Propriétés AVB relevées

```bash
adb shell getprop ro.boot.veritymode       → enforcing
adb shell getprop ro.boot.vbmeta.device_state → (vide — non applicable sur émulateur)
adb shell getprop ro.boot.flash.locked     → (vide — non applicable sur émulateur)
adb shell getprop ro.debuggable            → 1 (image debug, normal sur AVD)
adb shell getprop ro.secure                → 1 (mode sécurisé actif)
```
<img width="1199" height="402" alt="image" src="https://github.com/user-attachments/assets/79124a24-7780-4f11-ad12-8a3e39a9fa49" />

---

## Étape 9 — Définition du Rooting

1. Root = accès aux privilèges super-utilisateur (uid=0) sur Android, équivalent de l'administrateur UNIX/Linux.
2. Cela modifie les protections système et invalide la chaîne de confiance établie par Verified Boot.
3. Utile en laboratoire pour observer des artefacts système normalement inaccessibles et analyser les comportements de sécurité des applications.
4. Risqué : nécessite un environnement isolé, une traçabilité complète et une remise à zéro après chaque test.

---

## Étape 10 — Intérêt du Lab (usage non opérationnel)

En labo autorisé uniquement, un environnement privilégié peut aider à :

- Observer des artefacts système normalement inaccessibles (fichiers /data, SharedPreferences, bases SQLite)
- Analyser le comportement runtime de l'application à bas niveau (traces système, appels natifs)
- Tester la robustesse du stockage face à un attaquant privilégié (ex. vérifier si les données sont chiffrées ou reposent uniquement sur la protection OS)


---

## Récapitulatif des Commandes Clés

```bash
# Lancer l'AVD en mode writable
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Pixel_6 -writable-system

# Root + remount
adb root
adb remount

# Vérifications root
adb shell id                                    # uid=0(root)
adb shell getprop ro.boot.verifiedbootstate     # orange

# Journalisation
adb logcat -d | Select-Object -Last 200 | Out-File logcat_root_check.txt
```

---

---

## Étape 11 — Matrice de Risques

| # | Risque | Description |
|---|---|---|
| 1 | Intégrité non garantie | Un système rooté peut produire des conclusions biaisées sur la sécurité réelle de l'application. |
| 2 | Surface d'attaque accrue | Si l'appareil sort du labo, il est exposé à des menaces externes difficiles à contrôler. |
| 3 | Données sensibles exposées | La présence de données réelles sur un AVD rooté entraîne un risque de violation de confidentialité. |
| 4 | Instabilité système | Un environnement rooté peut être instable, rendant les tests non reproductibles et les résultats incohérents. |
| 5 | Mélange comptes perso/test | Utiliser un compte personnel sur l'AVD de test expose à une fuite d'informations personnelles. |
| 6 | Mauvais nettoyage fin de séance | Ne pas wiper l'AVD laisse persister des données sensibles accessibles lors de la session suivante. |
| 7 | Réseau non isolé | Un réseau de test non cloisonné peut provoquer des effets involontaires sur des systèmes externes. |
| 8 | Traçabilité insuffisante | Sans logs ni captures, il est impossible de reproduire ou d'auditer les tests effectués. |

---

## Étape 12 — Mesures Défensives

| # | Mesure | Description |
|---|---|---|
| 1 | Réseau isolé | Utiliser un réseau dédié ou hors ligne pour éviter toute communication non contrôlée vers l'extérieur. |
| 2 | Données fictives uniquement | N'utiliser que des données de test inventées pour éliminer tout risque de fuite réelle. |
| 3 | AVD dédié | Réserver un AVD exclusivement aux tests de sécurité, jamais utilisé à des fins personnelles. |
| 4 | Snapshots ou wipe en fin de séance | Remettre l'AVD à zéro après chaque session pour ne laisser aucune trace exploitable. |
| 5 | Journal de configuration détaillé | Documenter chaque étape et configuration pour assurer la reproductibilité des tests. |
| 6 | Aucun compte personnel | Ne connecter aucun compte Google ou autre pour éviter tout mélange de données personnelles. |
| 7 | Contrôle strict des APK | N'installer que des APK connues et approuvées pour limiter les risques d'infection ou de fuite. |
| 8 | Horodatage + captures | Prendre des captures horodatées à chaque étape clé pour garantir une traçabilité complète. |

---

## Étape 13 — OWASP MASVS (2 exigences)

Source : https://mas.owasp.org/MASVS/

1. **STORAGE-1** : Les données sensibles (API keys, mots de passe, tokens) doivent être stockées de manière sécurisée à l'aide de fonctions de chiffrement appropriées — jamais en clair dans les SharedPreferences ou la base SQLite.

2. **NETWORK-1** : Les communications réseau doivent utiliser TLS avec une configuration correcte et vérifier les certificats serveur pour empêcher toute interception (attaque man-in-the-middle).

---

## Étape 14 — OWASP MASTG (2 idées de tests)

Source : https://mas.owasp.org/MASTG/

1. **Test stockage** : Avec les privilèges root, examiner `/data/data/[package_name]/shared_prefs/` pour vérifier si des informations sensibles (tokens, mots de passe) sont stockées en clair.

2. **Test logs** : Analyser les logs de l'application avec `adb logcat` pendant l'exécution pour détecter des fuites d'informations sensibles dans les traces de débogage.

---

## Étape 15 — Commandes de Rooting (Synthèse)

```bash
# Vérification de l'AVD
adb devices

# Root et remount
adb root
adb remount

# Vérifications
adb shell id
adb shell getprop ro.boot.veritymode
adb shell getprop ro.boot.vbmeta.device_state
adb shell "su -c id"

# Option permissive (si verity bloque)
adb disable-verity
adb reboot
adb remount

# Journalisation
adb logcat -d | tail -n 200 > logcat_root_check.txt

# Fastboot (device labo uniquement)
fastboot oem device-info
fastboot getvar avb_boot_state
fastboot boot magisk_patched.img    # Boot temporaire, pas de flash
```

---

## Étape 16 — Traçabilité : Fiche Environnement

| Champ | Valeur |
|---|---|
| Date | 25/04/2026 |
| Auteur | Étudiant — cours sécurité mobile |
| Support | AVD Pixel_6, API 37 (Google APIs PS16K x86_64) |
| Version Android | Android 14 (API 37) |
| App + version | OWASP UnCrackable1 |
| Scénario 1 | Lancer l'app → écran d'accueil visible |
| Scénario 2 | Saisir "1234" → VERIFY → "Nope... That's not it." |
| Scénario 3 | Appuyer OK → retour à l'écran d'accueil |
| Observations | uid=0(root) confirmé · verifiedbootstate=orange · overlayfs actif |
| Limites | su -c non disponible sur image Google APIs · vbmeta.device_state vide |
| Reset effectué | À effectuer en fin de séance (voir étape 17) |



---

## Étape 17 — Remise à Zéro AVD (obligatoire)

```bash
# Via commandes ADB
adb emu avd stop
# Puis dans Android Studio : Device Manager → Wipe Data
```
<img width="1095" height="72" alt="image" src="https://github.com/user-attachments/assets/76cbd6a6-f80e-48b0-b6ed-afb7152873cd" />

Via Android Studio : Device Manager → clic droit sur Pixel_6 → Wipe Data → confirmer.
<img width="682" height="403" alt="image" src="https://github.com/user-attachments/assets/11d84c60-bb4f-47d8-9c3a-33c044b3d505" />

---

## Étape 18 — Remise à Zéro Device Labo (si utilisé)

1. Paramètres système → Réinitialisation usine → Redémarrer
2. Vérifier l'absence de comptes, profils et certificats personnalisés
3. Preuve : capture de l'assistant de configuration initial

```bash
# Option fastboot (labo uniquement)
fastboot erase userdata
# Puis redémarrer
```

---


## Ressources

- Android Security : https://source.android.com/docs/security
- Verified Boot : https://source.android.com/docs/security/features/verifiedboot
- AVB : https://source.android.com/docs/security/features/verifiedboot/avb
- OWASP MASVS : https://mas.owasp.org/MASVS/
- OWASP MASTG : https://mas.owasp.org/MASTG/

---

