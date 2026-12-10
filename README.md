# Vejrlig-opdateringer

Signerede kodeopdateringer (kode-OTA) til Vejrlig til Windows. Her ligger kun den færdige kode,
aldrig kildekode eller nøgler.

- `windows/<runtime>/seneste.json`: den nyeste kode til de installationer, der er bygget med samme
  biblioteker (`runtime`), med signatur og en linje om, hvad der er ændret
- `windows/<runtime>/kode-N.jar`: koden. Appen bruger den kun, hvis Ed25519-signaturen passer til
  den offentlige nøgle, der er bygget ind i appen

Udgives med `./gradlew :desktop:udgivOta -Phvad="…"` fra Vejrlig-repoet.
