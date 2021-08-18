![](https://github.com/ks-no/fiks-politiskbehandling/blob/master/Dokumentasjon/SendDelegertVedtak.png)

Meldingstype: `no.ks.fiks.politisk.behandling.klient.senddelegertvedtak.v1`

Json schema: https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Schema/no.ks.fiks.politisk.behandling.senddelegertvedtak.v1.schema.json

Eksempel: https://github.com/ks-no/gi-politiskbehandling/blob/master/Eksempelklienter/ks.fiks.io.eplansak.utvalg.sample/ks.fiks.io.eplansak.sample/sampleSendeDelegertVedtak.json

Forventet resultat: `no.ks.fiks.politisk.behandling.mottatt.v1`

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Feilmeldingstypene finnes tilgjengelig i [fiks-io-client-dotnet](https://github.com/ks-no/fiks-io-client-dotnet/blob/master/KS.Fiks.IO.Client/Models/Feilmelding/FeilmeldingMeldingTypeV1.cs) pakken og [fiks-io-client-java](https://github.com/ks-no/fiks-io-klient-java/blob/master/src/main/java/no/ks/fiks/io/client/model/feilmelding/FeilmeldingMeldingTypeV1.java) pakken.