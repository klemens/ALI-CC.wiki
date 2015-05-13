## Aus Metadaten extrahierbare Daten:

| Name                        | Datentyp   | Beispiele                         |
|-----------------------------|------------|-----------------------------------|
| **ID**                      | int64      |                                   |
| *Crawl* (Name/ID)           | string     | 2015-March                        |
| *Paket* (Name/ID)           | string     | CC-MAIN-20150226074103-00177-...  |
| Zeitstempel                 | timestamp  | Zeitpunkt des Crawls              |
| URL                         | string     | http://test.test/cool.html?lng=de |
| -> *Domain*                 | string     | test.test                         |
| -> *TLD*                    | string     | test                              |
| ->  Path                    | string     | cool.htm                          |
| ->  Sprachen                | string     | de                                |
| Server                      | string     | Apache (2.4)                      |
| Caching                     | bool       | weitere Metadaten (TTL)           |
| Kompression                 | bool/str   | weitere Metadaten (Typ, Stärke)   |
| Cookies                     | bool       | weitere Metadaten (Keys)          |
| MIME-Typ                    | string     | text/html                         |
| Encoding                    | string     | UTF-8                             |
| Populäre Skripte            | string[]   | jquery,angular                    |
| Populäre Styles             | string[]   | bootstrap                         |
| Hosting auf eigener Domain  | bool       | oder Verwendung CDNs (welche?)    |


## Aus Crawls extrahierbare Daten:

| Name                        | Datentyp   |                                   |
|-----------------------------|------------|-----------------------------------|
| ***ID***                    | int32/64   | ID auf URL                        |
| valides XML                 | bool       | (XHTML), Verwendung Schema?       |
| Tracking Code               | string[]   | Piwik,Google-Analytics            |
| Social Buttons              | string[]   | Facebook,Instagram,Google+        |
| ->  Grad intern/extern      | float      | oder nominelle Werte              |
| Out-Degree (intern)         | int8       |                                   |
| Out-Degree (extern)         | int8       |                                   |
| Benutzung bestimmter Header | bool       | für bestimmte jeweils eine Spalte |
| Content-Länge               | int        |                                   |
| Header-Länge                | int32      |                                   |
