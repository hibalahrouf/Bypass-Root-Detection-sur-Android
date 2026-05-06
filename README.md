#  Root Detection Bypass — RootBeer Sample

Bypass de la détection root sur Android via instrumentation dynamique.  
Trois approches explorées : **Medusa**, **Objection** et **Frida pur**.

---

## ⚙️ Environnement

| Outil | Version |
|-------|---------|
| Python | 3.14.3 |
| pip | 26.0.1 |
| ADB | 1.0.41 |
| Frida | 17.9.1 |
| Objection | 1.12.4 |
| Android Emulator | API 11 |

![Environnement](./images/1.png)

---

## 🧩 Lab 1 — Medusa

Medusa est un framework modulaire au-dessus de Frida. Il propose des "recettes" prêtes à l'emploi, sans avoir à écrire de code.

Pour RootBeer, on charge le module `rootbeer_detection_bypass` depuis la console Medusa.

**Résultat :** le bypass Java passe. Le flag SELinux reste rouge et nécessite une intervention manuelle via ADB pour forcer l'état Enforcing.

![Medusa Setup](./images/12.png)

---

## 🐚 Lab 2 — Objection

Objection transforme Frida en shell interactif. On peut explorer la mémoire en live, lister les classes/méthodes et poser des hooks à la volée.

### Lancement en mode Spawn

```bash
objection -g com.scottyab.rootbeer.sample explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable"
```

La commande `android root disable` pose automatiquement des dizaines de hooks en une seule instruction. On injecte au **Spawn** pour être présent avant même le premier check.

![Objection Shell](./images/3.png)

**Résultat :** tous les checks RootBeer passent au vert, y compris SELinux.

![Objection 100%](./images/5.png)

### Bonus — Traçage des appels natifs

`frida-trace` permet d'isoler les appels à `fopen` et de confirmer que l'app essaie d'ouvrir des fichiers système (`/sbin/su`, `/system/bin/busybox`…) pour détecter le root.

---

## 🔧 Lab 3 — Frida Pur

Le lab le plus technique : on écrit ses propres scripts JS pour comprendre ce que font Medusa et Objection sous le capot.

### `bypass_root_basic.js` — Hooks Java

On écrase les méthodes de la lib RootBeer avec `.overload()` pour gérer toutes les signatures.

```javascript
Java.perform(function() {
    var RootBeer = Java.use('com.scottyab.rootbeer.RootBeer');
    var Build = Java.use('android.os.Build');
    var Runtime = Java.use('java.lang.Runtime');
    var SystemProperties = Java.use('android.os.SystemProperties');
    var File = Java.use('java.io.File');

    console.log('[*] MEGA-COMBINED BYPASS STARTING...');

    // Toutes les méthodes de détection forcées à false
    var methods = [
        'detectTestKeys', 'detectRootManagementApps', 'detectPotentiallyDangerousApps',
        'detectRootCloakingApps', 'checkForBinary', 'checkForSuBinary',
        'checkForDangerousProps', 'checkForRWPaths', 'checkSuExists', 'isRooted'
    ];
    methods.forEach(function(m) {
        try {
            RootBeer[m].overload().implementation = function() { return false; };
            RootBeer[m].overload('java.lang.String').implementation = function(s) { return false; };
        } catch(e) {}
    });

    // Build.TAGS -> release-keys (pour TestKeys)
    try { Build.TAGS.value = "release-keys"; } catch(e) {}

    // SystemProperties -> neutralise debuggable/tags/secure
    SystemProperties.get.overload('java.lang.String').implementation = function(name) {
        if (name.includes("debuggable") || name.includes("tags")) return "0";
        if (name.includes("secure")) return "1";
        return this.get(name);
    };

    // Runtime.exec -> bloque les commandes su/busybox/getprop
    Runtime.exec.overload('java.lang.String').implementation = function(cmd) {
        if (cmd.includes("getprop") || cmd.includes("su") || cmd.includes("busybox")) {
            console.log('[+] Blocked Runtime.exec: ' + cmd);
            return this.exec("echo release-keys");
        }
        return this.exec(cmd);
    };

    // File.exists -> su et busybox retournent false
    File.exists.implementation = function() {
        var name = this.getName();
        if (name === "su" || name === "busybox") return false;
        return this.exists();
    };

    console.log('[+] ALL HOOKS INSTALLED - 100% GREEN TARGETED !');
});
```

![Script bypass_root_basic.js](./images/4.png)

```bash
frida -U -f com.scottyab.rootbeer.sample -l bypass_root_basic.js
```

![Frida injection](./images/6.png)

---

### `bypass_native.js` — Bypass du check natif

RootBeer utilise aussi du code natif (`RootBeerNative`). On l'intercepte côté Java avant qu'il ne s'exécute.

```javascript
Java.perform(function() {
    console.log('[*] Tentative de bypass du code natif via Java...');
    try {
        var RootBeerNative = Java.use('com.scottyab.rootbeer.RootBeerNative');
        RootBeerNative.checkForRoot.implementation = function() {
            console.log('[+] Appel natif checkForRoot intercepté -> Retourne 0');
            return 0;
        };
        console.log('[+] Bypass natif installé avec succès !');
    } catch(e) {
        console.log('[-] RootBeerNative introuvable : ' + e);
    }
});
```

```bash
# Injection des deux scripts en même temps
frida -U -f com.scottyab.rootbeer.sample -l bypass_root_basic.js -l bypass_native.js
```

![Frida double bypass](./images/7.png)

**Résultat final : NOT ROOTED sur tous les checks ✅**

![Résultat final](./images/8.png)

---

## 📊 Comparaison des outils

| Outil | Pour | Contre | Quand l'utiliser |
|-------|------|--------|-----------------|
| **Medusa** | Rapide, zéro code | Peu de contrôle | Analyse de masse rapide |
| **Objection** | Exploration live, puissant | Scripts pré-écrits fixes | Pentest applicatif |
| **Frida pur** | Contrôle total, bypass sur mesure | Courbe d'apprentissage | Recherche / reverse avancé |

---

