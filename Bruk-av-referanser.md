# FIKS Politiker, bruk av referanser
## utvalgID
Dette er en ID som det er opp til fagsystemet for politisk behandling å bestemme innholdet av. Det eneste kravet fra FIKS Politiker er at ID-en er entydig og «evig».
Det anbefales bruk av UID.
P.t. er det ikke noe kodefelt for Utvalg. Det bør vurderes da mange bruker disse som kortkoder.
## møteID
Dette er en ID som det er opp til fagsystemet for politisk behandling å bestemme innholdet av. Det eneste kravet fra FIKS Politiker er at ID-en er entydig og «evig».
Det anbefales bruk av UID.
P.t. er møtedato ofte brukt, men det kan være flere møter på en gitt dato og det er fort gjort å feile m.h.t. tidspunkt grunnet tidssoner, sommertid etc. Vi anbefaler derfor at møtedato (og -tid) kun som infofelt.
## referanseEksternNøkkel
Dette er en ID som styres av fagsystemet for å kunne knytte sammen flere informasjonselementer og -kall til data i fagsystemet.
Referansen er todelt:
•	Fagsystem: Dette må være entydig vs. fagsystemet for politisk behandling og vil benyttes for å kunne kalle tilbake til fagsystemet.
•	Nøkkel: Dette er den entydige referansen inne i fagsystemet. Det er opp til dette hva slags nøkkel som benyttes, men vi anbefaler UID.
I kallet SendVedtakFraPolitiskBehandling skal innholdet være lik det som er mottatt via det tilhørende kallet SendUtvalgssak.
I kallet SendVedtakEinnsyn skal innholdet være lik det som ble benyttet i SendUtvalgssakerEinnsyn.
## fagsystemetsSaksnummer
Dette er visuell informasjon som angir en sak slik den er identifisert i klientsystemet. For klient-systemer som benytter saksnummer slik Noark definerer det er dette arkivsaksnummer sett fra (i) klientsystemet. Det er opp til dette om det er et eget saksnummer for klientsystemet eller det er saksnummer mottatt fra arkivkjernen. Visuelt vises det oftest som saksår/sakssekvensnummer der saksår enten vises med fire eller to sifre.
I kallet SendVedtakFraPolitiskBehandling skal innholdet være lik det som er mottatt via det tilhørende kallet SendUtvalgssak.
## utvalgetsSaksnummer
Dette er visuell informasjon som angir en utvalgssak slik den er identifisert i fagsystemet for politisk behandling.
Dette saksnummeret er ikke et arkivsaksnummer, men eget saksnummer for det aktuelle utvalget. Visuelt vises det oftest som saksår/sakssekvensnummer der saksår enten vises med fire eller to sifre. Det er derfor vanlig at de som ikke er godt inne i f.eks. kommunal saksbehandling blander arkivsaks¬nummer og utvalgssaksnummer.
## medlemsId (utvalgsmedlem)
Dette er en intern ID som styres av fagsystemet. Det er ikke spesifisert om denne skal være entydig pr. medlemsskap i utvalg eller pr. person som er medlem i utvalg.
For mer funksjonalitet i innsynsløsningene er ID til person å foretrekke. Da kan man se medlemsskap for en gitt person på tvers av utvalg og funksjonsperioder.
For å identifisere en person kunne fødselsnummer vært å foretrekke, men det kan gi konflikt med personvern. Nest beste alternativ er UID.
## referanseDokumentfil
Denne må kunne benyttes for å hente dokumentinnholdet.
For eInnsyn betyr dette en referanse som er bestandig over år.
Siden ingen systemer lever evig er det mest hensiktsmessig at referansen er noe som kan benyttes i et kall til FIKS IO som via oppsett kan hente fra et

