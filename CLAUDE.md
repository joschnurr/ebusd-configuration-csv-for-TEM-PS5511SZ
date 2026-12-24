# ebusd-CSV für TEM PS 5511 SZ – Hinweise für Claude Code

Das Repo besteht aus einer Message-Definition für [ebusd](https://github.com/john30/ebusd):
`tem/fc.ps551.HW7878.SW3178.hv35.csv`. Bedeutung und Herkunft der Register stehen in `README.md`.

## Regeln

- **Der Dateiname gehört zur Erkennung.** ebusd lädt die Datei nach dem Scan (`TEM/PS551/SW3178/HW7878`,
  Slave `fc`). Nicht umbenennen.
- **Message-Namen bleiben stabil.** Sie sind zugleich MQTT-Themen (`ebusd/PS551/<Name>`), an denen Sensoren hängen.
- **Nur lesen.** Die CSV fragt mit Befehl `0900` ab. Schreibende Messages nicht ohne ausdrücklichen Auftrag
  ergänzen, der Regler steuert eine echte Heizungsanlage.
- Jede Message braucht eine feste Priorität (`r5` oft, `r9` selten), sonst fragt ebusd sie nicht von selbst ab.
  Der Bus ist langsam: selten geänderte Werte mit `r9`.
- Registeradressen stehen in der CSV als Little Endian, im README in normaler Schreibweise (z. B. `F5A8`).
- **Bedeutungen nur mit Beleg eintragen** (Vergleich mit dem Display oder Aufzeichnung). Vermutungen als solche
  kennzeichnen und unter „Offene Punkte“ im README führen.
- CSV und Tabellen im README gemeinsam ändern.
- Doku und Commits auf Deutsch. Keine privaten Daten, das Repo ist öffentlich.

## Prüfen

Eine CI gibt es nicht. Geprüft wird an einem laufenden ebusd, das nur mit Zustimmung neu starten:

    ebusctl find -c PS551
    ebusctl read -c PS551 TBU_temperature

Ohne diesen Test nicht als geprüft melden.
