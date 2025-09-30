

\## 🧭 \*\*Gesamtprozess – Ausbaustufe 1 des Vollmachtsregisters\*\*



Das System besteht aus mehreren Komponenten, die miteinander über definierte Schnittstellen kommunizieren. Ziel ist die Verwaltung von Vorsorgevollmachten über ein zentrales Backend (VR BE), das mit anderen Systemen wie dem ZVR, dem VSL Archiv und dem File Host interagiert.



---



\### 🧩 \*\*Systemkomponenten im Diagramm\*\*

1\. \*\*ZVR (Zentrales Vorsorgeregister)\*\*  

&nbsp;  → liefert Metadaten, Dokumente, Signaturdateien  

&nbsp;  → sendet Löschaufträge  

&nbsp;  → ergänzt Berechtigungen



2\. \*\*VR BE (Vollmachtsregister Backend)\*\*  

&nbsp;  → zentrale Logik zur Verarbeitung, Speicherung und Prüfung  

&nbsp;  → REST-Endpunkte für alle Anwendungsfälle  

&nbsp;  → speichert Metadaten und Berechtigungen  

&nbsp;  → ruft externe Services auf



3\. \*\*BS (Berechtigungssystem)\*\*  

&nbsp;  → prüft, ob ein Akteur Zugriff auf eine Vollmacht hat  

&nbsp;  → ergänzt Berechtigungen



4\. \*\*VSL (Vollmachtsarchiv)\*\*  

&nbsp;  → archiviert Dokumente  

&nbsp;  → prüft Signaturen  

&nbsp;  → liefert Prüfergebnisse  

&nbsp;  → löscht Dokumente



5\. \*\*File Host\*\*  

&nbsp;  → temporärer Speicher für Dokumente und Signaturen  

&nbsp;  → Upload/Download durch VR BE und VSL



6\. \*\*IDP/Login-Manager\*\*  

&nbsp;  → stellt Authentifizierungs-Token bereit  

&nbsp;  → Token enthält Benutzer-, Gruppen- und Rolleninformationen



---



\### 🔄 \*\*Ablauf der wichtigsten Prozesse\*\*



\#### 📌 \*\*1. Vollmacht erstellen (V-01)\*\*

\- ZVR sendet Metadaten + Dokumente

\- VR BE prüft Konsistenz, Hash, PDF/A

\- Dokumente werden im File Host gespeichert

\- VSL prüft Signaturen, archiviert Dokumente

\- VR BE speichert alles in DB, löscht temporäre Dateien

\- Rückgabe an ZVR



\#### 📌 \*\*2. Vollmacht einsehen (V-03)\*\*

\- ZVR sendet AOID

\- VR BE ruft Metadaten ab

\- Dokument wird aus VSL über File Host geladen

\- Rückgabe an ZVR



\#### 📌 \*\*3. Vollmacht löschen (V-05)\*\*

\- Scheduler prüft Löschaufträge im ZVR

\- VR BE prüft Berechtigung der beauftragenden Person

\- Dokumente werden in VSL und DB gelöscht

\- Löschprotokoll wird erstellt

\- Rückmeldung an ZVR



\#### 📌 \*\*4. Berechtigung prüfen (B-01)\*\*

\- VR BE ruft BS auf mit AOID, Aktion, Token

\- BS prüft ODER-verknüpfte Berechtigungen

\- Rückgabe: true/false



\#### 📌 \*\*5. Berechtigungen ergänzen (B-02)\*\*

\- ZVR sendet neue Berechtigungen

\- VR BE prüft Berechtigung zur Ergänzung

\- Neue Berechtigungen werden gespeichert

\- Protokollierung erfolgt



---



\### 📋 \*\*Besonderheiten im Prozess\*\*

\- Keine Kapselung von File Host und VSL → verteilte Transaktionen

\- Synchroner REST-Aufruf mit IDP-Token

\- Keine Migration bestehender Daten

\- Keine Massenabfrage-Erkennung

\- Sicherheitsrisiken bei Lösch- und Berechtigungsprozessen über ZVR



---


Hier ist der \*\*vollständige Ablauf\*\* der technischen Umsetzung des \*\*Vollmachtsregister-Backends (VR BE)\*\* in \*\*Ausbaustufe 1\*\*, wie im Dokument beschrieben. Ich habe die Abläufe aus den Anwendungsfällen und Architekturabschnitten strukturiert und verständlich zusammengefasst:



---



\## 🧩 \*\*Systemkomponenten\*\*

\- \*\*VR BE\*\*: Zentrales Backend für Vollmachten

\- \*\*BS\*\*: Berechtigungssystem (Teil des VR BE)

\- \*\*ZVR\*\*: Zentrales Vorsorgeregister

\- \*\*VSL\*\*: Vollmachtsarchiv

