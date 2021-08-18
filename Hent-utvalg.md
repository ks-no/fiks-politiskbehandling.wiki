![](https://github.com/ks-no/fiks-politiskbehandling/blob/master/Dokumentasjon/HentUtvalg.png)

Meldingstype: `no.ks.fiks.politisk.behandling.klient.hentutvalg.v1`

Json schema: Ingen skjema og selve meldingen er tom da alle utvalg returneres

Forventet resultat: [Resultat utvalg](Resultat-utvalg) (svar fra hent utvalg) `no.ks.fiks.politisk.behandling.tjener.resultatutvalg.v1`

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Feilmeldingstypene finnes tilgjengelig i [fiks-io-client-dotnet](https://github.com/ks-no/fiks-io-client-dotnet/blob/master/KS.Fiks.IO.Client/Models/Feilmelding/FeilmeldingMeldingTypeV1.cs) pakken og [fiks-io-klient-java](https://github.com/ks-no/fiks-io-klient-java/blob/master/src/main/java/no/ks/fiks/io/client/model/feilmelding/FeilmeldingMeldingTypeV1.java) pakken.