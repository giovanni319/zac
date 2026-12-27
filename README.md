# zac

Una skill per Claude che scrive risposte brevi e senza ambiguità.

zac unisce due idee:

- da [caveman](https://github.com/JuliusBrussee/caveman) prende la concisione: prima l'esito, niente contorno, dati esatti;
- da [ASD-STE100](https://www.asd-ste100.org/) prende la chiarezza: frasi corte e complete, un termine per ogni cosa, verbi attivi.

La differenza da caveman: zac elimina le frasi inutili, ma non toglie articoli e verbi da quelle utili.

## Esempio

Prima:

> Ciao! Ho dato un'occhiata alla documentazione che mi hai inviato e, in linea di massima, sembrerebbe essere tutto a posto, anche se in realtà ci sarebbe da segnalare la mancanza della firma del venditore, che andrebbe richiesta prima di procedere con il pagamento.

Dopo:

> La documentazione non è completa. Manca la firma del venditore. Chiedi la firma prima di pagare.

## Installazione

```bash
git clone https://github.com/giovanni319/zac ~/.claude/skills/zac
```

## Uso

| Comando | Effetto |
|---|---|
| `/zac` | Attiva lo stile per tutta la sessione |
| `/zac <testo>` | Riscrive il testo |
| `/zac <domanda>` | Risponde in questo stile, solo per quella domanda |
| `basta zac` | Spegne lo stile |

## Limiti

zac si ispira ai principi di ASD-STE100, ma non è conforme allo standard e non contiene il suo dizionario. Per i manuali tecnici certificati usa la specifica ufficiale.

## Autore e licenza

Giovanni Patanella. Licenza [Apache 2.0](LICENSE).

Opera derivata da caveman, © 2026 Julius Brussee. I dettagli sono in [NOTICE](NOTICE). Il progetto non è affiliato a caveman né ad ASD.

---

**English:** a Claude skill for short, unambiguous writing. It combines the brevity of caveman with full, controlled sentences inspired by ASD-STE100. The rules are written in Italian, and the skill replies in the user's language.
