# Changelog – 404 World Not Found (Alpha)

Formatet följer [Keep a Changelog](https://keepachangelog.com/sv/1.1.0/) och versionerna följer
[Semantic Versioning](https://semver.org/lang/sv/).

## [0.35.0] – 2026-12-02

### Ändrat
- Inventariets 3D-vy har en dynamisk kamera på mobil och dator. Den anpassar sig efter Scoutens totala höjd och
  bredd inklusive all utrustning och zoomar automatiskt ut när utrustningen är större. Ingen del klipps, i någon
  rotationsvinkel.
- Mobil: Scout fyller cirka 87–90 % av höjden i sin visningsyta (tidigare cirka 26 %). Utrustningsplatserna ligger
  kvar på sidorna i smalare kolumner (layout A). Scout och alla platser syns utan att man behöver scrolla, även på
  låga skärmar.
- Dator: samma storlek som tidigare (cirka 82 % av höjden), nu med automatisk utzoomning för större utrustning.
- Equip och Unequip stänger utrustningsfönstret direkt efter valet. Krysset stänger fönstret utan att något ändras.

### Snabbare laddning
- Scout-modellerna har optimerade texturer: M 15,0 → 4,1 MB, F 48,8 → 4,1 MB. Geometrin är oförändrad.
- Karaktärsvalets 3D-förhandsvisningar laddas först när valskärmen visas.
- Utrustningen hämtas parallellt med Scouten.
- Vald Scout och buren utrustning förladdas när sidan är ledig.
- Ett nytt försök görs om en 3D-fil inte kan hämtas.

## [0.34.1] – 2026-12-02

### Ändrat
- Sex Common-utrustningsdelar har optimerade texturer (JPEG, kvalitet 90, full upplösning 2048 px):
  Shoulders, Chest, Gloves, Legs, Wristbands och Cape. Goggles är oförändrad.
- Utrustningen laddar 11,3 MB i stället för 36,5 MB (−69 %).
- Geometri, nodnamn, UV, material och placeringar är oförändrade.

## [0.34.0] – 2026-12-01

### Tillagt
- Separata placeringar av all Common-utrustning för Scout SC-01(M) och SC-01(F).

## [0.33.1] – 2026-11-25

### Rättat
- Buggrättningar i utrustningssystemet.
- Common Cape (`Cape_Common_01.glb`) tillagd.

[0.35.0]: https://github.com/404Lostworld/404-alpha/compare/v0.34.1...v0.35.0
[0.34.1]: https://github.com/404Lostworld/404-alpha/compare/v0.34.0...v0.34.1
[0.34.0]: https://github.com/404Lostworld/404-alpha/compare/v0.33.1...v0.34.0
[0.33.1]: https://github.com/404Lostworld/404-alpha/releases/tag/v0.33.1
