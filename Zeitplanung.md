# Zeitplanung

```mermaid
gantt
    title GesamtPlanung
    dateFormat  DD-MM-YYYY
    Semesterbeginn         :done, 2024-10-9, 1d
    Projekt fertigstellung :crit, 2024-12-18, 1d
    Semesterenden          :crit, 2025-1-17, 1d

```
```mermaid
gantt
    title ZeitplanungTracking
    dateFormat  DD-MM-YYYY
    section Section
    A task           :a1, 2014-01-01, 30d
    Another task     :after a1  , 20d
    section Another
    Task in sec      :2014-01-12  , 12d
    another task      : 24d
```