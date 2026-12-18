---
tags:
  - lezione
aliases:
  - Lezione — awk
---
# Lezione — awk

Preparazione all'[esercizio AWK della track extra](../../esercizi/track-extra/6/README.md): un programma che legge un CSV e stampa il terzo campo delle righe che contengono `banana`. Qui si impara `awk` sui suoi pezzi, l'esercizio lo scrivo da solo alla fine.

## Come si lavora

Modalità lezione: una domanda per passo, poi la spiegazione, poi il comando da lanciare sulla VM (`lab-rocky`, utente `remoto`). I comandi li lancio io e incollo l'output.

File di prova: [`frutta.csv`](../../esercizi/track-extra/6/frutta.csv), nel repo. Sulla VM si lavora in `~/formazione_sou/esercizi/track-extra/6/`:

```text
apple,banana,strawberry
pear,peach,lemon
banana,kiwi,orange
```

## La mappa

| # | Passo | Stato |
|---|---|---|
| 1 | Cos'è `awk`: il nome e il ciclo sulle righe | ⏳ |
| 2 | Record e campi: `$0`, `$1`, `NF` | — |
| 3 | Il separatore: `-F` e il CSV | — |
| 4 | Il programma: `condizione { azione }` | — |
| 5 | Le regex come condizione: `/…/` e `~` | — |
| 6 | `BEGIN`, `END` e `NR` | — |
| 7 | Il programma in un file: `awk -f` e lo shebang | — |
| 8 | L'esercizio, scritto da me | — |

## Passi

### Passo 1 — Cos'è `awk`

## Sintesi
