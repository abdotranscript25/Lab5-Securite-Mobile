# LAB 5 : Reverse Engineering de UnCrackable Level 2

## 📌 Objectif du lab

Analyser une application Android qui cache sa logique de vérification dans une **bibliothèque native** (`.so`). Apprendre à utiliser **Ghidra** pour reverse engineer du code C/C++ et retrouver un secret caché.

---

## 🎯 Ce que nous avons appris

| Concept | Définition |
|---------|-------------|
| **JNI (Java Native Interface)** | Pont entre Java et le code natif (C/C++) |
| **Bibliothèque native (.so)** | Fichier compilé contenant du code C/C++ |
| **System.loadLibrary("foo")** | Charge la bibliothèque `libfoo.so` |
| **native** | Mot-clé Java pour une méthode implémentée en C/C++ |
| **Ghidra** | Outil de reverse engineering (développé par la NSA) |
| **strncmp** | Fonction C qui compare deux chaînes |
| **Little-endian** | Stockage des bytes en ordre inversé |

---

## 🛠️ Outils utilisés

| Outil | Rôle |
|-------|------|
| **JADX GUI** | Décompilation du code Java |
| **unzip** | Extraction des fichiers de l'APK |
| **Ghidra** | Analyse de la bibliothèque native `libfoo.so` |
| **Python** | Décodage du secret |

---

## 🔍 Démarche d'analyse

### Étape 1 : Observation de l'application

L'application affiche une interface avec un champ de texte et un bouton "Verify".  
Des valeurs incorrectes (ex: "test") produisent un message d'erreur.

### Étape 2 : Décompilation avec JADX

**MainActivity.java** :
```java
public void verify(View view) {
    String input = ((EditText) findViewById(R.id.edit_text)).getText().toString();
    if (this.m.a(input)) {
        // Succès
    }
}
```
**CodeCheck.java** :

```java
public class CodeCheck {
    static {
        System.loadLibrary("foo");
    }
    public boolean a(String str) {
        return bar(str);
    }
    private native boolean bar(String str);
}

```
### Étape 3 : Extraction de libfoo.so

```bash
unzip UnCrackable-Level2.apk -d extracted/
cp extracted/lib/x86/libfoo.so /home/mobexler/
```

### Étape 4 : Analyse avec Ghidra

Dans Ghidra, recherche de la fonction JNI : `Java_sg_vantagepoint_uncrackable2_CodeCheck_bar`

### Étape 5 : Le code décompilé

```c
local_30 = 0x6e616854;    // "Tha" (little-endian)
local_2c = 0x6620736b;    // "ks f"
local_28 = 0x6120726f;    // "or a"
local_24 = 0x74206c6c;    // "ll t"
local_20 = 0x6568;        // "he"
local_1e = 0x73696620;    // " fis"
local_1a = 0x68;          // "h"

if (iVar1 == 0x17) {  // 23 caractères
    iVar1 = strncmp(__s1, (char *)&local_30, 0x17);
}

```

### Étape 6 : Décodage du secret

Les valeurs hexadécimales sont en **little-endian** (à lire à l'envers) :

| Hexadécimal | Bytes inversés | Caractères |
|-------------|----------------|------------|
| `0x6e616854` | `54 68 61 6E` | `Than` |
| `0x6620736b` | `6B 73 20 66` | `ks f` |
| `0x6120726f` | `6F 72 20 61` | `or a` |
| `0x74206c6c` | `6C 6C 20 74` | `ll t` |
| `0x6568` | `68 65` | `he` |
| `0x73696620` | `20 66 69 73` | ` fis` |
| `0x68` | `68` | `h` |

**Assemblage :** `Thanks for all the fish`


## 📸 Screenshots

| # | Description |
|---|-------------|
| <img width="1136" height="367" alt="Etap2_2" src="https://github.com/user-attachments/assets/6568bd36-b1f7-498c-9004-eb8a1d1bf8e1" />| MainActivity dans JADX |
| <img width="775" height="585" alt="Etap2_3" src="https://github.com/user-attachments/assets/fef1ecac-9607-4cf8-8634-3f464da7598e" />| CodeCheck avec loadLibrary |
| <img width="737" height="492" alt="Partie4" src="https://github.com/user-attachments/assets/b3bb1341-2616-4fec-b33d-09c36de43245" />| Extraction de libfoo.so |
|  <img width="636" height="638" alt="Partie5_3" src="https://github.com/user-attachments/assets/a082dfc0-4238-4ff0-a3eb-e9899e5e3272" />| Ghidra - Fonction JNI trouvée / Ghidra - Code décompilé |
| <img width="436" height="227" alt="Partie5_4" src="https://github.com/user-attachments/assets/0197241d-97b9-476d-87d8-28d1af44fccf" />| Décodage hexadécimal / Validation du secret |


## 👤 Auteur

**El Hachimi Abdelhamid**  
Date : 2026-04-20  
Cours : Sécurité des applications mobiles
