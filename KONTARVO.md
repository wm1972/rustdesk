# Kontarvo Fernwartung

This repository is a modified copy of [RustDesk](https://github.com/rustdesk/rustdesk), version 1.5.3
(commit 95cca3f6), published to meet the terms of the AGPL-3.0 license. RustDesk's copyright notice and
license are unchanged. This is not an official RustDesk product.

Dies ist eine geänderte Kopie von RustDesk 1.5.3. Die Änderungen (Stand 01.12.2026):

- eingebaute Serveradresse und öffentlicher Schlüssel unseres eigenen Servers (`libs/hbb_common/src/config.rs`,
  Kopie des Bausteins unter https://github.com/wm1972/hbb_common, Zweig `kontarvo`)
- Prüfschlüssel für die Einstellungsdatei `custom.txt` (`src/common.rs`)
- Farben (`flutter/lib/common.dart`), Symbole (`flutter/assets`, `res`, `flutter/windows/runner/resources`)
- Firmen- und Produktname in den Dateieigenschaften (`flutter/windows/runner/Runner.rc`)
- Bau nur für Windows 64 Bit (`.github/workflows/kontarvo-windows.yml`); die übrigen automatischen Abläufe
  `ci.yml` und `flutter-ci.yml` sind in diesem Zweig entfernt

An der Fernwartung selbst (Bildübertragung, Verschlüsselung, Verbindungsaufbau) ist nichts geändert.
- signierte Einstellungsdatei `kontarvo/custom.txt` (lesbare Fassung daneben: `kontarvo/einstellung-kunde.json`), wird beim Bau neben das Programm gelegt
- der Fern-Drucker-Baustein (`printer_driver_adapter.dll`, Ordner `drivers`) wird nicht mitgeliefert; er beendet das Programm, sobald es einen eigenen Namen trägt
- Name der äußeren Programmdatei in den Dateieigenschaften (`libs/portable/Cargo.toml`)
