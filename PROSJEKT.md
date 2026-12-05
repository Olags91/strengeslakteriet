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
- **Tjenester:** åtte bokser med underkategorier i samme boks: 1 Musikalsk utøvende tjenester, 2 Undervisning og tilrettelagt undervisning, 3 Studio, 4 Arrangering, 5 Lydteknikk, 6 Utleie av lydutstyr, 7 Administrasjon, 8 «Kommer snart» (TBA). Bokser med klassen `tba` har stiplet kant og ingen hover-effekt. Fjern `tba` når en boks får ekte innhold.
- Priser, Verdigrunnlag og Kontakt (med skjema).
- Stil: mørkt tema med farger hentet fra portrettbildet (`bilde/ola.jpg`), fordelt etter 60-30-10. Responsivt (4 / 2 / 1 kolonner).
  - **60 %:** mørk marineblå (bildets bakgrunn): `--bg` `#0e1121`, `--bg-alt` `#151a31`. Sidebakgrunn, meny, seksjoner og skjemafelt.
  - **30 %:** dyp kobberbrun (skjegget): `--surface` `#2b1b15`, `--copper` `#3a2116`, `--brand-dark` `#1d1411`. Hero, kort, prisbokser og bunnlinje.
  - **10 %:** blått scenelys: `--accent` `#3aa7d6`. Knapper, kicker, kortnumre, hover og fokus.
  - Tekst: varm krem `--ink` `#f1e8dc`, lys kobber `--brand` `#e3a878` (overskrifter og lenker), blågrå `--muted` `#aab0c2`.
  - Alle fargene er CSS-variabler øverst i `index.html` (`:root`). Endre dem der, ikke enkeltvis i reglene.
  - Portrettbildet er en `<img class="portrait">` med `object-fit: cover` i rammen på 4:5.
- **Lys/mørk modus:** Knappen `.theme-toggle` øverst til høyre bytter mellom modusene. Mørk er standard. Valget lagres i `localStorage` (nøkkel `tema`) og settes via `data-theme` på `<html>` (et lite script i `<head>` hindrer blink).
  - **Lys modus** (`:root[data-theme="light"]`), også 60-30-10: 60 % varm lys bakgrunn (`#f3ece2`, `#fbf7f1`), 30 % dyp marineblå (hero, bunnlinje, overskrifter: `#0e1121`, `#1b2340`, `#1d2a55`), 10 % kobber (`--accent` `#b5652b`).
  - Nye farger legges til som variabler i begge blokkene (`:root` og `:root[data-theme="light"]`), aldri som fast farge i reglene.
- Plassholdere står i `[hakeparenteser]`.

## Innhold som er bestemt
- Verdigrunnlaget skal inneholde setningen: **«En kunstner må være åpen og tåle å stå i det å være åpen.»** Den er lagt inn som verdi 1 med overskriften «Åpenhet».

## Gjenstår
- Erstatte `[Etternavn]` i bunnlinjen (forside og Om meg er ferdig).
- Skrive resten av «Om meg» (teksten har fortsatt en plassholder), priser og verdi 2 og 3.
- Kontaktskjema: bytte `DIN_ID` i skjemaets `action` med ekte Formspree/Web3Forms-adresse, eller fjerne skjemaet og bare bruke e-postlenke.
- E-post `post@strengeslakteriet.no` er **ikke satt opp ennå** (MX peker til Domeneshop, postkasse eller videresending må opprettes).
- Telefon og område i Kontakt.
- Eventuell logo (legges i `bilde/`). Portrettbildet er på plass.
- Domeneshop: slå på registrarlås. 2FA på GitHub og Domeneshop.

## Arbeidsmåte
- Svar på norsk.
- Gi veiledning i små grupper på 2–3 steg om gangen, ikke hele prosessen på en gang.
- Ola har et tastatur som av og til gir doble eller manglende tegn. Foreslå gjerne kode han kan kopiere, ikke skrive for hånd.
- Ikke legg passord eller private opplysninger i repoet (det er offentlig).
- **Oppdater denne filen ved alle store endringer** (design, funksjoner, innhold, struktur, nye beslutninger, endringer i «Gjenstår»).
