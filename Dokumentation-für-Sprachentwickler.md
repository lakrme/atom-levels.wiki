> **Garantierte Kompatibilität dieser Seite:** `<=0.1.0`

Dieser Teil der Dokumentation richtet sich hauptsächlich an Entwickler von LPS-Sprachen. Er beschreibt, welche Schritte notwendig sind, um mit dem [**LPS-Plug-in für Eclipse**](#TODO) erstellte [gestufte Programmiersprachen](#grundlagen) für die fehlerfreie [Installation](Dokumentation-für-Benutzer#installation) und [Verwendung](Dokumentation-für-Benutzer#verwendung) mit dem **Levels**-Paket vorzubereiten. Zudem werden weitere (optionale) Konfigurationen beschrieben, die vorgenommen werden können, um dem Benutzer zusätzliche Features (wie z.B. Syntax-Highlighting) verfügbar zu machen.

***

**Inhaltsverzeichnis:**

1. [Voraussetzungen](#voraussetzungen)
2. [Notwendige Konfigurationen](#)
  1. [Pfad zur Executable](#)
  2. [Command Patterns](#)
3. [Optionale Konfigurationen](#)
  1. [Level-Beschreibungen](#)
  2. [Syntax-Highlighting](#)
  3. [Dateiendungen](#)
  4. [File Header](#)
4. [Vollständiges Beispiel](#)
  
***

## Voraussetzungen

Grundsätzlich wird vorausgesetzt, dass die Entwicklung der LPS-Sprache schon so weit fortgeschritten ist, dass die Executable erzeugt werden kann. Die Executable wird von **Levels** zwingend benötigt, um die Sprache installieren zu können.