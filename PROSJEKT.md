# Strengeslakteriet – nettside

Oppsummering for Claude Code. Les denne før du begynner.

## Om prosjektet
- Nettside for **Strengeslakteriet**, Ola sin merkevare for musikk, lyd og undervisning (samme navn som på Instagram).
- Norsk bokmål, norsk marked.
- Domene: **strengeslakteriet.no** (registrert hos Domeneshop, DNS ligger der).
- Hosting: **GitHub Pages** fra repoet `strengeslakteriet` (offentlig). HTTPS er på, og domenet er verifisert i GitHub.
- Ren HTML/CSS i én fil (`index.html`), ingen byggesteg og ingen rammeverk.

## Grener og publisering
- `main` = det som er live. Der ligger foreløpig en enkel «under oppbygging»-side.
- `utkast` = arbeidsgrenen med den fullstendige siden. **Jobb kun på `utkast`.**
- Aldri commit direkte til `main`. Når siden er klar, lages en pull request fra `utkast` til `main`, og den merges på GitHub.
- `CNAME`-filen i repoet er laget av GitHub. Ikke slett den.

## Siden (`index.html`)
- Fast meny: Om meg, Tjenester, Priser, Verdigrunnlag, Kontakt.
- Forside med overskrift og to knapper.
- **Tjenester:** åtte bokser med underkategorier i samme boks: 1 Musikalsk utøvende tjenester, 2 Undervisning og tilrettelagt undervisning, 3 Studio, 4 Arrangering, 5 Lydteknikk, 6 Utleie av lydutstyr, 7 og 8 «Kommer snart» (TBA).
- Priser, Verdigrunnlag og Kontakt (med skjema).
- Stil: rolig og nordisk. Dyp grønnblå primærfarge, varm off-white bakgrunn, oransje aksent. Responsivt (4 / 2 / 1 kolonner).
- Plassholdere står i `[hakeparenteser]`.

## Innhold som er bestemt
- Verdigrunnlaget skal inneholde setningen: **«En kunstner må være åpen og tåle å stå i det å være åpen.»** Foreslått som verdi 1 med overskriften «Åpenhet» (sjekk om den allerede er lagt inn i `index.html`).

## Gjenstår
- Erstatte `[Etternavn]` (forside, Om meg, bunnlinje).
- Skrive «Om meg», priser og verdi 2 og 3.
- Kontaktskjema: bytte `DIN_ID` i skjemaets `action` med ekte Formspree/Web3Forms-adresse, eller fjerne skjemaet og bare bruke e-postlenke.
- E-post `post@strengeslakteriet.no` er **ikke satt opp ennå** (MX peker til Domeneshop, postkasse eller videresending må opprettes).
- Telefon og område i Kontakt.
- Portrettbilde og eventuell logo (legges i `bilde/`).
- Domeneshop: slå på registrarlås. 2FA på GitHub og Domeneshop.

## Arbeidsmåte
- Svar på norsk.
- Gi veiledning i små grupper på 2–3 steg om gangen, ikke hele prosessen på en gang.
- Ola har et tastatur som av og til gir doble eller manglende tegn. Foreslå gjerne kode han kan kopiere, ikke skrive for hånd.
- Ikke legg passord eller private opplysninger i repoet (det er offentlig).
