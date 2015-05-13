# CommonCrawl - Analyse - CSV-Output

## Aus Metadaten (WAT-Dateien) extrahierbare Daten:

| Name                        | Datentyp   |                                   |
|-----------------------------|------------|-----------------------------------|
| **ID**                      | int32/64   |                                   |
| *Crawl* (Name/ID)           | int/str    | Kennzeichnung für Crawl           |
| *Paket* (Name/ID)           | int/str    | Kennzeichnung für Paket in Crawl  |
| Zeitstempel                 | date/time  | Zeitpunkt des Crawls              |
|   Crawl, Paket, URL         | date/time  | einzelne Felder für jeden Typ?    |
| URL                         | str        |                                   |
|   *Domain*                  | str        | oder Ref-ID auf Domain            |
|     *TLD*                   | str        | oder auch ID für Taxonomie        |
|   Path                      | str        | (mit oder ohne ?/#)               |
|     Länge                   | int16      |                                   |
|     Sprachen                | bool/str   | in Path enthaltene Sprachen       |
| Server                      | str        | mit Version?                      |
| Caching                     | bool       | weitere Metadaten (TTL)           |
| Kompression                 | bool/str   | weitere Metadaten (Typ, Stärke)   |
| MIME-Typ                    | str        | oder ID auf Taxonomie             |
| Encoding                    | str        |                                   |
| Cookies                     | bool/str   | weitere Metadaten (Keys)          |
| Content-Länge               | int32      |                                   |
| Header-Länge                | int32      |                                   |


## Aus Crawls (WARC-Dateien) extrahierbare Daten:

| Name                        | Datentyp   |                                   |
|-----------------------------|------------|-----------------------------------|
| ***ID***                    | int32/64   | ID auf URL                        |
| valides XML                 | bool       | (XHTML), Verwendung Schema?       |
| Verwendung von Skripten     | bool/int8  | ja/nein, Anzahl (im Body)         |
|   bestimmte Skripte         | bool       | z. B. jquery, ...                 |
|   ...                       | bool       |                                   |
| Verwendung von Styles       | bool/int8  | ja/nein, Anzahl                   |
|   bestimmte                 | bool       | z. B. bootstrap                   |
|   ...                       | bool       |                                   |
| Hosting auf eigener Domain  | bool       | oder Verwendung CDNs (welche?)    |
|   Verhältnis intern/extern  | float      | oder nominelle Werte              |
| Out-Degree (intern)         | int8       |                                   |
| Out-Degree (extern)         | int8       |                                   |
| Benutzung bestimmter Header | bool       | für bestimmte jeweils eine Spalte |
|   ...                       |            |                                   |


