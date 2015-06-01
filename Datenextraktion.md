## BBC Beispiel

https://gist.github.com/Smerity/e750f0ef0ab9aa366558#file-bbc-pretty-wat

## Aus Metadaten extrahierbare Daten:

| Name                        | Datentyp   | Beispiele                         |
|-----------------------------|------------|-----------------------------------|
| **ID**                      | string     |                                   |
| *Crawl* (Name/ID)           | string     | 2015-March                        |
| *Paket* (Name/ID)           | string     | CC-MAIN-20150226074103-00177-...  |
| Zeitstempel                 | timestamp  | Zeitpunkt des Crawls              |
| URL                         | string     | http://test.test/cool.html?lng=de |
| -> *Domain*                 | string     | test.test                         |
| -> *TLD*                    | string     | test                              |
| -> *Public Suffix*          | string     | amazon.co.uk -> co.uk ([Details]) |
| ->  Path                    | string     | cool.html                         |
| ->  Sprachen                | string     | de                                |
| Server                      | string     | Apache (2.4)                      |
| Caching                     | bool       | weitere Metadaten (TTL)           |
| Kompression                 | bool/str   | weitere Metadaten (Typ, Stärke)   |
| Cookies                     | bool       | weitere Metadaten (Keys)          |
| MIME-Typ                    | string     | text/html                         |
| Encoding                    | string     | UTF-8                             |
| Populäre Skripte            | string[]   | jquery,angular                    |
| Populäre Styles             | string[]   | bootstrap                         |
| Hosting auf eigener Domain  | bool       | CDN ja/nein                       |
| Grad Links intern/extern    | int[2]     | 27/18                             |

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
