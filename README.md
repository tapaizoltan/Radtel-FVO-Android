
# Radtel VFO – Android HF Controller (en/hu)

![Android](https://img.shields.io/badge/Android-13-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin)
![Ferrite](https://img.shields.io/badge/Ferrite-0.9.16-orange)
![Bluetooth](https://img.shields.io/badge/Bluetooth-BLE-0082FC?logo=bluetooth)
![Version](https://img.shields.io/badge/Version-0.1.2-blue)
![RX Only](https://img.shields.io/badge/Mode-RX%20Only-green)

## About the Project

**Radtel VFO** is a native Android application designed 
for wireless control of the HF receive mode of the 
**Radtel RT-950 Pro** handheld radio.

The application communicates directly with the radio 
running Ferrite firmware via Bluetooth Low Energy (BLE). 
Its modern, touch-sensitive virtual VFO tuning knob 
allows users to tune the radio and adjust its reception 
parameters.

No intermediary device, computer, internet connection, 
or external server is required.

<p align="center">
  <img src="img/radtel_vfo.png" width="350" alt="Radtel VFO Android application">
</p>

## Compatibility

The application was specifically developed for Android 13 
and Ferrite 0.9.16 firmware.

| Parameter | Tested Configuration |
|---|---|
| Radio | Radtel RT-950 Pro |
| Firmware | Ferrite 0.9.16 |
| Android Device | UNIWA W999 |
| Operating System | Android 13 |
| Communication | Bluetooth Low Energy (BLE) |
| Radio Mode | HF Mode |
| Application Version | 0.1.2-compat |
| Physical Hardware Test | Successful |

> [!IMPORTANT]
> The application has so far been tested exclusively 
> on a UNIWA W999 device running Android 13, connected 
> to a Radtel RT-950 Pro radio running Ferrite 0.9.16.
>
> Compatibility with other Android devices, Android 
> versions, radio models, and Ferrite firmware versions 
> has not yet been verified.

## Key Features

### Virtual VFO Tuning Knob

- Circular, touch-sensitive user interface.
- Clockwise and counterclockwise tuning.
- Operation similar to the radio's physical rotary encoder.
- Continuous 360-degree rotation.
- Adjustable rotation sensitivity.
- 24, 36, 48, or 72 virtual detents per revolution.
- Speed-dependent tuning acceleration.
- Optional haptic feedback.

### HF Reception Control

- Direct frequency input.
- Frequency range: 150 kHz – 63.99999 MHz.
- Selection of predefined frequency bands.
- Adjustable tuning step.
- Receive bandwidth and filter selection.
- AM, USB, LSB, CW, and FM modes, depending on 
  the capabilities of the radio and the selected frequency.

### Live Radio Status

The application uses the Ferrite Live View protocol 
to display the current radio status:

- Current receive frequency.
- Frequency band.
- Receive mode.
- Active RX chip.
- Tuning step.
- Bandwidth.
- BFO value.
- Live S-meter readings.
- SNR value.
- Radio battery level.

All displayed data is based on the actual status 
reported by the radio. The application does not 
display estimated HF signal strength values in dBm.

### Bluetooth Connectivity

- BLE device discovery.
- Direct connection to the radio.
- Bidirectional state synchronization.
- Automatic reconnection while the application is running.
- Connection status indication.
- Support for Ferrite PIN-based authentication.
- Built-in connection and diagnostic logging.
- PIN codes are never written to the logs.

### Additional Features

- Offline demo mode with simulated data.
- Configurable tuning acceleration.
- Optional vibration feedback.
- Keep-screen-awake functionality.
- Hungarian-language user interface.
- Operation without an internet connection.

## Installation

Download the latest signed APK file associated with 
the project and install it on your Android device.

If standard APK installation fails, the application 
can also be installed using Android Debug Bridge (ADB).

```bash
adb devices
adb install Radtel-VFO-0.1.2-Android13-compat.apk
```

ADB-based installation has been successfully tested 
on the UNIWA W999 device.

## Getting Started

1. Enable Bluetooth on both the radio and the Android device.
2. Enter HF mode on the radio: `MENU → 0 → 3 → 3`.
3. Launch the Radtel VFO application.
4. Grant the required Bluetooth permissions.
5. Start scanning for the radio.
6. Select the BLE device named `walkie-talkie`.
7. Enter the radio's PIN code if required.
8. Wait for the connection to be established and 
   the live radio status to appear.
9. Tune the radio by moving your finger around 
   the blue tuning ring.

## Technology Stack

The application is built entirely using native 
Android technologies.

| Technology | Purpose |
|---|---|
| Kotlin | Application logic |
| Jetpack Compose | Graphical user interface |
| Material 3 | UI components |
| Android Canvas | Virtual VFO rendering |
| Android BLE API | Bluetooth communication |
| Kotlin Coroutines | Asynchronous operations |
| Ferrite Link Protocol 1 | Radio communication |
| Ferrite Live View | Live state synchronization |
| COBS | Protocol framing |
| CRC-16/CCITT-FALSE | Data integrity |
| Gradle | Build and packaging |
| JUnit | Automated testing |

### Android SDK

- Minimum SDK: 26
- Target SDK: 33 (Android 13)
- Compile SDK: 35

The minimum SDK setting does not imply that the 
application has been tested or is guaranteed to work 
on all earlier Android versions.

## Current Limitations

The current version of the project is designed exclusively 
for controlling the radio's **receive (RX) functions**.

- No PTT or transmission control functionality.
- Does not modify the radio firmware.
- Does not stream received radio audio to the Android device.
- The BFO value is currently displayed only.
- Band selection tunes the radio to predefined frequencies 
  rather than recalling the radio's stored band memories.

## Development Status

The project is under active development.

Physical hardware testing of the 0.1.2 compatibility 
release has been successfully completed using a 
Radtel RT-950 Pro radio and a UNIWA W999 Android device.

Detailed regression testing of individual features, 
as well as compatibility testing with additional 
Android devices and firmware versions, are planned 
for future development.

### Development Roadmap

#### Radio Control

- Independent, real-time control of three VFOs.
- Quick switching and state synchronization between VFOs.
- Virtual PTT button and transmission control.
- Frequency memories and favourites management.
- Control of additional reception and transmission parameters.

#### Audio Streaming

- Native, bidirectional digital audio streaming between 
  the Android application and the radio.
- Playback of received radio audio on the Android device.
- Transmission of microphone audio from the Android device 
  to the radio.
- Low-latency audio communication.

#### Cloud-Based Remote Management

- Remote radio control over the internet.
- Real-time radio status and audio streaming.
- Secure, authenticated remote access.
- Registration and management of multiple radios.
- Remote diagnostics and connection monitoring.

#### Compatibility and Optimization

- Support for additional Android devices.
- Support for newer Ferrite firmware versions.
- Further improvements to Bluetooth connection stability.
- International, multilingual user interface.

> The planned features are not included in the current release.
> Their implementation depends on the radio's hardware 
> capabilities and the interfaces provided by Ferrite firmware.

## Acknowledgements

The graphical design of the virtual VFO interface is 
based on the RF.Guru VFO-Knob project.

- **RF.Guru VFO-Knob** – Joeri Van Dooren / Guru-RF, 
  Apache License 2.0.
- **Ferrite Firmware** – Alex Harvey, 
  [ferritefw.dev](https://ferritefw.dev), 
  PolyForm Noncommercial 1.0.0.

All third-party components remain subject to their 
respective original license terms.

Radtel VFO is an independent amateur radio development 
project and is not an official product of Radtel, 
Ferrite, or RF.Guru.

## Developer

**Zoltán Tápai**

## Enjoy the app! 73

---
# Radtel VFO – Android HF Controller

![Android](https://img.shields.io/badge/Android-13-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin)
![Ferrite](https://img.shields.io/badge/Ferrite-0.9.16-orange)
![Bluetooth](https://img.shields.io/badge/Bluetooth-BLE-0082FC?logo=bluetooth)
![Version](https://img.shields.io/badge/Version-0.1.2-blue)
![RX Only](https://img.shields.io/badge/Mode-RX%20Only-green)

## A projektről

A **Radtel VFO** egy natív Android alkalmazás, amely a 
**Radtel RT-950 Pro** kézirádió HF vételi üzemmódjának 
vezeték nélküli vezérlésére készült.

Az alkalmazás Bluetooth Low Energy (BLE) kapcsolaton 
keresztül közvetlenül kommunikál a Ferrite firmware-t 
futtató rádióval, és egy modern, érintésérzékeny virtuális 
VFO forgatógomb segítségével teszi lehetővé a rádió 
hangolását és vételi paramétereinek módosítását.

A működéshez nincs szükség köztes eszközre, számítógépre, 
internetes kapcsolatra vagy külső szerverre.

<p align="center">
  <img src="img/radtel_vfo.png" width="350" alt="Radtel VFO Android alkalmazás">
</p>

## Kompatibilitás

Az alkalmazás kifejezetten az Android 13 operációs rendszerhez 
és a Ferrite 0.9.16 firmware-hez lett fejlesztve.

| Paraméter | Tesztelt konfiguráció |
|---|---|
| Rádió | Radtel RT-950 Pro |
| Firmware | Ferrite 0.9.16 |
| Android készülék | UNIWA W999 |
| Operációs rendszer | Android 13 |
| Kommunikáció | Bluetooth Low Energy (BLE) |
| Rádió üzemmód | HF Mode |
| Alkalmazásverzió | 0.1.2-compat |
| Fizikai teszt | Sikeres |

> [!IMPORTANT]
> Az alkalmazást eddig kizárólag UNIWA W999 készüléken, 
> Android 13 operációs rendszerrel és Ferrite 0.9.16 
> firmware-t futtató Radtel RT-950 Pro rádióval teszteltük.
>
> Más Android készülékekkel, Android-verziókkal, 
> rádiómodellekkel és Ferrite firmware-verziókkal 
> való kompatibilitás jelenleg nem igazolt.

## Főbb funkciók

### Virtuális VFO forgatógomb

- Kör alakú, érintésérzékeny kezelőfelület.
- Hangolás mindkét forgásirányban.
- A rádió fizikai enkóderéhez hasonló működés.
- Folyamatos, 360 fokos forgatás.
- Állítható forgatási érzékenység.
- 24, 36, 48 vagy 72 virtuális detent fordulatonként.
- Sebességfüggő hangolási gyorsítás.
- Opcionális haptikus visszajelzés.

### HF vételi vezérlés

- Közvetlen frekvenciabevitel.
- Frekvenciatartomány: 150 kHz – 63,99999 MHz.
- Előre meghatározott sávok kiválasztása.
- Hangolási lépésköz beállítása.
- Vételi sávszélesség és szűrő kiválasztása.
- AM, USB, LSB, CW és FM üzemmódok a rádió 
  és a frekvencia által támogatott tartományokban.

### Élő rádióállapot

Az alkalmazás a Ferrite Live View protokoll segítségével 
jeleníti meg a rádió aktuális állapotát:

- Aktuális vételi frekvencia.
- Frekvenciasáv.
- Vételi üzemmód.
- Aktív RX chip.
- Hangolási lépésköz.
- Sávszélesség.
- BFO érték.
- Élő S-meter kijelzés.
- SNR érték.
- Rádió akkumulátorának töltöttsége.

A kijelzett adatok a rádió által visszaküldött tényleges 
állapotból származnak. Az alkalmazás nem jelenít meg 
becsült HF dBm értékeket.

### Bluetooth kapcsolat

- BLE eszközfelderítés.
- Közvetlen kapcsolat a rádióval.
- Kétirányú állapotszinkronizálás.
- Automatikus újracsatlakozás a futó alkalmazásban.
- Kapcsolati állapot visszajelzése.
- Ferrite PIN-alapú hitelesítés támogatása.
- Beépített kapcsolati és diagnosztikai napló.
- PIN-kód naplózása nélkül.

### További funkciók

- Offline demó mód szimulált adatokkal.
- Konfigurálható hangolási gyorsítás.
- Opcionális rezgéses visszajelzés.
- Képernyő ébren tartása.
- Magyar nyelvű kezelőfelület.
- Internetkapcsolat nélküli működés.

## Telepítés

Töltsd le a projekthez tartozó legfrissebb, aláírt APK-fájlt, 
majd telepítsd az Android készülékedre.

Amennyiben a hagyományos APK-telepítés sikertelen, 
Android Debug Bridge (ADB) segítségével is telepíthető.

```bash
adb devices
adb install Radtel-VFO-0.1.2-Android13-compat.apk
```

Az ADB-alapú telepítést sikeresen teszteltük 
UNIWA W999 készüléken.

## Használat

1. Kapcsold be a Bluetooth funkciót a rádión és a telefonon.
2. A rádión lépj be a HF üzemmódba: `MENU → 0 → 3 → 3`.
3. Indítsd el a Radtel VFO alkalmazást.
4. Engedélyezd a szükséges Bluetooth-jogosultságokat.
5. Indítsd el a rádió keresését.
6. Válaszd ki a `walkie-talkie` nevű BLE eszközt.
7. Szükség esetén add meg a rádió PIN-kódját.
8. Várd meg a kapcsolat létrejöttét és az élő 
   rádióállapot megjelenését.
9. A kék gyűrű körkörös mozgatásával hangolhatod a rádiót.

## Technológiai háttér

Az alkalmazás teljes egészében natív Android-technológiákra épül.

| Technológia | Felhasználás |
|---|---|
| Kotlin | Alkalmazáslogika |
| Jetpack Compose | Grafikus felhasználói felület |
| Material 3 | Felületi komponensek |
| Android Canvas | Virtuális VFO megjelenítése |
| Android BLE API | Bluetooth kommunikáció |
| Kotlin Coroutines | Aszinkron műveletek |
| Ferrite Link Protocol 1 | Rádiókommunikáció |
| Ferrite Live View | Élő állapotszinkronizálás |
| COBS | Protokollkeretezés |
| CRC-16/CCITT-FALSE | Adatintegritás |
| Gradle | Build és csomagolás |
| JUnit | Automatizált tesztelés |

### Android SDK

- Minimum SDK: 26
- Target SDK: 33 (Android 13)
- Compile SDK: 35

A minimum SDK beállítása önmagában nem jelenti azt, 
hogy az alkalmazás minden korábbi Android-verzión 
tesztelt vagy garantáltan működőképes.

## Korlátozások

A projekt jelenlegi verziója kizárólag a rádió 
**vételi (RX) funkcióinak vezérlésére** készült.

- Nem tartalmaz PTT vagy adásindító funkciót.
- Nem módosítja a rádió firmware-ét.
- Nem továbbítja a rádió hangját a telefonra.
- A BFO érték jelenleg csak megjelenítésre kerül.
- A sávválasztás előre meghatározott frekvenciákra 
  hangol, nem a rádió tárolt sávemlékeit hívja vissza.

## Fejlesztési állapot

A projekt aktív fejlesztés alatt áll.

A 0.1.2-es kompatibilitási kiadás fizikai tesztje 
sikeresen megtörtént a Radtel RT-950 Pro és UNIWA W999 
készülékekkel.

Az egyes funkciók részletes regressziós tesztelése, valamint 
a további Android készülékekkel és firmware-verziókkal való 
kompatibilitás ellenőrzése a fejlesztés következő feladata.


### Tervezett fejlesztési irányok

#### Rádióvezérlés
- Három VFO önálló, valós idejű kezelése.
- VFO-k közötti gyors váltás és állapotszinkronizálás.
- Virtuális PTT gomb és adásvezérlés.
- Frekvenciamemóriák és kedvencek kezelése.
- További vételi és adási paraméterek vezérlése.

#### Hangátvitel
- Natív, kétirányú digitális hangátvitel az Android 
  alkalmazás és a rádió között.
- A rádió vételi hangjának lejátszása az Android készüléken.
- Adási hang továbbítása az Android készülék mikrofonjáról.
- Alacsony késleltetésű hangkommunikáció.

#### Felhőalapú távmenedzsment
- Interneten keresztüli távoli rádióvezérlés.
- Valós idejű rádióállapot és hangátvitel.
- Biztonságos, hitelesített távoli hozzáférés.
- Több rádió regisztrálása és kezelése.
- Távoli diagnosztika és kapcsolatfelügyelet.

#### Kompatibilitás és optimalizálás
- További Android készülékek támogatása.
- Újabb Ferrite firmware-verziók támogatása.
- A Bluetooth kapcsolat stabilitásának továbbfejlesztése.
- Nemzetközi, többnyelvű kezelőfelület.

> A tervezett funkciók még nem részei a jelenlegi kiadásnak.
> Megvalósíthatóságuk függ a rádió hardveres képességeitől,
> valamint a Ferrite firmware által biztosított interfészektől.


## Köszönetnyilvánítás

A virtuális VFO kezelőfelület grafikai alapját 
az RF.Guru VFO-Knob projekt adta.

- **RF.Guru VFO-Knob** – Joeri Van Dooren / Guru-RF, 
  Apache License 2.0.
- **Ferrite Firmware** – Alex Harvey, 
  [ferritefw.dev](https://ferritefw.dev), 
  PolyForm Noncommercial 1.0.0.

A felhasznált komponensekre az eredeti licencfeltételek 
vonatkoznak.

A Radtel VFO független rádióamatőr fejlesztés, 
nem a Radtel, a Ferrite vagy az RF.Guru hivatalos terméke.

## Fejlesztő

**Tápai Zoltán**

## Használjátok egészséggel! 73

---

