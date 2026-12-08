# Validierung – 28.11.2026

- Gradle assembleDebug: erfolgreich für arm64-v8a und x86_64.
- APK-Signatur (v2): erfolgreich verifiziert.
- ARM64-ELF-Ladesegmente: 16-KiB-Alignment geprüft.
- Erkennungsbibliothek über tatsächliches Java/JNI getestet: JFK-Aufnahme erkannt, JSON-Zeitmarken, Unicode-Dateipfad und Fachwortprompt, Fehler bei fehlendem Modell, kooperativer Abbruch: bestanden.
- Audioumwandlung: 16-kHz-PCM, blockweise 48-kHz-Stereo und 22,05-kHz-Float: bestanden.
- Tatsächliche SRT-Methoden: leere Eingabe, Zeitgrenzen, Nummerierung, mehrzeiliger Unicode und UTF-8: bestanden.
- Modellintegrität: Tiny/Base/Small mit fest hinterlegten SHA-256-Werten; noch kein Downloadtest auf einem Android-Gerät.
- Galaxy Fold 7: Installation, Mikrofon, Codecs und Verarbeitungsgeschwindigkeit noch nicht auf dem physischen Gerät getestet.

Die APK ist ein signierter Debug-Build. Die Prüfungen der Erkennung liefen auf dem Build-Rechner, nicht auf dem Fold 7. Ausführliche manuelle Prüfliste: tests/DEVICE_TEST_CHECKLIST.md.

## Erweiterung 0.2.0

- Tatsächlicher JNI-Progress-Callback mit längerer Sprachaufnahme geprüft: 0, 25, 50, 75, 99, 100 Prozent; monoton, 100 erst nach erfolgreicher Erkennung.
- Abbruch aus dem Progress-Callback geprüft: Updates 0, 25; kein falscher Abschluss bei 100 Prozent.
- Weiterhin bestanden: Erkennung, JSON-Zeitmarken, Unicode-Pfad und Prompt, Fehler bei fehlendem Modell, kooperativer Abbruch und SRT-Regressionstest.
- Mikrofonauswahl und Original-Modellnamen sind implementiert und gegen Android SDK 35 kompiliert. Physische interne/USB/Kabel/Bluetooth-Eingänge müssen auf dem jeweiligen Gerät getestet werden.

- Version 0.2.0: assembleDebug und lintDebug erfolgreich (keine Lint-Fehler). APK-Signatur gültig und Signaturzertifikat identisch mit Version 0.1.0.

## Erweiterung 0.3.0

- PocketArchiveTest auf dem Build-Rechner gegen den tatsächlichen Importer ausgeführt: Audio, Transkript und separate Zusammenfassung; Unicode; mehrere Aufnahmen ohne Vermischung; Text-only und Audio-only; UTF-16-BOM; Abbruch mit Aufräumen; unsichere Pfade; ungültige ZIP; Textgrößenlimit: bestanden.
- Bereitgestellter realer Pocket-ZIP-Export geprüft: extrahiertes Audio sowie Transkript und Zusammenfassung stimmen byte- bzw. textgenau mit den Originaleinträgen überein.
- SRT-Regressionstest weiterhin bestanden. Android-Dateidialog, Auswahlfenster und Darstellung auf dem Fold 7 bleiben als manueller Gerätetest offen.

- 0.3.0: assembleDebug und lintDebug erfolgreich. APK-Signatur gültig, Zertifikat identisch mit 0.2.0.

## Erweiterung 0.4.0 – 29.11.2026

- HF-Metadaten des exakten unquantisierten GGML-Modells geprüft: 1.624.555.275 Bytes; SHA-256 1fc70f774d38eb169993ac391eea357ef47c88757ef72ee5943879b7e8e2bc69.
- Vollständiger Download mit tatsächlichem Models.java-Downloader auf dem Build-Rechner erfolgreich: Hash, monotone Fortschrittswerte, finaler Dateiname, Verfügbarkeit und Entfernen der Teildatei geprüft.
- SRT-Test und PocketArchiveTest mit synthetischen Fixtures bestanden. Die native Engine bleibt whisper.cpp v1.8.2.
- Neue App-ID de.opendirection.vibe.turbo schützt die vorherige Installation; deren Signaturschlüssel ist nicht mehr verfügbar. Neuer Entwicklungsschlüssel im privaten Quellpaket gesichert.
- Android-Gerätetest von Download, Speicherbedarf und großer Transkription auf dem Fold 7 steht weiterhin aus.

