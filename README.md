# Ar-terrein

3D-terreinkaart (Terrein3D): gebied kiezen op een kaart (MGRS), daarna 3D met AHN-hoogtes, hoogtelijnen, bos, kenmerken, zichtbereik, meten, weer/zon/maan, AR op tafel en veld-AR, export naar GPX en STL.

Open `index.html` via GitHub Pages (https) zodat AR, camera en GPS werken.

## KamerScan

`kamerscan/` – scan een kamer met de camera (WebXR/ARCore): vloer, hoeken, plafondhoogte, deuren en ramen → 3D-model + plattegrond, export naar GLB/OBJ voor Blender. Open via GitHub Pages: `/kamerscan/`.

## Verkenner

`verkenner/` – realtime kaart in Skyrim-stijl (perkament, inkt, kompasbalk) met fog of war: alleen waar je met GPS bent geweest trekt de mist op. Plekken (dorpen, hunebedden, molens, heuvels…) worden "ontdekt", met dagboek en statistieken. Kaartdata: © OpenStreetMap-bijdragers via Overpass. Open via GitHub Pages: `/verkenner/`.

## NFC Lezer & Schrijver

`nfc/` – lees en beschrijf NFC-passen en -tags met je telefoon (Web NFC, Chrome op Android). Lezen: serienummer (UID) als hex, omgedraaid en decimaal (incl. 10-cijferig) plus de inhoud van de tag, met geschiedenis, namen en CSV-export. Schrijven: link, tekst, wifi, Home Assistant-tag, contact, telefoon, sms, e-mail of locatie, met snelkeuzes, groottecheck, leegmaken, inhoud kopiëren en optioneel vergrendelen. Wallet: gescande passen bewaren met naam, soort, kleur, foto, notitie en streepjescode; herkent passen bij het scannen; back-up als JSON. Open via GitHub Pages: `/nfc/`.
