# Optilogic Projekt

## Projektets rammer

- **Prototype**: udgør ca. 10% af arbejdet.
- **Projektforløb**: typisk varighed ca. 6 måneder.
- **Projektperiode**: frem til december.

---

## Stakeholder

- **Mathias Gregersen** – Ingeniør i robotteknologi, teknisk lead hos Optilogic.

---

## Problemstilling

Projektet skal udvikle en **modularitetsorienteret løsning** med fokus på datahåndtering:

1. Opsamle data fra systemet.
2. Sende data.
3. Gemme data.
4. Præsentere data.

---

## Fokusområder

- **Back-end**: Docker-baseret.
- **Database**: Tidseriedatabase.
- **Frontend**: Tilgås via API (af hensyn til sikkerhed).
- **Muligt ekstra fokus**: Analyse af data i tidseriedatabasen.

---

## Mathias’ tekniske fokusområder

- **Edge / User interfacing**:
    - Opsætning skal være enkel og brugervenlig.
    - Optilogic bruger ESP32 med hostet web-interface.
    - Løsningen skal være self-hosted og minimalistisk.
- **Robusthed og self-recovery**:
    - Systemet skal kunne genstarte og gendanne sig selv.
- **Sikkerhed og kommunikation**:
    - TLS til backend-kommunikation.
    - API security.
    - MQTT-arkitektur (SparkplugB anbefales).
    - Scalable topic-arkitektur.
- **Back-end control**.
- **OTA (Over-the-Air updates)**:
    - Trådløs firmwareopdatering.
    - Udvikling i **ESP-IDF** (ikke Arduino, pga. performance).
    - RTOS bruges som framework (effektivt til microcontrollere).
- **Undervisningselementer**: Skal integreres i projektet.

---

## Centrale spørgsmål

- **Domæneviden**: Kunden har specialviden (fx som en murer har om murerarbejde), men mangler en løsning til opsamling, lagring og præsentation af data.
- **Edge device**: Skal baseres på **ESP32**.
- **Præsentation**: Skal ske med *live data* (ingen behov for at hente fra DB ved første iteration).
- **Frontend**: Kan udvikles med HTTP REST.

---

## Ukendt system

- Ventilationssystem på UCL, interface via **Modbus/RTU**.
- **Modbus**:
    - 1 plads = 16 bit (word).
    - 2 pladser = 32 bit (float).
    - Negative værdier kan give fejl (vises som meget store tal).
    - Dokumentation kan være utilstrækkelig – test altid selv.
- **Hardware**: Olimex ESP32-POE-ISO base board.
    - Hver gruppe får en enhed.
    - Må ikke forsynes via ethernet.
- **Platform**: Optilogic bruger PIO Arduino i stedet for PlatformIO.

---

## Værktøjer

### Tidseriedatabaser

1. **QuestDB** – Optilogics eget valg, lightweight og SQL-venlig.
2. **InfluxDB** – industristandard.

### MQTT

- **PsychicMqttClient** (kun til ESP32).
- **SparkplugB** (embeddedsparkplugnode).
- **Mosquitto ACL** – dynamisk access control.

### Webserver

- **ESPasyncwebserver** (me-no-dev).

### Modbus

- **eModbus** – client library.

---

## Projektformalia

- Rapport udformes som **standard akademisk rapport** (uden konklusion).
- Primært teknisk dokumentation, målrettet et teknisk publikum.
- Kilder skal anvendes.
- **Regel #1**: Vi må ikke give op.
- **Arbejdsmåde**:
    - Skriv løbende, mens viden er frisk.
    - Undgå "projekt-overvejelse" – fokus skal være systemorienteret.
