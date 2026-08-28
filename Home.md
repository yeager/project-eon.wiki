# Project Eon Wiki

Project Eon är en preservation-first SDL3-reimplementation av **Millennium 2.2** och **Deuteros**. Originaldata är användarägd, hash-identifierad och läses direkt från media; den packas aldrig upp, kopieras, ändras eller distribueras av projektet.

Wikin skiljer strikt mellan verifierade byte/kodvägar, observerat beteende, hypoteser och okända gränser. Den påstår inte spelparitet och gissar aldrig okända originalfunktioner.

## Index

- [Preservation and reverse engineering](Preservation-and-reverse-engineering) — teknisk referens för format, filmedia, hashade disassembly-gränser, säkra körkommandon och endast verifierade kontroller.
- [Repository README](https://github.com/yeager/project-eon#readme) — överblick, bygge och paketering.
- [Preservation hash ledger](https://github.com/yeager/project-eon/blob/main/docs/PRESERVATION.md) — filoffset, runtime-adresser, SHA-256 och osäkerhetsgränser.
- [Research method](https://github.com/yeager/project-eon/blob/main/docs/research.md) — reproducerbar reverse-engineering-metod.

## Evidensnivåer

| Nivå | Betydelse |
| --- | --- |
| Verifierade byte | Exakt media-/kodintervall med offset/adress och SHA-256. |
| Verifierad kodväg | Kontrollflöde bevisat endast fram till angiven gräns. |
| Observerat beteende | Äkta media/runtime utan extrapolering. |
| Hypotes | Märkt slutsats, aldrig implementationsfakta. |
| Okänt | Hård preservation-gräns; inga syntetiska data. |

## Aktuellt läge

Den nuvarande SDL-runtimen fokuserar på verifierbara delar: Millennium DOS engelska titel/canvas/evidensvy samt Deuteros Amiga-opening- och titelstadie-evidens. Andra igenkända plattformar bevaras, skannas och rapporteras även där gameplay-paritet ännu saknas.

Kontrollerna i den tekniska sidan är **Project Eon-kontroller**, inte en gissad manual till originalspelen. För bidrag: håll kommersiella data utanför Git och dokumentera alltid verkliga media, byteoffset, hash, runtime-adress, osäkerhet och tamper-test.