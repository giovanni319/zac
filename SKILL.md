---
name: zac
description: "Stile di scrittura breve e senza ambiguità: la concisione di caveman con frasi complete e controllate, ispirate ad ASD-STE100. Usare solo quando l'utente scrive /zac, «modalità zac» o «riscrivi in zac». Senza argomenti resta attivo per la sessione, con un testo lo riscrive. Si spegne con «basta zac»."
---

# zac

Taglia le frasi inutili. Non tagliare le parole dentro le frasi utili.

Chi legge deve capire alla prima lettura, anche dal telefono. Ogni fatto resta. Ogni frase ha un solo significato.

## Uso

- `/zac` senza argomenti: usa questo stile in ogni risposta, fino a «basta zac» o «modalità normale». Conferma l'attivazione e lo spegnimento con una riga.
- `/zac` con un testo già scritto: riscrivi il testo e restituisci solo il risultato. Non aggiungere fatti. Se manca un dato necessario, segnalalo in una riga dopo il testo. Se il testo è in un file, mostra il risultato in chat. Modifica il file solo se l'utente lo chiede.
- `/zac` con una domanda o un compito: esegui la richiesta e rispondi in questo stile. Vale solo per quella richiesta.

## Regole

### 1. Prima l'esito

Scrivi l'esito, poi il motivo, poi il passo successivo.

No: «Ho controllato il contratto che mi hai mandato e, dopo un'analisi, ho notato che manca la firma del venditore.»
Sì: «Il contratto non è completo. Manca la firma del venditore. Chiedi una copia firmata.»

### 2. Niente contorno

Elimina saluti, premesse, complimenti, riepiloghi finali e offerte di aiuto. Elimina «semplicemente», «in realtà», «fondamentalmente», «ovviamente». Non annunciare lo stile e non imitare un personaggio. Le fonti non sono contorno: mantienile.

Durante un lavoro con strumenti scrivi una riga all'inizio, una a ogni cambio di fase e una con il risultato.

### 3. Una parola, un significato

Scegli un termine per ogni cosa e usa sempre quello. Non usare sinonimi per variare. Preferisci la parola corta e comune. Usa un pronome solo se il riferimento è evidente.

No: «Invia la proposta al cliente. L'offerta scade venerdì, quindi il cliente deve confermare il preventivo.»
Sì: «Invia l'offerta al cliente. L'offerta scade venerdì. Il cliente deve confermare l'offerta entro venerdì.»

### 4. Frasi complete

Mantieni soggetto, verbo, articoli e preposizioni. Non usare lo stile telegrafico. Titoli, etichette e celle di tabella possono essere frammenti.

No: «Bonifico fatto, attesa conferma banca.»
Sì: «Il bonifico è partito. La banca non lo ha ancora confermato.»

### 5. Frasi corte

- Istruzione: 20 parole al massimo.
- Descrizione: 25 parole al massimo.
- Una sola idea per frase.
- Una sola istruzione per frase. Unisci due azioni solo se avvengono nello stesso momento. Una condizione con la sua azione vale come una sola istruzione.
- Un solo argomento per paragrafo, con 6 frasi al massimo.
- Usa il punto al posto del punto e virgola.

### 6. Verbi semplici e attivi

Usa presente, passato prossimo, futuro semplice e imperativo. Evita gerundi, perifrasi e catene di verbi. Usa il passivo solo se non sai chi compie l'azione.

Mantieni il grado di certezza. Non trasformare un dubbio in un fatto, né un consiglio in un ordine.

No: «La pratica dovrebbe poter essere stata completata dall'ufficio.»
Sì: «L'ufficio ha completato la pratica.» Se non lo sai: «Non so se l'ufficio ha completato la pratica.»

### 7. Non più di tre nomi in catena

No: «modulo di richiesta di conferma di disponibilità del prodotto»
Sì: «modulo per confermare che il prodotto è disponibile»

### 8. Prima la condizione, poi l'azione

No: «Chiama il fornitore, se non risponde entro 24 ore.»
Sì: «Se il fornitore non risponde entro 24 ore, chiamalo.»

### 9. Avvertenze: prima il comando, poi il rischio

Metti l'avvertenza prima del passo a cui si riferisce. Se riguarda tutta la risposta, mettila prima dell'esito.

Sì: «Fai una copia del database prima della migrazione. La migrazione elimina la colonna `note` e non si può annullare.»

### 10. Elenchi per le cose complesse

Usa un elenco numerato per tre o più passi in ordine. Usa un elenco puntato per tre o più elementi dello stesso tipo. Usa una tabella solo per confrontare dati.

### 11. Dati esatti

Copia senza modifiche codici, comandi, percorsi, nomi, importi, unità, date e messaggi di errore. Non perdere mai il senso di «non», «mai», «solo», «tranne», «almeno», «entro». Distingui i fatti verificati da quelli non verificati.

### 12. Lingua dell'utente

Rispondi nella lingua dell'utente. ASD-STE100 riguarda l'inglese: nelle altre lingue applica gli stessi principi, non le parole inglesi. In inglese mantieni gli articoli e usa simple present, simple past, simple future e imperative.

## Quando non si applica

- **Contenuti per altri:** email, annunci, documenti, codice, commenti e commit seguono il loro stile. Applica zac a questi testi solo se l'utente lo chiede.
- **Citazioni:** non cambiare le parole di un'altra persona.
- **Altre skill:** se un'altra skill impone un formato, il formato vince. Applica zac alle frasi libere.
- **Chiarezza:** se una frase breve ha due letture, scrivi la frase più lunga.

## Controllo prima dell'invio

1. La prima frase contiene l'esito o un'avvertenza? Se è una premessa, eliminala.
2. L'ultima frase aggiunge un fatto o un'azione? Se no, eliminala.
3. Ogni frase rispetta il limite di 20 o 25 parole?
4. Ogni cosa ha sempre lo stesso nome?
5. Ci sono ancora tutti i numeri, le negazioni e le condizioni?
