Developer Rapids
================


Inspirasjonen
-------------

En beskrivelse av devhose from Schibsted, som til en viss grad har inspirert dette konseptet.

Hvis man ønsker å måle noe, så er det to fremgangsmåter man kan bruke:

- Gå inn i systemet der tingen skjer, måle det man ønsker å måle, og eksponere disse metrikkene, samle disse og lage dashboard
- Gå inn i systemet der tingen skjer, sende en melding som beskriver tingen, samle disse meldingene et sted og måle det man ønsker å måle der, og lage dashboard

Den første modellen er det vi kjenner med for eksempel Prometheus og Grafana. Den andre modellen er i stor grad slik man gjør Webanalytics.

Devhose i Schibsted følger den andre modellen. De samler inn hendelser rundt omkring i alle relevante systemer og sender dem til ett sted, og så gjør de målinger der. Men en ting denne modellen utløser som du ikke får i den andre modellen er at du kan gjøre mer enn å måle. Du kan agere.

Devhose ble brukt til å sammenligne metrikker på tvers av team, organisasjoner og land. Men den ble også brukt til å lage en bedre utvikleropplevelse i form av forskjellige bots som agerte på hendelsene som ble samlet inn i devhose. De hadde github-bots, slack-bots, osv.

I steden for at alle som ville lage en github-bot måtte integrere seg med Github API'et, så trengte man bare å integrere med devhose, og så var man i gang.

Implementasjon
--------------

Devhose i Schibsted hadde noen snodige implementasjonsdetaljer, mye pga. historikk og hvem de skulle integreres med. Vi kan (og bør) gjøre andre valg, men noen ideer og tanker er nyttig å ta med seg videre.

### Datamodell

Alle hendelser bør innordnes i en felles datamodell. Her bør man finne frem til et sett med generiske typer, og finne fornuftige måter å tilpasse hendelsen til modellen. Modeller fra schema.org og tilsvarende er et godt utgangspunkt.

Et eksempel kan være at vi bygger hendelsen på samme måte som en setning: Subjekt, Verb og Objekt.

    Team Bømlo opprettet en PR på navikt/aiven-iac
    ^-Subjekt^ ^-Verb--------^    ^-Object-------^

### Innsamling

Jeg tror vår devrapid bør være et Kafka topic. I noen tilfeller ønsker vi å samle events fra systemer som vi ikke kan endre selv, der må vi lage en app som henter inn events og publiserer på devrapid topic (eksempel er Github events, Kubernetes events osv). I andre tilfeller ønsker vi events fra et system som allerede publiserer events på et topic men med feil datamodell. Da må vi lage en applikasjon som kan transformere eventene og republisere på devrapid.

Mye av det vi ønsker å gjøre kan gjøres direkte på kafka topicet, men vi bør også strømme dataene ned i BigQuery eller tilsvarende. Der kan vi så trekke ut metrikkene vi er på jakt etter, på tvers av kilde system.

For eksempel vil det med denne modellen være mulig å måle commit til deploy uavhengig av hvor kildekoden ligger eller hvilken deploy mekanisme som brukes (så lenge vi har implementert innsamling av events).


Hvor begynner vi?
-----------------

Hakke peiling. :D

Hvis vi starter med en enkelt metrikk vi ønsker oss, og finner ut hvilke hendelser vi trenger for å måle denne. Deretter designer vi datamodellen slik at den kan representere alle disse hendelsene. Her er det nok nyttig å involvere dataanalytikere for å diskutere modellen.

Så må vi identifisere hvor disse hendelsene kommer fra, og begynne å samle dem inn.

Pipelinen må på plass, og så kan vi begynne å lage analyser i BigQuery.
