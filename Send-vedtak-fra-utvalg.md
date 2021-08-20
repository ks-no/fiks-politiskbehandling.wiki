Utvalgssystem/Politisk behandling system sender vedtak som er gjort i en sak tilbake til fagsystem.

![](https://github.com/ks-no/fiks-politiskbehandling/blob/master/Dokumentasjon/SendVedtakFraPolitiskBehandling.png)

Meldingstype: `no.ks.fiks.politisk.behandling.tjener.sendvedtakfrautvalg.v1`

Json schema: https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Schema/no.ks.fiks.politisk.behandling.sendvedtakfrautvalg.v1.schema.json

Eksempel: https://github.com/ks-no/gi-politiskbehandling/blob/master/Eksempelklienter/ks.fiks.io.politiskbehandling.sample/ks.fiks.io.politiskbehandling.sample/sampleSendeVedtakFraUtvalg.json

Forventet resultat: `no.ks.fiks.politisk.behandling.mottatt.v1`

Meldingstypene for politisk behandling er definert og tilgjengelig i [fiks-politiskbehandling-client-dotnet](https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Models/PolitiskBehandlingMeldingTypeV1.cs) og som nuget pakken for .net [KS.Fiks.IO.Politisk.Behandling.Client](https://www.nuget.org/packages/KS.Fiks.IO.Politisk.Behandling.Client/)

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Feilmeldingstypene finnes tilgjengelig i [fiks-io-client-dotnet](https://github.com/ks-no/fiks-io-client-dotnet/blob/master/KS.Fiks.IO.Client/Models/Feilmelding/FeilmeldingMeldingTypeV1.cs) og [fiks-io-klient-java](https://github.com/ks-no/fiks-io-klient-java/blob/master/src/main/java/no/ks/fiks/io/client/model/feilmelding/FeilmeldingMeldingTypeV1.java). Disse er også tilgjengelig som pakker for .net og java.