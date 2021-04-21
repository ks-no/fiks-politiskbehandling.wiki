![](https://github.com/ks-no/gi-politiskbehandling/blob/master/schema/SendVedtakFraPolitiskBehandling.png)

Meldingstype: `no.ks.fiks.politisk.behandling.tjener.sendvedtakfrautvalg.v1`

Json schema: https://github.com/ks-no/gi-politiskbehandling/blob/master/schema/no.ks.fiks.politisk.behandling.sendvedtakfrautvalg.v1.schema.json

Forventet resultat: `no.ks.fiks.politisk.behandling.mottatt.v1`

Tilbakemelding kan også være:
- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel