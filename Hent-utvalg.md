![](https://github.com/ks-no/gi-politiskbehandling/blob/master/schema/HentUtvalg.png)

Meldingstype: `no.ks.fiks.politisk.behandling.klient.hentutvalg.v1`

Json schema: https://github.com/ks-no/gi-politiskbehandling/blob/master/schema/no.ks.fiks.politisk.behandling.hentutvalg.v1.schema.json

Forventet resultat: [Resultat utvalg](Resultat-utvalg) (svar fra hent utvalg) `no.ks.fiks.politisk.behandling.tjener.resultatutvalg.v1`

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel