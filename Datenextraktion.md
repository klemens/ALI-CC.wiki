## Verteilte Extraktion

| WAT-Paket                                     | Zuständiger Server | Status  |
|-----------------------------------------------|--------------------|---------|
| wat-paths-2015-18-shuffled-3832944131-part-00 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-01 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-02 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-03 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-04 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-05 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-06 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-07 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-08 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-09 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-10 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-11 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-12 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-13 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-14 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-15 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-16 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-17 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-18 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-19 | aspra8.fmi         |         |

## BBC Beispiel

https://gist.github.com/Smerity/e750f0ef0ab9aa366558#file-bbc-pretty-wat

## Aus Metadaten extrahierbare Daten:

| Name                        | Datentyp   | Beispiele                         |
|-----------------------------|------------|-----------------------------------|
| **ID**                      | uint128    |                                   |
| Zeitstempel                 | string     | Zeitpunkt des Crawls (ISO 8601)   |
| -> *Protokoll*              | bool       | http[s]                           |
| -> *Hostname*               | string     | amazon.co.uk                      |
| -> *TLD*                    | string     | uk                                |
| -> *Public Suffix*          | string     | co.uk ([Details])                 |
| ->  Pfadtiefe               | uint8      | cool.html                         |
| ->  Pfadlänge               | uint16     | cool.html                         |
| [Server](Webserver)         | string     | apache                            |
| IP-Version 6                | bool       | IPv6                              |
| Caching                     | bool       | weitere Metadaten (TTL)           |
| Kompression                 | bool/str   | weitere Metadaten (Typ, Stärke)   |
| Cookies                     | uint16     | Anzahl Cookies                    |
| MIME-Typ                    | string     | text/html                         |
| Encoding                    | string     | UTF-8                             |
| Populäre Skripte            | string[]   | jquery,angular (clustering)       |
| Populäre Styles             | string[]   | bootstrap (clustering)            |
| Hosting auf eigener Domain  | bool       | CDN ja/nein                       |
| Grad Links intern/extern    | uint16[2]  | 27/18                             |

[Details]: https://publicsuffix.org/
