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
| [Server](Webserver)         | string     | Apache (2.4)                      |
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

## Aus Crawls extrahierbare Daten:

| Name                        | Datentyp   |                                   |
|-----------------------------|------------|-----------------------------------|
| ***ID***                    | int64      |                                   |
| valides XML (XHTML)         | bool       |                                   |
| Tracking Code               | string[]   | Piwik,Google-Analytics            |
| Social Buttons              | string[]   | Facebook,Instagram,Google+        |
| Content-Länge               | int        |                                   |
| Header-Länge                | int        |                                   |
