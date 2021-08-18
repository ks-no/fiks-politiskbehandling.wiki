
![](https://github.com/ks-no/fiks-politiskbehandling/blob/master/Dokumentasjon/HentM%C3%B8teplan.png)

Meldingstype: `no.ks.fiks.politisk.behandling.klient.hentmøteplan.v1`.

Tilgjengelig som meldingstype i [fiks-politiskbehandling-client-dotnet](https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Models/PolitiskBehandlingMeldingTypeV1.cs)

Json schema:  https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Schema/no.ks.fiks.politisk.behandling.hentmoteplan.v1.schema.json

Eksempel melding: https://github.com/ks-no/gi-politiskbehandling/blob/master/Eksempelklienter/ks.fiks.io.eplansak.utvalg.sample/ks.fiks.io.eplansak.sample/sampleHentM%C3%B8teplan.json

Forventet resultat: `no.ks.fiks.politisk.behandling.tjener.resultatmøteplan.v1` [Resultat møteplan](Resultat-møteplan)

Tilgjengelig som meldingstype i [fiks-politiskbehandling-client-dotnet](https://github.com/ks-no/fiks-politiskbehandling-client-dotnet/blob/main/KS.Fiks.IO.Politisk.Behandling.Client/Models/PolitiskBehandlingMeldingTypeV1.cs)

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Feilmeldingstypene finnes tilgjengelig i [fiks-io-client-dotnet](https://github.com/ks-no/fiks-io-client-dotnet/blob/master/KS.Fiks.IO.Client/Models/Feilmelding/FeilmeldingMeldingTypeV1.cs) pakken og [fiks-io-klient-java](https://github.com/ks-no/fiks-io-klient-java/blob/master/src/main/java/no/ks/fiks/io/client/model/feilmelding/FeilmeldingMeldingTypeV1.java) pakken.