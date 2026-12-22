# 02 · Systemkontext

![Kontext](kontext.drawio.svg)

## Nachbarn und Schnittstellen

| Nachbar | Richtung | Schnittstelle | Zweck |
|---|---|---|---|
| Besucher | ruft | `demo-table.xhtml` | Tabelle ausprobieren |
| plaintext-root | stellt bereit | `pt:tableSettings`, Security, Flyway | Baustein und Rahmen |
| plaintext-demo-daten | füllt | `demo_product` | Beispieldaten |