\- \*\*File Host\*\*: Zwischenspeicher für Dokumente

\- \*\*IDP/Login-Manager\*\*: Authentifizierungssystem



---



\## 🔄 \*\*Ablauf der wichtigsten Anwendungsfälle\*\*



\### 🔹 \*\*V-01: Vollmacht erstellen\*\*

1\. \*\*ZVR\*\* sendet Metadaten, Dokument und ggf. Signaturdateien.

2\. \*\*VR BE\*\* prüft Konsistenz, Hash und PDF/A-Konformität.

3\. Dokumente werden an \*\*File Host\*\* übergeben und zwischengespeichert.

4\. \*\*VSL\*\* lädt Dokumente, prüft Signaturen, archiviert und liefert Prüfergebnisse.

5\. \*\*VR BE\*\* speichert Metadaten und Berechtigungen in DB.

6\. Dokumente werden aus \*\*File Host\*\* gelöscht.

7\. Rückgabe der Metadaten an ZVR.



> ⚠️ Hinweis: Keine Kapselung von File Host und VSL → Transaktion verteilt → Integrationsrisiken



---



\### 🔹 \*\*V-02: Metadaten einsehen\*\*

1\. \*\*ZVR\*\* übergibt AOID.

2\. \*\*VR BE\*\* ruft Metadaten aus DB ab.

3\. Konsistenzprüfung.

4\. Rückgabe der Metadaten.



---



\### 🔹 \*\*V-03: Vollmacht einsehen\*\*

1\. \*\*ZVR\*\* übergibt AOID.

2\. \*\*VR BE\*\* ruft Metadaten ab.

3\. Dokumentabruf aus \*\*VSL\*\* → Export nach \*\*File Host\*\*.

4\. \*\*VR BE\*\* lädt Dokument aus \*\*File Host\*\*, löscht es danach.

5\. Rückgabe von Metadaten und Dokument (PDF/TIFF).



> ⚠️ Hinweis: Auch hier keine Kapselung → Integrationsprobleme möglich



---



\### 🔹 \*\*V-05: Veraltete Vollmachten löschen\*\*

1\. \*\*VR BE\*\* prüft regelmäßig per Scheduler auf Löschaufträge im ZVR.

2\. \*\*ZVR\*\* liefert Liste mit AOIDs, Löschgrund, beauftragende Person.

3\. Für jede AOID:

&nbsp;  - Prüfen, ob Metadaten vorhanden.

&nbsp;  - Prüfen, ob beauftragende Person berechtigt ist.

&nbsp;  - Löschen in \*\*VSL\*\* und DB.

4\. Protokollierung aller Löschaktionen (4 Jahre Aufbewahrung).

5\. Rückmeldung nur bei erfolgreicher Löschung an ZVR.



> ⚠️ Hinweis: Löschen über ZVR erhöht Risiko bei Kompromittierung



---



\### 🔹 \*\*B-01: Berechtigung prüfen\*\*

1\. \*\*VR BE\*\* übergibt AOID, Aktion, IDP-Token an \*\*BS\*\*.

2\. \*\*BS\*\* prüft Berechtigungen (Benutzer, Gruppen, Rollen).

3\. Rückgabe: true/false



> Logik basiert auf ODER-Verknüpfung der Berechtigungsdatensätze



---



\### 🔹 \*\*B-02: Berechtigungen ergänzen\*\*

1\. \*\*ZVR\*\* übergibt AOID, neue Berechtigungen, UUID der beauftragenden Person, Grund.

2\. \*\*VR BE\*\* prüft Konsistenz und Berechtigung (via B-01).

3\. Neue Berechtigungen werden gespeichert.

4\. Protokollierung der Änderungen (4 Jahre Aufbewahrung).

5\. Rückmeldung: Erfolg/Nicht-Erfolg



> ⚠️ Hinweis: Auch hier hohes Risiko bei ZVR-Kompromittierung



---



\## 🛠️ \*\*Technische Rahmenbedingungen\*\*

\- \*\*Synchroner REST-Aufruf\*\* mit IDP-Token

\- \*\*Keine Migration\*\* bestehender Daten

\- \*\*Keine Massenabfrage-Erkennung\*\* (durch Nachbarsysteme abgesichert)

\- \*\*PDF/A-Prüfung\*\* via externe Bibliothek

\- \*\*Datenbank\*\*: Oracle 19

\- \*\*Betrieb\*\*: Kubernetes/OKD

\- \*\*Technologiestack\*\*: wie UVZ/VVZ



---



Die \*\*Abbildung zum Systemkontext\*\* im Dokument beschreibt die \*\*technische Architektur\*\* und die \*\*Kommunikation zwischen den beteiligten Systemen\*\* im Rahmen der Ausbaustufe 1 des Vollmachtsregisters (VR BE). Da die Grafik selbst nicht extrahierbar ist, erkläre ich sie \*\*vollständig und strukturiert\*\* anhand der Beschreibung im Text.



