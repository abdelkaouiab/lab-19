# 🐍 Snake APK Root Detection Bypass – Reverse Engineering Lab

Ce projet montre le processus complet de modification d’une application Android (`snake.apk`) afin de contourner la détection Root, reconstruire l’APK, le signer, l’installer puis exécuter l’activité vulnérable.

---

# 📁 Structure du projet

```bash
snake_smali/
images/
README.md
snake_patched.apk
```

Les captures d’écran sont stockées dans le dossier :

```bash
images/
```

---

# 🧩 Étape 1 — Décompilation de l’APK

Décompilation de l’application avec Apktool pour obtenir les fichiers Smali.

Commande utilisée :

```bash
apktool d /Users/abdelkaouiabaoubida/Downloads/snake.apk -o snake_smali
```

Résultat :

- Extraction des ressources
- Décodage du Manifest
- Génération des fichiers Smali

![Step1](images/1.png)

---

# 🧩 Étape 2 — Patch de la méthode `isDeviceRooted()`

Recherche de la méthode responsable de la détection Root.

Méthode trouvée :

```java
isDeviceRooted(Context)
```

Patch appliqué :

```smali
const/4 v0, 0x0
return v0
```

Cela force la méthode à toujours retourner `false`.

![Step2](images/2.png)

---

# 🧩 Étape 3 — Suppression du bloc d’arrêt Root

Dans `onCreate()`, l’application quittait automatiquement si Root détecté.

Patch appliqué :

- Suppression du `if-eqz`
- Forçage du saut vers `cond_0`

Objectif :

- Empêcher la fermeture automatique de l’application.

![Step3](images/3.png)

---

# 🧩 Étape 4 — Patch de `checkForDangerousBinaries()`

Méthode responsable de la recherche de binaires dangereux.

Patch :

```smali
const/4 v0, 0x0
return v0
```

Résultat :

- Désactivation complète de cette vérification.

![Step4](images/4.png)

---

# 🧩 Étape 5 — Patch de `checkForWritableSystem()`

Détection d’un système modifiable.

Patch :

```smali
const/4 v0, 0x0
return v0
```

Résultat :

- Bypass de la vérification système writable.

![Step5](images/5.png)

---

# 🧩 Étape 6 — Reconstruction de l’APK

Compilation du projet Smali modifié.

Commande :

```bash
apktool b snake_smali -o snake_patched.apk
```

Résultat :

- APK reconstruit avec succès.

![Step6](images/6.jpeg)

---

# 🧩 Étape 7 — Signature de l’APK

Signature du nouvel APK avec Uber APK Signer.

Commande :

```bash
java -jar uber-apk-signer-1.3.0.jar --apks ~/Desktop/snake_patched.apk
```

Résultat :

- Zipalign success
- Signature verified

![Step7](images/7.png)

---

# 🧩 Étape 8 — Installation APK Original

Installation de l’APK d’origine.

Commande :

```bash
adb install -r /Users/abdelkaouiabaoubida/Downloads/snake.apk
```

Résultat :

```bash
Success
```

![Step8](images/8.png)

---

# 🧩 Étape 9 — Installation APK Patché

Suppression puis installation de l’APK modifié.

Commandes :

```bash
adb uninstall com.pwnsec.snake
adb install ~/Desktop/snake_patched-aligned-debugSigned.apk
```

Résultat :

- APK patché installé correctement.

![Step9](images/9.png)

---

# 🧩 Étape 10 — Création du fichier YAML

Création du dossier et du fichier nécessaire au challenge.

Commandes :

```bash
adb shell mkdir -p /sdcard/Snake
nano ~/Desktop/Skull_Face.yml
adb push ~/Desktop/Skull_Face.yml /sdcard/Snake/Skull_Face.yml
```

Vérification :

```bash
adb shell ls /sdcard/Snake
```

Résultat :

- Fichier présent dans le stockage.

![Step10](images/10.png)

---

# 🧩 Étape 11 — Lancement de l’activité vulnérable

Exécution manuelle de l’activité avec paramètres Intent.

Commande :

```bash
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

Résultat :

- L’application démarre avec l’extra Intent.

![Step11](images/11.png)

---

# ✅ Résultat Final

Après modification :

- Root Detection bypassée
- APK reconstruit
- APK signé
- Application patchée installée
- Payload YAML injecté
- Activity exécutée manuellement

---

# 🛠️ Outils Utilisés

- Apktool
- Uber APK Signer
- ADB
- Android Emulator
- Smali Editing
- Nano
- Reverse Engineering Android

---

# 📚 Concepts appris

- Reverse Engineering Android
- Smali Patching
- Root Detection Bypass
- APK Signing
- Intent Injection
- ADB Interaction
- APK Rebuilding
