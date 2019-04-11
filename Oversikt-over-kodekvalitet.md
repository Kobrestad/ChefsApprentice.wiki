<h2>Overordnet arkitekturskisse</h2>
<img src="uploads/de15a1ab8ab20ad12c4e329c1a2da953/arkitekturskisse.PNG" alt="arkitekturskisse">

Alle komponenter i applikasjonen finnes beskrevet her. All kode er kommentert med doc-comments på en tydelig og lesbar måte. Dette gjør at det går an å selv generere javadocs fra kildekoden dersom en ønsker en mer nøyaktig beskrivelse av koden. Dersom en bruker IntelliJ kan dette gjøres med Tools->Generate JavaDoc. Velg “whole project”.

Ved “Other command line arguments” lim inn: `-encoding utf8 -docencoding utf8 -charset utf8`

<h2>Code coverage</h2>

[![pipeline status](https://gitlab.stud.idi.ntnu.no/programvareutvikling-v19/gruppe-79/badges/masterpom/pipeline.svg)](https://gitlab.stud.idi.ntnu.no/programvareutvikling-v19/gruppe-79/commits/masterpom)
[![coverage report](https://gitlab.stud.idi.ntnu.no/programvareutvikling-v19/gruppe-79/badges/master/coverage.svg)](https://gitlab.stud.idi.ntnu.no/programvareutvikling-v19/gruppe-79/commits/master)

Når det gjelder testing har vi valgt å fokusere utelukkende på back-end. Dette fordi front-end er enklest å teste ved hjelp av trykking og er vanskelig å simulere med testverktøy.

![tester](uploads/fa0d47f41dc068d0811235aaa1737d85/tester.PNG)

I denne litt mer detaljerte oversikten ser en at klassene som har med server-connections ikke er testet. Dette er ikke gjort ettersom det ikke er satt opp noen form for integration-testing for produktet. Hovedfunksjonaliteten i back-end ligger hovedsaklig i DBConnector og Serializer. Disse er henholdsvis dekket med 88% og 65%. Dette ser vi på som tilstrekkelig.