---



\## 🧭 \*\*Systemkontext – Übersicht und Erklärung\*\*



Die Architektur besteht aus einem zentralen Backend (VR BE), das über definierte Schnittstellen mit mehreren Nachbarsystemen kommuniziert. Die Komponenten sind:



\### 🔹 \*\*1. ZVR (Zentrales Vorsorgeregister)\*\*

\- \*\*Rolle\*\*: Externe Quelle für Vollmachten

\- \*\*Funktion\*\*:

&nbsp; - Übergibt Metadaten, Dokumente und Signaturen

&nbsp; - Ergänzt Berechtigungen

&nbsp; - Sendet Löschaufträge

\- \*\*Schnittstelle\*\*: Eingang S1, Ausgang S5



---



\### 🔹 \*\*2. VR BE (Vollmachtsregister Backend)\*\*

\- \*\*Rolle\*\*: Zentrale Verarbeitungseinheit

\- \*\*Funktion\*\*:

&nbsp; - Speichert und verwaltet Vollmachten

&nbsp; - Prüft Konsistenz, Hash, PDF/A

&nbsp; - Kommuniziert mit File Host, VSL, Berechtigungssystem

&nbsp; - Führt Löschungen und Berechtigungsprüfungen durch

\- \*\*Schnittstellen\*\*:

&nbsp; - Eingang S1 (ZVR)

&nbsp; - Ausgang S2 (VSL)

&nbsp; - Ausgang S3 (BS intern)

&nbsp; - Ausgang S5 (ZVR Löschaufträge)

&nbsp; - Ausgang S6 (File Host)

&nbsp; - Ausgang S7 (IDP/Login-Manager)



---



\### 🔹 \*\*3. Berechtigungssystem (BS)\*\*

\- \*\*Rolle\*\*: Prüfung und Verwaltung von Zugriffsrechten

\- \*\*Funktion\*\*:

&nbsp; - Prüft, ob ein Akteur berechtigt ist

&nbsp; - Ergänzt Berechtigungen

\- \*\*Schnittstellen\*\*:

&nbsp; - Eingang S3 (intern vom VR BE)

&nbsp; - Ausgang S4 (Policy Manager)



---



\### 🔹 \*\*4. VSL (Vollmachtsarchiv)\*\*

\- \*\*Rolle\*\*: Langzeitspeicher für Dokumente

\- \*\*Funktion\*\*:

&nbsp; - Archiviert Dokumente

&nbsp; - Führt Signaturprüfungen durch

&nbsp; - Löscht Dokumente

\- \*\*Schnittstelle\*\*: Ausgang S2



---



\### 🔹 \*\*5. File Host\*\*

\- \*\*Rolle\*\*: Temporärer Zwischenspeicher

\- \*\*Funktion\*\*:

&nbsp; - Speichert Dokumente und Signaturen

&nbsp; - Ermöglicht Upload/Download

&nbsp; - Löscht temporäre Dateien nach Verarbeitung

\- \*\*Schnittstelle\*\*: Ausgang S6



---



\### 🔹 \*\*6. IDP/Login-Manager\*\*

\- \*\*Rolle\*\*: Authentifizierung

\- \*\*Funktion\*\*:

&nbsp; - Erstellt IDP-Token für technische Benutzer

&nbsp; - Token enthält Benutzer-, Gruppen- und Rolleninformationen

\- \*\*Schnittstelle\*\*: Ausgang S7



---



\## 🔄 \*\*Kommunikationsfluss (vereinfacht)\*\*

1\. \*\*ZVR → VR BE\*\*: Übergibt Daten zur Vollmacht

2\. \*\*VR BE → File Host\*\*: Speichert Dokumente temporär

3\. \*\*VR BE → VSL\*\*: Archiviert Dokumente, prüft Signaturen

4\. \*\*VR BE → BS\*\*: Prüft Berechtigungen

5\. \*\*VR BE → ZVR\*\*: Meldet Löschungen zurück

6\. \*\*VR BE → IDP\*\*: Authentifizierung des technischen Users



---



\## ⚙️ \*\*Technische Rahmenbedingungen\*\*

\- \*\*Synchroner REST-Aufruf\*\* mit IDP-Token

\- \*\*Keine Kapselung\*\* zwischen File Host und VSL → verteilte Transaktionen

\- \*\*Keine Migration\*\* bestehender Daten

\- \*\*Technologiestack\*\*: Oracle 19, Kubernetes/OKD, YAML-Konfiguration

\- \*\*Late Platform Integration\*\*: Entwicklung mit Mock-Services vor finaler Integration



---



