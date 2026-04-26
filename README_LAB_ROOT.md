# LAB — Analyse d'environnement rooté Android : impact et bonnes pratiques

## Objectif

Nous avons mis en place un environnement Android rooté sur émulateur (AVD) afin d'observer l'impact du rooting sur les mécanismes de sécurité du système, analyser les protections au démarrage (Verified Boot), et identifier les risques associés à un tel environnement de test.

**Périmètre :**
- Support : AVD de laboratoire (Android Studio)
- Application : app-debug.apk (version de test)
- Données : fictives uniquement
- Réseau : environnement isolé
- Objectif : comprendre le rooting et ses impacts sécurité

---

## Outils utilisés

- `adb` — communication avec l'émulateur
- Android Studio Device Manager — gestion de l'AVD
- `adb logcat` — journalisation système

---

## Ce que nous avons fait

### 1. Préparation de l'AVD

Nous avons démarré un AVD propre via Android Studio Device Manager, vérifié l'absence de tout compte personnel, puis confirmé la détection par ADB :

```bash
adb devices   # → émulateur listé en état "device"
```

### 2. Rooting de l'émulateur

Nous avons activé les privilèges root sur l'émulateur et remonté la partition système en lecture/écriture :

```bash
emulator -avd NOM_AVD -writable-system
adb root        # démarre le serveur ADB en mode root
adb remount     # monte /system en lecture/écriture
```

Vérifications effectuées :

```bash
adb shell id
# → uid=0(root)

adb shell getprop ro.boot.verifiedbootstate
# → orange (intégrité non garantie)

adb shell getprop ro.boot.veritymode
adb shell "su -c id"
```

Nous avons exporté les logs système comme preuve :

```bash
adb logcat -d | tail -n 200 > logcat_root_check.txt
```

### 3. Installation et scénarios de test

Nous avons installé l'application de test et exécuté 3 scénarios simples et répétables :

```bash
adb install app-debug.apk
```

1. Ouverture de l'écran d'accueil
2. Navigation vers une fonctionnalité principale
3. Consultation d'un élément de détail

### 4. Verified Boot — observations

Nous avons interrogé l'état du Verified Boot sur l'émulateur rooté et observé le passage de l'état `green` (système signé et intègre) à `orange` (système modifié).

**Résumé Verified Boot :**
- **Objectif :** garantir que le système qui démarre est celui prévu par le fabricant, sans modification malveillante
- **Chain of trust :** chaque composant au démarrage vérifie l'authenticité du suivant avant de lui faire confiance, du bootloader jusqu'au noyau
- **Pourquoi c'est critique :** si le démarrage est compromis, toutes les protections applicatives peuvent être contournées

### 5. Remise à zéro (obligatoire)

En fin de séance, nous avons réinitialisé l'AVD pour supprimer tout artefact de test :

```bash
adb emu avd wipe-data
```

L'écran d'assistant initial d'Android au redémarrage confirme la remise à zéro.

---

## Définition du rooting (4 phrases)

Le rooting consiste à obtenir les privilèges super-utilisateur (`uid=0`) sur un système Android, équivalent à l'accès administrateur complet. Cela permet d'accéder à des zones normalement protégées du système de fichiers et de modifier le comportement du système. En laboratoire, cela est utile pour observer des artefacts système inaccessibles en fonctionnement normal et tester la robustesse du stockage. Ce type d'environnement est risqué et nécessite un isolement strict, une traçabilité complète et une remise à zéro en fin de séance.

---

## Matrice risques / mesures défensives

| # | Risque | Mesure défensive |
|---|---|---|
| 1 | Intégrité non garantie → conclusions biaisées | Documenter l'état rooté dans toutes les conclusions |
| 2 | Surface d'attaque accrue si l'appareil sort du labo | AVD/device strictement dédié, jamais sorti du périmètre |
| 3 | Données sensibles exposées si présentes | Utiliser uniquement des données fictives |
| 4 | Instabilité système → tests non reproductibles | Snapshots AVD avant chaque séance |
| 5 | Mélange comptes perso/test | Aucun compte personnel sur l'AVD |
| 6 | Mauvais nettoyage fin de séance | Wipe obligatoire documenté avec preuve |
| 7 | Réseau non isolé → effets involontaires | Réseau de labo isolé uniquement |
| 8 | Traçabilité insuffisante | Journal horodaté + captures à chaque étape |

---

## Références OWASP

**MASVS — 2 exigences retenues :**
- **STORAGE-1 :** Les données sensibles (API keys, tokens, mots de passe) doivent être stockées de manière chiffrée, en utilisant les mécanismes sécurisés fournis par Android (Android Keystore).
- **NETWORK-1 :** Les communications réseau doivent utiliser TLS correctement configuré avec vérification des certificats, sans accepter de certificats auto-signés en production.

**MASTG — 2 idées de tests :**
1. Examiner le contenu de `/data/data/[package]/shared_prefs/` pour vérifier l'absence d'informations sensibles stockées en clair.
2. Analyser les logs avec `adb logcat` pendant l'utilisation de l'application pour détecter des fuites de tokens, mots de passe ou données personnelles.

---

## Checklist de fin de séance

- [x] Logs exportés (`logcat_root_check.txt`)
- [x] Aucun compte personnel utilisé
- [x] Aucune donnée réelle introduite
- [x] AVD wiped — écran assistant initial confirmé
- [x] Rapport produit avec captures des commandes clés

---

## Conclusion

Ce lab nous a permis de comprendre concrètement l'impact du rooting sur un environnement Android : passage du Verified Boot en état `orange`, accès à la partition système, et exposition des données applicatives. Nous avons également identifié les 8 risques principaux d'un tel environnement et les mesures défensives correspondantes. La rigueur du périmètre (données fictives, réseau isolé, wipe final) est la condition indispensable à la validité des observations.
