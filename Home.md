# Customer Segmentation Analysis Wiki

## Überblick 
Dieses Projekt dient der Durchführung einer Kunden-Segmentierungsanalyse. Ziel ist es, durch die Auswertung von Kundendaten unterschiedliche Kundengruppen zu identifizieren und gezielte Strategien für diese Segmente zu entwickeln.  

## Einführung  
Um das Projekt lokal auszuführen, befolgen Sie die folgenden Schritte:

1. **Projekt klonen und Abhängigkeiten installieren:**
   - Klonen Sie das Repository von GitHub.
   - Installieren Sie die erforderlichen Abhängigkeiten aus der Datei `requirements.txt`.

2. **Projekt mit Docker ausführen:**
   - Verwenden Sie das Dockerfile, um das Projekt in einem Docker-Container zu starten. Dies ermöglicht eine isolierte Umgebung, in der die Anwendung ausgeführt werden kann, ohne das lokale System zu beeinflussen.

## Nutzung
Um die Skripte und Modelle in diesem Projekt auszuführen, folgen Sie bitte diesen Schritten:

### Umgebung einrichten:
Stellen Sie sicher, dass alle Abhängigkeiten aus der Datei `requirements.txt` installiert sind. Dies kann in einem Terminal mit folgendem Befehl erfolgen:
```bash
pip install -r requirements.txt
```

### Explorative Datenanalyse (EDA) durchführen:
Führen Sie das EDA-Skript `eda.py` aus, um die Daten zu analysieren und zu visualisieren.
```bash
python src/eda.py
```

### Kundensegmentierungsmodell trainieren:
Verwenden Sie das Skript `Segmentierungsmodell.py`, um das Segmentierungsmodell zu erstellen.
```bash
python src/Segmentierungsmodell.py
```

### Modell testen und evaluieren:
Führen Sie Tests und Evaluierungen des trainierten Modells durch, um die Leistung zu überprüfen. Das Skript `Segmentierungsmodell.py` enthält alle erforderlichen Schritte zur Durchführung dieser Evaluierung. Sie können das Skript einfach erneut ausführen oder spezifische Funktionen dafür aufrufen.


### Ergebnisse interpretieren:
Überprüfen Sie die generierten Ergebnisse und visualisieren Sie die Kundensegmentierungen, um Erkenntnisse für Marketingstrategien abzuleiten.

## Datensatz
Das Projekt verwendet Kundendaten, die im `data`-Verzeichnis abgelegt sind. Diese Daten dienen zur Analyse und Identifizierung von Kundensegmenten.

## Quellcode
Im Verzeichnis `src` befindet sich der Python-Quellcode des Projekts, der die Datenverarbeitung, Modellierung und Analyse umfasst.
- `Segmentierungsmodell.py`: Implementierung des Segmentierungsmodells.
- `eda.py`: Skript zur Durchführung der explorativen Datenanalyse.

## GitHub Actions
Im Verzeichnis `.github/workflows` sind Automatisierungsszenarien für GitHub Actions hinterlegt. Die Datei `docker-image.yml` beschreibt einen Workflow, der den Prozess des Erstellens und Veröffentlichens eines Docker-Images automatisiert.

### Workflow-Details:
- **Name:** `Docker Build and Push`
  
- **Ereignisse (Triggers):**
  - Der Workflow wird ausgelöst, wenn Änderungen in den Branches `main` gepusht werden oder Pull-Requests in den Branch `main` gestellt werden.

- **Jobs:**
  - **build-and-push:** 
    - **Laufumgebung:** Der Job wird auf der neuesten Version von Ubuntu ausgeführt.
    
    - **Schritte:**
      1. **Checkout des Repositories:** Verwendet die Aktion `actions/checkout@v2`, um den Code aus dem Repository zu laden.
      2. **Docker Buildx einrichten:** Konfiguriert Docker Buildx für den Image-Bau.
      3. **Anmeldung bei Docker Hub:** Verwendet die `docker/login-action@v1`, um sich bei Docker Hub anzumelden. Die Zugangsdaten werden aus den GitHub Secrets abgerufen.
      4. **Docker-Image erstellen und pushen:** Mit der Aktion `docker/build-push-action@v2` wird das Docker-Image basierend auf dem Dockerfile im Projekt erstellt und anschließend zu Docker Hub hochgeladen. Das Image wird mit dem Tag `naimed16/customersegment:latest` versehen.
      5. **Abmeldung von Docker Hub:** Führt den Befehl `docker logout` aus, um sich von Docker Hub abzumelden.

## Mitwirken

Dieses Projekt ist Open Source und freut sich über Beiträge! Hier sind einige Möglichkeiten, wie Sie mitwirken können:

1. **Fehlerberichte:** Wenn Sie einen Fehler oder ein Problem finden, erstellen Sie bitte ein Issue im GitHub-Repository und beschreiben Sie das Problem detailliert.

2. **Feature-Anfragen:** Wenn Sie Ideen für neue Funktionen haben, können Sie ebenfalls ein Issue erstellen, um Ihre Vorschläge zu diskutieren.

3. **Pull Requests:** 
   - Forken Sie das Repository und erstellen Sie Ihre Änderungen in einem neuen Branch.
   - Stellen Sie sicher, dass Ihre Änderungen gut dokumentiert sind und den bestehenden Code-Standards entsprechen.
   - Reichen Sie einen Pull Request ein und beschreiben Sie die Änderungen, die Sie vorgenommen haben, sowie deren Zweck.

4. **Dokumentation:** 
   - Sie können zur Verbesserung der Dokumentation beitragen, indem Sie Vorschläge zur Klarheit und Struktur machen oder neue Abschnitte hinzufügen.

5. **Code-Reviews:** 
   - Helfen Sie, den Code zu überprüfen, wenn Pull Requests eingereicht werden. Ihre Rückmeldungen können entscheidend zur Qualität des Projekts beitragen.

6. **Tests:** 
   - Schreiben Sie Tests für bestehende oder neue Funktionen, um die Zuverlässigkeit des Projekts zu erhöhen.

7. **Community:** 
   - Beteiligen Sie sich an Diskussionen im Issues-Bereich oder in anderen Kommunikationskanälen, um Wissen und Ideen im Projektteam zu teilen.








