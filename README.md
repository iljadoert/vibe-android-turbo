# Vibe Android Turbo 0.6.0 – unabhängige Portierung

Aktueller Release: https://github.com/iljadoert/vibe-android-turbo/releases

Eine eigenständige Android-App für lokale Audio- und Videotranskription, angeregt durch [Vibe](https://github.com/thewh1teagle/vibe). Der vollständige Build-Quellstand einschließlich der vendorten whisper.cpp-Quellen liegt im Repository als [Quellcode-Archiv](VibeAndroid-source.zip); Archiv entpacken und im Projektordner `VibeAndroid/` bauen. Dies ist kein offizielles Android-Release des Vibe-Projekts. Die Desktop-Anwendung lässt sich wegen ihrer plattformspezifischen Komponenten nicht unverändert für Android bauen. Diese Umsetzung verwendet eine native Android-Oberfläche und whisper.cpp für die Erkennung auf dem Gerät.

## Neu in Version 0.6.0: Ergebnisse löschen und Versionsanzeige

Unter dem Titel steht die tatsächliche Version der installierten APK. Die Diagnose verwendet dieselbe Versionsquelle.

Bei den Ergebnissen gibt es getrennte Löschbuttons:

- **Transkript löschen** entfernt den gespeicherten Transkripttext und die zugehörigen SRT-Zeitmarken. Eine vorhandene Pocket-Zusammenfassung bleibt erhalten. Der gelöschte Text wird beim nächsten App-Start nicht wiederhergestellt.
- **Zusammenfassung löschen** entfernt nur die gespeicherte Pocket-Zusammenfassung. Transkript und Zeitmarken bleiben erhalten.
- **Vorschau löschen** entfernt eine unvollständige Vorschau nach einem abgebrochenen Lauf. Das gespeicherte Transkript bleibt erhalten. Nach erfolgreicher Erkennung wird die Vorschau ohnehin durch einen Hinweis auf das fertige Transkript ersetzt, damit das Ergebnis nicht doppelt angezeigt wird.

Löschbuttons sind während laufender Verarbeitung und Aufnahme gesperrt. Die Löschung erfolgt durch Antippen ohne zusätzlichen Dialog. Bereits exportierte Dateien und das ausgewählte Audio werden nicht gelöscht. Wenn das Speichern der Löschung fehlschlägt, bleibt das bisherige Ergebnis in der App erhalten und es erscheint ein Hinweis.

0.6.0 kann direkt über Turbo 0.5.0 oder 0.4.0 installiert werden. Nicht vorher deinstallieren; Modelle und vorhandene Texte bleiben beim Update erhalten.

## Neu in Version 0.5.0: sichtbare Erkennung und Diagnose

Diese Ausgabe korrigiert einen Build-Fehler und zwei nachgewiesene Lücken in der bisherigen Rückmeldung: Die Prozentanzeige konnte im scrollbaren Inhalt außer Sicht geraten; außerdem gab die eingebundene Engine ihren Abbruch-/Aktivitäts-Callback nicht an die geplanten CPU-Berechnungsgraphen weiter. Die Rückmeldungen kamen dadurch überwiegend erst nach ganzen Erkennungsblöcken an. Das erklärt fehlende Rückmeldungen, beweist aber nicht die Ursache jedes Stillstands auf einem physischen Gerät.

- Die nativen Whisper-/GGML-Rechenkerne werden jetzt auch in einer Debug-APK mit Compileroptimierung `-O3` gebaut. Zuvor enthielten die tatsächlichen Android-Compile-Commands keine Optimierungsstufe; das konnte alle Modelle stark abbremsen. Die mathematische Erkennung und die vorhandenen Modelle bleiben unverändert. Eine konkrete Beschleunigung auf dem Fold 7 ist hier nicht gemessen.
- Fester Statusbereich oben mit Fortschrittsbalken und Abbruch, unabhängig von der Scrollposition. Bei 0 Prozent läuft eine Aktivitätsanimation; es werden keine erfundenen Fortschrittswerte hochgezählt.
- Getrennte Phasen für Audioaufbereitung, Modellladen, Encoder und Decoder. Laufzeit, App-Rechenzeit und tatsächlich gemeldete Engine-Schritte bleiben sichtbar. App-Rechenzeit ist die summierte CPU-Zeit des App-Prozesses, keine Restzeitprognose.
- Die CPU-Rückmeldung wird jetzt bis an die einzelnen Graphknoten weitergereicht. So sind Rückmeldungen und kooperativer Abbruch auch innerhalb eines Whisper-Blocks möglich. Ein einzelner sehr großer Rechenschritt kann weiterhin länger dauern.
- Fertige Textabschnitte erscheinen als laufende Vorschau. Das vorherige Transkript wird erst nach erfolgreichem Abschluss ersetzt. Eine abgebrochene Vorschau wird als unvollständig gekennzeichnet.
- Nach längerer Zeit ohne Engine-Meldung erscheint ein Hinweis. Die App bricht lange Berechnungen nicht allein aufgrund einer Zeitgrenze ab. Wird der Prozess beendet, meldet die App beim nächsten Start einen unterbrochenen Lauf; sie behauptet dabei keine bestimmte Ursache.
- **Diagnose teilen** enthält Modell, Phase, Laufzeit, CPU-Zeit, Engine-Schritte, verfügbare RAM-Menge und Fehlermeldung. Audio und Transkripttext werden nicht in den Diagnosebericht aufgenommen. Die Diagnose wird nur über eine vom Nutzer gewählte Ziel-App geteilt.

**Bei weiterhin ausbleibendem Text:** Zuerst eine kurze Aufnahme mit Base testen. Während des betroffenen Laufs oder nach Neustart **Diagnose teilen** verwenden und den Bericht zusammen mit gewähltem Modell und bisheriger Wartezeit weitergeben. Der 1,62-GB-Download sagt nichts über die Rechengeschwindigkeit aus; Large v3 Turbo kann auf einem Handy deutlich länger als die Aufnahme rechnen.

0.5.0 lässt sich direkt über **Vibe Android Turbo 0.4.0** installieren. App-ID und Signaturschlüssel bleiben identisch, sodass bereits heruntergeladene Modelle und gespeicherte Texte erhalten bleiben. Nicht vorher deinstallieren.

## Neu in Version 0.4.0: Whisper Large v3 Turbo

In der Modellauswahl **Large v3 Turbo · 1,62 GB** wählen und **Herunterladen** antippen. Danach steht das Modell für lokale Transkription zur Verfügung. Der exakte Dateiname lautet `ggml-large-v3-turbo.bin`; der Download umfasst 1.624.555.275 Bytes. Die App prüft den SHA-256-Wert vor der Aktivierung.

Das Modell wird zusätzlich zu Tiny, Base und Small angeboten. Base bleibt die Vorauswahl. Vor dem Download mindestens 2 GB freien Gerätespeicher einplanen und möglichst WLAN verwenden. Das große Modell benötigt zusätzlich mehrere GB Arbeitsspeicher und rechnet auf der CPU des Handys; Geschwindigkeit und Stabilität müssen auf dem konkreten Gerät erprobt werden. Android kann die App bei Speichermangel beenden. In diesem Fall ein kleineres Modell und kürzere Aufnahmen wählen. Es wird keine bestimmte Geschwindigkeit oder Speicherkompatibilität für das Fold 7 zugesichert.

**Installation dieser Ausgabe:** Die APK installiert sich als zusätzliche App **Vibe Android Turbo** (`de.opendirection.vibe.turbo`). Der Signaturschlüssel der früheren Versionen 0.1–0.3 ist nicht mehr verfügbar; deshalb wird die alte App nicht überschrieben. Sie und ihre Daten bleiben erhalten. Modelle und Transkripte werden nicht automatisch zwischen den beiden Apps übertragen. Vorhandene Texte bei Bedarf in der alten App exportieren; Pocket-ZIPs können direkt in der neuen App erneut importiert werden.

Dieses öffentliche Quellprojekt enthält keinen Signaturschlüssel. Android Gradle erzeugt bei Bedarf einen lokalen Debug-Schlüssel. APKs aus einem frischen Checkout haben daher eine andere Signatur und können eine bereits installierte Turbo-Ausgabe nicht aktualisieren. Für ein Update muss lokal derselbe private Schlüssel verwendet werden, mit dem die installierte APK signiert wurde; Schlüssel und Kennwörter niemals ins Repository einchecken. Release-Builds benötigen eine eigene, lokal konfigurierte Signatur.

## Installation und erster Start

1. Die bereitgestellte APK auf das Android-Gerät herunterladen und öffnen.
2. Falls Android danach fragt, die Installation aus dieser Quelle für den verwendeten Browser oder Dateimanager erlauben. Nach der Installation kann diese Berechtigung wieder deaktiviert werden.
3. Die App öffnen und ein Sprachmodell herunterladen. Für deutsche Aufnahmen ist das mehrsprachige Modell **Base** ein sinnvoller Ausgangspunkt. **Tiny** benötigt weniger Speicher und rechnet schneller; **Small** benötigt mehr Speicher und Rechenzeit.
4. Eine Audiodatei auswählen oder eine Mikrofonaufnahme starten. Die Mikrofonberechtigung wird nur für Aufnahmen benötigt.
5. Sprache auswählen, gegebenenfalls Fachbegriffe eintragen und die Transkription starten.

Nach dem erstmaligen Modelldownload ist die Transkription offline möglich. Ein bereits vorhandenes kompatibles Whisper-GGML-Modell kann stattdessen importiert werden. Dateien und Mikrofonaufnahmen sind auf 30 Minuten begrenzt. Die App während Aufnahme und Transkription geöffnet lassen; ein Hintergrunddienst ist nicht enthalten. Eine laufende Mikrofonaufnahme wird beim Verlassen der App beendet. Auf dem Galaxy Fold 7 wird die ARM64-Version verwendet.

## Neu in Version 0.3.0: Pocket-ZIP-Import

Im Bereich „Audio hinzufügen“ auf **Pocket-ZIP importieren** tippen und die von Pocket exportierte ZIP-Datei auswählen. ZIP-Dateien müssen vorher nicht entpackt werden. Der Import orientiert sich am geprüften Originalexport: pro Aufnahme ein Ordner mit `audio.mp3`, `transcript.txt` und `summary.txt`.

- Bei mehreren Aufnahmen erscheint eine Auswahl. Pro Import wird eine Aufnahme übernommen; für weitere Aufnahmen die ZIP erneut auswählen.
- Audio wird für eine mögliche erneute lokale Transkription bereitgestellt. Das vorhandene Pocket-Transkript erscheint direkt im bearbeitbaren Textfeld – dafür ist kein KI-Modell nötig.
- Die Pocket-Zusammenfassung erscheint in einem eigenen Bereich und kann separat als TXT gespeichert werden. Sie bleibt zusammen mit dem letzten Transkript nach Neustart erhalten.
- Sprecherbezeichnungen und Zeilenumbrüche im Text bleiben erhalten. Aus reinen TXT-Texten werden keine Zeitmarken erfunden; SRT ist erst nach einer lokalen Erkennung mit Zeitmarken verfügbar.
- Eine erneute lokale Erkennung ersetzt das importierte Transkript. Die Pocket-Zusammenfassung wird dann ausgeblendet, damit sie nicht mit einer neu erzeugten Zusammenfassung verwechselt wird. Die ursprüngliche ZIP-Datei bleibt unangetastet.

Unterstützt werden Pocket-Transkripte und Zusammenfassungen als TXT oder Markdown (UTF-8, bei BOM auch UTF-16); das geprüfte Beispiel enthält TXT. Audio kann unter anderem MP3, M4A oder WAV sein; die tatsächliche Dekodierung hängt weiterhin von den Android-Codecs ab. Andere Exportstrukturen, JSON-Transkripte und verschlüsselte ZIPs sind nicht als unterstützt getestet. Bei mehreren Audiodateien im selben Ordner wird ein Text nur bei eindeutig gleichem Dateistamm zugeordnet; die typische Pocket-Struktur hat eine Audiodatei pro Ordner.

Grenzen: ZIP höchstens 1 GB, insgesamt höchstens 1 GB entpackter deklarierter Inhalt, 2000 Einträge, ausgewählte Audiodatei höchstens 512 MB, einzelne Textdatei höchstens 4 MB. Der Import prüft Dateipfade und die Integrität der übernommenen Einträge. Die bestehende Grenze von 30 Minuten gilt für die lokale Neu-Transkription, nicht für die direkte Übernahme vorhandener Texte. Audio aus der ZIP wird intern im App-Cache bereitgestellt; die originale ZIP für späteren Zugriff behalten.

Ein erfolgreicher Pocket-Import ersetzt den aktuell angezeigten Text. Wichtige ältere Transkripte vorher exportieren. Die Installationshinweise der aktuellen Turbo-Ausgabe stehen am Anfang dieser Anleitung.

## Neu in Version 0.2.0

- Exakter Modelldateiname, auch ursprünglicher Dateiname bei neu importierten eigenen Modellen. Die App unterscheidet „auf dem Gerät verfügbar“, „wird geladen“ und „aktiv geladen“. Ein Modell wird für jeden Transkriptionslauf geladen und danach freigegeben. Bei schon in 0.1.0 importierten Modellen ist der ursprüngliche Name nicht gespeichert worden; einmal erneut importieren, um ihn anzuzeigen.
- Mikrofonauswahl mit den von Android gemeldeten internen, USB- und Kabelmikrofonen. Verfügbare Bluetooth-Sprachgeräte sind ab Android 12 auswählbar. Die Geräteliste aktualisiert sich beim An- und Abstecken. Während der Aufnahme wird der tatsächlich verwendete Eingang angezeigt; Android kann eine Präferenz ablehnen oder eine andere Route verwenden. Einzelne physische Mikrofone lassen sich nur wählen, wenn das Gerät sie separat bereitstellt.
- Fortschrittsbalken und Prozentanzeige aus der Whisper-Engine sowie bisherige Laufzeit. Audioaufbereitung und Modellladen erscheinen als eigene Phasen ohne erfundene Prozentwerte. Die Erkennung aktualisiert den Fortschritt blockweise, bei kurzen Clips eventuell erst zum Abschluss. Der Prozentwert beschreibt die Audioverarbeitung, keine garantierte Restzeit.

Für Updates innerhalb derselben App muss der Signaturschlüssel identisch bleiben. Die aktuelle Turbo-Ausgabe wird zusätzlich installiert, wie oben beschrieben.

## Enthaltene Funktionen

- Lokale Whisper-Transkription ohne API-Schlüssel oder Cloudkonto.
- Mikrofonaufnahme und Dateiimport über den Android-Dateidialog.
- Audio aus unterstützten Videoformaten; die tatsächlich lesbaren Formate hängen von den Android-Mediencodecs des Geräts ab.
- Mehrsprachige Modelle Tiny, Base, Small und Large v3 Turbo sowie Import eines eigenen kompatiblen Modells.
- Sprachauswahl und Hinweistext für Fachbegriffe.
- Bearbeitbarer Transkripttext, Export als TXT und Teilen als Text.
- SRT-Export der ursprünglichen Erkennungssegmente; nach Textänderungen ist SRT deaktiviert, damit Untertitel und bearbeiteter Text nicht unbemerkt auseinanderlaufen.
- Wiederherstellung des zuletzt gespeicherten Transkripts.

Die App erreicht nicht den gesamten Funktionsumfang von Desktop-Vibe. Sprechertrennung, Systemaudio, KI-Zusammenfassungen, Desktop-GPU-Backends und Website-Downloads sind nicht Bestandteil dieser Version. Die Erkennung läuft auf der CPU und kann bei langen Aufnahmen deutlich länger als deren Spielzeit dauern. Auch ein größeres Modell garantiert keine fehlerfreie Erkennung: Namen, Fachbegriffe, Zahlen und stille Passagen sollten geprüft werden.

## Datenschutz und Speicher

Die Spracherkennung verarbeitet Audio auf dem Gerät. Beim Download eines Modells wird eine Netzwerkverbindung zum Modellhost hergestellt; dabei gelten dessen Verbindungs- und Datenschutzbedingungen. Audio wird für die Transkription nicht an diesen Host übertragen. Exporte werden an dem im Android-Dateidialog gewählten Ort gespeichert. Beim Teilen bestimmt die gewählte Ziel-App, wohin der Text gelangt.

Modellgrößen liegen je nach Auswahl im Bereich von ungefähr 78 MB bis 1,62 GB; zusätzlich werden Arbeitsspeicher für Modell und dekodierte Audiodaten sowie temporärer Speicher benötigt. Android kann die App bei Speichermangel beenden. Sehr lange Aufnahmen am besten vorab in kürzere Dateien aufteilen.

## Voraussetzungen

- Android 8.0 / API 26 oder neuer.
- Enthaltene Architekturen: ARM64 und x86_64.
- Zielplattform: Android API 35.

Die mitgelieferte APK ist ein signierter **Debug-Build** zum direkten Installieren und Erproben, kein Play-Store-Release. Ein Installations- oder Funktionstest auf dem persönlichen Samsung-Gerät ist erforderlich. Die Quelltexte ermöglichen einen späteren eigenen Release-Build mit eigenem dauerhaft gesichertem Signaturschlüssel.

## Selbst bauen

Benötigt werden JDK 17 oder neuer, Android SDK 35, NDK `27.2.12479018`, CMake `3.22.1` sowie eine Internetverbindung zum erstmaligen Laden der Build-Werkzeuge und Abhängigkeiten. Das Projekt verwendet Android Gradle Plugin `8.7.3` und Gradle `8.9`.

```sh
export ANDROID_HOME=/pfad/zum/android-sdk
./gradlew assembleDebug
```

Ergebnis: `app/build/outputs/apk/debug/app-debug.apk`.

Der Ordner `vendor/whisper.cpp` gehört zum Quellpaket und muss vorhanden sein. Er basiert auf dem Release `v1.8.2`. Die native Bibliothek wird für beide angegebenen Architekturen gebaut.

## Prüfungen

Der JVM-Test `tests/test_subtitles.py` prüft die tatsächlich verwendeten SRT-Formatierungsmethoden auf leere Eingaben, Segmentnummerierung, Minuten-/Stundengrenzen, mehrzeiligen Unicode-Text und UTF-8-Rundlauf. Er wurde erfolgreich ausgeführt. Zusätzlich wurden die tatsächliche JNI-Anbindung mit einer Sprachaufnahme (JFK), Zeitmarken, Unicode-Dateipfaden und Abbruch sowie die PCM-Abtastratenumwandlung erfolgreich auf dem Build-Rechner getestet. Der APK-Build für ARM64 und x86_64 und die APK-Signaturprüfung waren erfolgreich. Diese Prüfungen ersetzen keinen Android-Gerätetest. Ausführen mit einem vollständigen JDK:

```sh
JAVA_HOME=/pfad/zum/jdk python3 tests/test_subtitles.py
```

Der zusätzliche JVM-Test `tests/PocketArchiveTest.java` prüft den tatsächlichen ZIP-Importer mit Audio/Text/Summary, Unicode, mehreren Aufnahmen, Text- und Audio-only-Exporten, UTF-16, Abbruch und ungültigen/zu großen Inhalten. Er wurde zusätzlich mit dem bereitgestellten echten Pocket-Export erfolgreich ausgeführt. Der persönliche Beispiel-ZIP wird nicht mit dem Quellcode verteilt.

```sh
javac -d /tmp/vibe-pocket-tests app/src/main/java/de/opendirection/vibe/PocketArchive.java tests/PocketArchiveTest.java
java -cp /tmp/vibe-pocket-tests PocketArchiveTest /pfad/zum/pocket_export.zip
```

Eine Prüfliste für die Installation und Funktion auf dem Fold 7 steht in `tests/DEVICE_TEST_CHECKLIST.md`.

## Herkunft und Lizenz

- Referenzprojekt: `thewh1teagle/vibe`, untersuchter Stand `8de9b2181c4c65f8c06e68732d5352c91ea27436`.
- Erkennungsbibliothek: whisper.cpp `v1.8.2`.
- Diese Android-Umsetzung: MIT-Lizenz.

Die Android-App verwendet nicht den vollständigen Rust-/Tauri-Stack oder den Vibe-Server der Desktop-Anwendung. Sie setzt denselben Ansatz lokaler Whisper-Erkennung mit einer eigenen Android-Integration um. Urheber- und Lizenzhinweise stehen in `LICENSE`, `THIRD_PARTY_NOTICES.md` und den Lizenzdateien der eingebundenen Quellen. Modellgewichte haben eigene Herkunfts- und Lizenzhinweise; diese bei Import eigener Modelle beachten.

## Vollständigen großen Modelldownload prüfen

Der Test nutzt den tatsächlichen `Models.java`-Downloader auf dem Build-Rechner, mit einer minimalen JVM-Dateikontext-Fixture. Er überträgt 1,62 GB, prüft den fest hinterlegten Hash, Fortschritt, Dateinamen und Aktivierung. Er ersetzt keinen Android-Gerätetest.

```sh
javac -d /tmp/vibe-model-test tests/model-download/android/content/Context.java app/src/main/java/de/opendirection/vibe/Models.java tests/model-download/DownloadCheck.java
java -cp /tmp/vibe-model-test DownloadCheck /tmp/vibe-model-data
```

## Prüfungen für 0.5.0

`./gradlew testDebugUnitTest` führt Android-Oberflächentests mit Robolectric auf API 28 und 35 aus. Sie prüfen die feste Statusposition, Anzeige bei null Prozent, die Meldung eines unterbrochenen Laufs sowie das Weglassen von Transkripttext in Diagnosen. Das ist kein physischer Fold-7-Test.

Die native JNI-Anbindung wird mit `tests/NativeSmoke.java` gegen echte Whisper-Erkennung getestet, einschließlich Encoder-/Decoder-Meldungen, CPU-Schritten, Live-Segmenten, Unicode, Prozentfortschritt und Abbruch. Der GGML-Callback-Patch ist bereits in der vendorten Quelle angewandt und zusätzlich in `patches/whisper-cpu-abort.patch` dokumentiert.

Nach einem Android-Build prüft `python3 tests/check_native_optimization.py` die effektiven Compilerbefehle für ARM64 und x86_64. Er schlägt fehl, wenn Whisper-/GGML-Rechenkerne ohne Optimierungsstufe gebaut wurden.
