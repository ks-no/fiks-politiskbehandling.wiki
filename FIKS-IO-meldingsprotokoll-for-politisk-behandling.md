
![](https://github.com/ks-no/gi-politiskbehandling/blob/master/schema/Prosess.png)

Alle meldinger må ha json fila som første fil i meldingen. Fila må ha filnavn som ender på .json.

### Meldingsprotokoll som fagsystem for politisk behandling(ofte et Sak/Arkiv system) må støtte mottak av `no.ks.fiks.politisk.behandling.klient.v1` og sendes av fagsystem klient

- [Hent utvalg](hent-utvalg) `no.ks.fiks.politisk.behandling.klient.hentutvalg.v1`
- [Hent møteplan](Hent-møteplan) `no.ks.fiks.politisk.behandling.klient.hentmøteplan.v1`
- [Send utvalgssak](Send-utvalgssak) `no.ks.fiks.politisk.behandling.klient.sendutvalgssak.v1`
- [Send orienteringssak](Send-orienteringssak) `no.ks.fiks.politisk.behandling.klient.sendorienteringssak.v1`
- [Send delegert vedtak](Send-delegert-vedtak) `no.ks.fiks.politisk.behandling.klient.senddelegertvedtak.v1`

### Meldingsprotokoll som fagsystem klient(som feks ePlansak og eByggesak systemer) for politisk behandling må støtte mottak av `no.ks.fiks.politisk.behandling.tjener.v1` og sendes av fagsystem for politisk behandling

- [Resultat utvalg](Resultat-utvalg) (svar fra hent utvalg) `no.ks.fiks.politisk.behandling.tjener.resultatutvalg.v1`
- [Resultat møteplan](Resultat-møteplan) (svar fra hent møteplan) `no.ks.fiks.politisk.behandling.tjener.resultatmøteplan.v1`
- [Send vedtak fra utvalg](Send-vedtak-fra-utvalg) (svar fra send utvalgssak) `no.ks.fiks.politisk.behandling.tjener.sendvedtakfrautvalg.v1`

### Meldingsprotokoll som eInnsyn må støtte mottak av `no.ks.fiks.politisk.behandling.eInnsyn.v1` og sendes av fagsystem for politisk behandling

- [Send møteplan til eInnsyn](Send-møteplan-til-einnsyn) `no.ks.fiks.politisk.behandling.eInnsyn.sendmøteplan.v1`
- [Send utvalgssaker til eInnsyn](Send-utvalgssaker-til-einnsyn) `no.ks.fiks.politisk.behandling.eInnsyn.sendutvalgssaker.v1`
- [Send møtedokumenter](Send-møtedokumenter) (agenda, innkalling, protokoll, referanse til dokumenter)
- [Send vedtak til eInnsyn](Send-vedtak-til-einnsyn) `no.ks.fiks.politisk.behandling.eInnsyn.sendvedtak.v1`