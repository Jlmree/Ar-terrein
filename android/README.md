# Terrein3D – Android-app

Deze map bevat een kleine Android-app (Trusted Web Activity) die de 3D-terreinkaart
van https://jlmree.github.io/Ar-terrein/ opent in Chrome-modus: camera, GPS en AR werken
zoals in de browser, en elke update van de website is direct in de app zichtbaar.

GitHub Actions bouwt de APK bij elke wijziging in `android/` (of handmatig via
*Actions → Android APK → Run workflow*) en zet hem als Release online.

## Automatisch updaten
Installeer **Obtainium** en voeg `https://github.com/Jlmree/Ar-terrein` toe.

## Adresbalk weghalen (optioneel)
Maak een repo `jlmree.github.io` met het bestand `.well-known/assetlinks.json`:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "nl.jlmree.terrein3d",
    "sha256_cert_fingerprints": ["98:47:B8:2F:05:EF:1B:95:F5:62:DB:1E:A7:48:64:EC:DD:4F:20:38:F8:A5:96:47:F9:D3:A8:32:40:98:9D:55"]
  }
}]
```
Zet daarnaast een leeg `.nojekyll`-bestand in die repo, anders serveert GitHub Pages de map `.well-known` niet.
