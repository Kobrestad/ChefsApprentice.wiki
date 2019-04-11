<h1>Nye krav</h1>
Fremtidige krav utarbeides og prioriteres i samarbeid med kunden. Vi vil forsikre oss om at kravene er integrerbare med produktet, og anbefaler den smidige arbeidsmetodikken Scrum.

<h1>Kodeendring</h1>
Ettersom vi har en lisens som gir alle mulighet til å jobbe videre med prosjektet, tar gruppen i mot alle <i>merge-requests</i> som gjennomgåes av utviklere i gruppen før <i>merging</i>. 

<h1>Produkteiers involvering</h1>
Gruppen har diskutert hvordan produkteier ser for seg produktet i fremtiden. I tillegg har gruppen flere brukerhistorier som må plasseres i fremtidige sprinter.

<h1>Releaseprosessen</h1>
Gruppen har implementert CI for å forsikre kodekvalitet ved <i>merging</i>. Ettersom produktet ikke er en nettside har gruppen ikke klart å implementere CD enda. Dette implementeres i fremtiden ved å bygge kjørbare jar-filer som <i>deployes</i> direkte til GitLab i form av <i>releases</i>.


<h1>Tredjepartskodebase</h1>
Foreløpig har gruppen brukt tredjeparts-APIet sitt <a href="https://www.themealdb.com/api.php">developer-token</a> som er tillat for utdanningsbruk. Ved deploying av applikasjonen må en verifisert token etterspørres. Tredjepartskodebaser som er brukt, er spesifisert ved versjonsnummer, men bør gå greit å oppdatere.

<h1>Integrasjon</h1>
Dersom nye kunder ønsker å integrere applikasjonen med allerede eksisterende løsninger, ligger kildekoden vår fritt ute til å brukes. Samtidig ligger det også ute et <a href="https://github.com/Kobrestad/ChefsApprentice/blob/master/gruppe79.sql">sql-script</a> som gjør at kunden selv kan sette opp sin egen database, og konfigurere applikasjonen til å bruke denne.