- Native Kompatibilität: whisper.cpp v1.8.2 auf dem Build-Rechner mit vollständigem ggml-large-v3-turbo.bin geladen und JFK-Beispielaufnahme (11 Sekunden, Englisch) korrekt transkribiert. Kein Android-Geschwindigkeitsvergleich daraus ableitbar.
- assembleDebug und lintDebug erfolgreich. APK-v2-Signatur geprüft; App-ID de.opendirection.vibe.turbo, Version 0.4.0, ARM64 und x86_64 enthalten.

## Fehlerbehebung 0.5.0 – 30.11.2026

- Codebefunde: Prozentrückmeldungen nur zwischen Whisper-Fenstern; Anzeige innerhalb ScrollView; Scheduler-Helper gab den Abbruch-/Aktivitäts-Callback nicht an CPU-Backends weiter. Ein kompletter Stillstand auf dem Fold 7 konnte hier nicht reproduziert oder ausgeschlossen werden.
- Native JNI-Tests mit echter JFK-Sprachaufnahme und Tiny: korrekte Erkennung, Ladestatus, Encoder-/Decoder-Phasen, 4999 gemeldete Engine-Schritte, Live-Text und Zeitmarken, Unicode, Modelldateifehler, monotone Prozentwerte, Abbruch vor Modellladen sowie während der Erkennung: bestanden.
- SRT-Test und PocketArchiveTest mit synthetischen Fixtures weiterhin bestanden.
- Android-GUI-Regressionsprüfungen mit Robolectric (kein physisches Gerät): feste Statusposition, Anzeige trotz 0 Prozent, Unterbrechungserkennung und Diagnose ohne Transkripttext.
- Physischer Fold-7-Test mit der betroffenen Aufnahme bleibt offen; Diagnosefunktion für die weitere Eingrenzung ergänzt.

- Zusätzlicher Build-Befund: tatsächliche Android-Compilerbefehle von Whisper/ggml-cpu/ops enthielten nur Debug-Flags ohne -O-Optimierung, während bisherige Hosttests Release-optimiert waren. Android-CMake setzt jetzt explizit -O3 für alle nativen Targets. Kein gemessener Fold-7-Geschwindigkeitsfaktor behauptet.
- Nativer Zusatztest: Abbruch direkt aus dem CPU-Graph-Callback vor Erreichen des Decoders bestanden.

- Finale Android-APK: assembleDebug und lintDebug erfolgreich (0 Lint-Fehler). Acht Robolectric-UI-Prüfungen auf API 28 und 35 bestanden. Effektive -O3-Flags für je 22 native Quelldateien auf ARM64 und x86_64 geprüft.
- Signatur geprüft und Zertifikat identisch mit Turbo 0.4.0; App-ID unverändert de.opendirection.vibe.turbo, versionCode 5.

## Erweiterung 0.6.0 – 30.11.2026

- Getrennte Löschaktionen für gespeicherten Transkripttext einschließlich Zeitmarken, Pocket-Zusammenfassung und unvollständige Vorschau.
- Versionslabel und Diagnose lesen die Version über PackageManager aus der APK.
- Persistenz und Trennung der Ergebnisarten werden in Android-GUI-Tests auf API 28 und 35 geprüft; der vorhandene Status-/Diagnosetest bleibt erhalten.
- Kein neuer physischer Gerätetest durchgeführt.

- 0.6.0: APK-Build und lintDebug erfolgreich; 18 Robolectric-Prüfungen auf API 28 und 35 und SRT-Test bestanden. Löschung nach Neustart, getrennte Ergebnisarten, Sperre bei laufenden Aufgaben und tatsächliche APK-Version geprüft. Signatur identisch mit Turbo 0.5.0.
