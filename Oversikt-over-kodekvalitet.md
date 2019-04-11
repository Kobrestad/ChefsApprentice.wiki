<h2>Overordnet arkitekturskisse</h2>
<img width="956" alt="Arkitekturskisse" src="https://user-images.githubusercontent.com/37066508/55951652-10307780-5c58-11e9-8d0c-12431dd4ddd2.png">

Alle komponenter i applikasjonen finnes beskrevet her. All kode er kommentert med doc-comments på en tydelig og lesbar måte. Dette gjør at det går an å selv generere javadocs fra kildekoden dersom en ønsker en mer nøyaktig beskrivelse av koden. Dersom en bruker IntelliJ kan dette gjøres med Tools->Generate JavaDoc. Velg “whole project”.

Ved “Other command line arguments” lim inn: `-encoding utf8 -docencoding utf8 -charset utf8`

<h2>Code coverage</h2>

![badges](https://user-images.githubusercontent.com/37066508/55951646-0f97e100-5c58-11e9-8459-23dc917c5b7f.png)

Når det gjelder testing har vi valgt å fokusere utelukkende på back-end. Dette fordi front-end er enklest å teste ved hjelp av trykking og er vanskelig å simulere med testverktøy.

![code-coverage](https://user-images.githubusercontent.com/37066508/55951647-0f97e100-5c58-11e9-8ce2-41b4242854db.png)

I denne litt mer detaljerte oversikten ser en at klassene som har med server-connections ikke er testet. Dette er ikke gjort ettersom det ikke er satt opp noen form for integration-testing for produktet. Hovedfunksjonaliteten i back-end ligger hovedsaklig i DBConnector og Serializer. Disse er henholdsvis dekket med 88% og 65%. Dette ser vi på som tilstrekkelig.