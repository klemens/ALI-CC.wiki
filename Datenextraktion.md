## Verteilte Extraktion

| WAT-Paket                                     | Zuständiger Server | Status  |
|-----------------------------------------------|--------------------|---------|
| wat-paths-2015-18-shuffled-3832944131-part-00 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-01 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-02 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-03 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-04 | asa.crpt.de        |         |
| wat-paths-2015-18-shuffled-3832944131-part-05 | asa.crpt.de        | **fertig** |
| wat-paths-2015-18-shuffled-3832944131-part-06 | asa.crpt.de        | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-07 | asa.crpt.de        | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-08 | asa.crpt.de        | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-09 | asa.crpt.de        | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-10 | aspra8.fmi         | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-11 | aspra8.fmi         | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-12 | aspra8.fmi         | **fertig*** |
| wat-paths-2015-18-shuffled-3832944131-part-13 | aspra8.fmi         | **fertig** |
| wat-paths-2015-18-shuffled-3832944131-part-14 | aspra8.fmi         | läuft   |
| wat-paths-2015-18-shuffled-3832944131-part-15 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-16 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-17 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-18 | aspra8.fmi         |         |
| wat-paths-2015-18-shuffled-3832944131-part-19 | aspra8.fmi         |         |

\* Aufgrund falscher Annahmen über die Eindeutigkeit der Dateinamen wurden einige Ergebnisdateien überschrieben. Das Problem wurde am 01.07.2015 behoben und ein Großteil der überschriebenen Dateien (bis auf am selben Tag überschriebene Dateien) konnte aus den täglichen Backups wiederhergestellt werden.

## BBC Beispiel

https://gist.github.com/Smerity/e750f0ef0ab9aa366558#file-bbc-pretty-wat

## Aus Metadaten extrahierbare Daten:

| Name                        | Datentyp   | Beschreibung / _Beispiele_        |
|-----------------------------|------------|-----------------------------------|
| ID                          | uint128    | Als Hex-Zahl                      |
| Zeitstempel                 | string     | In ISO 8601                       |
| Protokoll                   | bool       | https ja/nein                     |
| Hostname                    | string     | _amazon.co.uk_                    |
| TLD                         | string     | _uk_                              |
| Public Suffix               | string     | _co.uk_ ([Details])               |
| Pfadtiefe                   | uint8      | test/cool/cool.html -> _3_        |
| Pfadlänge                   | uint16     | test/cool/cool.html -> _19_       |
| [Server](Webserver)         | string     | _apache_                          |
| Kompression                 | bool       | gzip/deflate in Content-Encoding  |
| Cookies                     | bool       | Set-Cookie vorhanden              |
| MIME-Typ                    | string     | _text/html_                       |
| Charset                     | string     | _utf_/_windows_/_iso-8859_        |
| Hosting auf eigener Domain  | bool       | CDN ja/nein                       |
| Interne Links               | uint16     | # relative Links + gleicher Host  |
| Externe Links               | uint16     | # ausgehende Links                |

[Details]: https://publicsuffix.org/

## Datenbank-Schema

```sql
CREATE TABLE "meta"."meta" (
    "uuid"              CHARACTER (32) NOT NULL,
    "timestamp"         TIMESTAMP NOT NULL,
    "url_https"         BOOLEAN NOT NULL,
    "url_hostname"      CHARACTER LARGE OBJECT NOT NULL,
    "url_tld"           CHARACTER VARYING (24) NOT NULL,
    "url_suffix"        CHARACTER VARYING (43) NULL,
    "url_path_depth"    TINYINT NOT NULL,
    "url_path_lenght"   SMALLINT NOT NULL,
    "server"            CHARACTER VARYING (13) NULL,
    "compression"       BOOLEAN NOT NULL,
    "cookies"           BOOLEAN NOT NULL,
    "mime"              CHARACTER VARYING (255) NULL,
    "charset"           CHARACTER VARYING (9) NULL,
    "cdn"               BOOLEAN NOT NULL,
    "links_internal"    SMALLINT NOT NULL,
    "links_external"    SMALLINT NOT NULL
);
```
