# Verifying your download / Verificar la descarga

Test builds are not signed by Apple or Google yet. To be sure the file you got is exactly the one published here, compare its SHA-256 fingerprint.
Las versiones de pruebas aún no están firmadas por Apple ni Google. Para asegurarte de que el archivo es exactamente el publicado aquí, compara su huella SHA-256.

| File / Archivo | Version | SHA-256 |
|---|---|---|
| `WattBoard-Mac-pruebas.zip` (macOS 14+) | 1.0 test · 15 Oct 2026 | `c9cf8a223a038722dc372ce7d1d5d848c1c441e3e30cfe255853c418cd99c0cb` |
| `Wattboard-35-1.5.2-firmado.apk` (Android) | 1.5.2 · 29 Oct 2026 | `a44f7ab762c7c1f2a7227a4fbfb1dd005b2321bb64f658282c5527c887a3fc1c` |
| `Wattboard-36-1.5.3-firmado.apk` (Android) | 1.5.3 · 9 Nov 2026 | `279e0c1984019bee56dfde13369101013a13211373d7a1d84cb60c8fad1cd5dd` |
| `Wattboard-37-1.5.4-firmado.apk` (Android) | 1.5.4 · 9 Nov 2026 | `74834c92097dfd6a51150182db6574f76b29131618f9e30d4c13e471ace3ed17` |
| `Wattboard-38-1.5.5-firmado.apk` (Android) | 1.5.5 · 11 Nov 2026 | `26dea1848a1408a137c9b3068d8251be6f593b87383509344dfbf8e21a0343e2` |
| `Wattboard-39-1.5.6-firmado.apk` (Android) | 1.5.6 · 12 Nov 2026 | `bf3f988e975a032ba8d5ca4494a01f60d2be4697c9bfbe452c14be87ee463f1b` |
| `Wattboard-40-1.6-firmado.apk` (Android) | 1.6 · 18 Nov 2026 | `d9bf8520b00d87f5646d75389454a04517cec5c42d327719855f7444a8cbf7da` |
| `Wattboard-41-1.6.1-firmado.apk` (Android) | 1.6.1 · 19 Nov 2026 | `ff8ccaa2ca6ffbb12d43e6eaad98692389768328fe1ca0f89add09dca1499e88` |
| `Wattboard-42-1.6.2-firmado.apk` (Android) | 1.6.2 · 20 Nov 2026 | `1c8f453ea7498f6febc78dde40a25291245f325ee82ccc721a84e1eaa5e9b06d` |
| `Wattboard-43-1.7-firmado.apk` (Android) | 1.7 · 21 Nov 2026 | `9ec2d5a8cfbc35c69169c970edad03167ee225eb81a994a0ed18029840160531` |
| `Wattboard-44-1.8-firmado.apk` (Android) | 1.8 · 21 Nov 2026 | `1a649409400593b0cb34eab1588fbe557b5dbb8f4769141a3daec8b3cbc51b19` |
| `Wattboard-45-1.8.2-firmado.apk` (Android) | 1.8.2 · 23 Nov 2026 | `33eda1ffaa4e8681cb6226a4f005082daf66397bd960e736a34c2c9e7e3ffc72` |
| `Wattboard-46-1.9.1-firmado.apk` (Android) | 1.9.1 · 24 Nov 2026 | `c1862cec65bbce91a132b37b13eefa6fc2f65ad223ad57398cdab70266f7716f` |
| `Wattboard-47-1.9.2-firmado.apk` (Android) | 1.9.2 · 28 Nov 2026 | `0afd8a680bf40549ac1967ec624c69b6a8ecc8e5bd66c19006dfd432e1c35764` |
| `Wattboard-48-1.10-firmado.apk` (Android) | 1.10 · 11 Dec 2026 | `833b7cfdf6fa3c276edd6e6b51d6b12ea089bb5bbb6afb1ab1a999b792eb08c6` |

## macOS
Open Terminal and run / Abre Terminal y escribe:

```bash
shasum -a 256 ~/Downloads/WattBoard-Mac-pruebas.zip
```

## Linux / Windows
```bash
sha256sum WattBoard-Mac-pruebas.zip
```
Windows PowerShell: `Get-FileHash .\WattBoard-Mac-pruebas.zip -Algorithm SHA256`

## Android
Same idea, with the `.apk` file / Misma idea, con el archivo `.apk`:
```bash
shasum -a 256 ~/Downloads/Wattboard-35-1.5.2-firmado.apk
```
Windows PowerShell: `Get-FileHash .\Wattboard-35-1.5.2-firmado.apk -Algorithm SHA256`

The result must match the table exactly. If it does not, **do not open the file** and write to wattboardapp@gmail.com.
El resultado debe coincidir exactamente con la tabla. Si no coincide, **no abras el archivo** y escribe a wattboardapp@gmail.com.

The fingerprint proves the file was not altered after publishing; it does not replace Apple/Google signing, which will come with the store releases.
La huella demuestra que el archivo no se alteró tras publicarse; no sustituye a la firma de Apple/Google, que llegará con las versiones de las tiendas.
