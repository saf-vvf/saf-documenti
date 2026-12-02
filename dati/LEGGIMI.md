# Dati di consultazione di SAFe

Elenco pubblico dei documenti consultabili in **SAFe – Supporto Operatore SAF**, pensato per chi vuole collegare manuali, schede, circolari e bugiardini dalla propria app. I file sono in formato JSON, si aggiornano a ogni pubblicazione dell'app e si possono leggere da qualsiasi sito o app: GitHub Pages permette le richieste da altri domini.

| File | Contenuto |
|---|---|
| [`indice.json`](https://saf-vvf.github.io/saf-documenti/dati/indice.json) | elenco dei file e conteggi |
| [`manuali.json`](https://saf-vvf.github.io/saf-documenti/dati/manuali.json) | manuali SAF con tutte le **schede** (manovre e materiali, con pagine) e altri manuali |
| [`circolari.json`](https://saf-vvf.github.io/saf-documenti/dati/circolari.json) | circolari di settore con allegati, stato e collegamenti |
| [`bugiardini.json`](https://saf-vvf.github.io/saf-documenti/dati/bugiardini.json) | note informative delle attrezzature, con produttore, modelli, norme e pagine in italiano |
| [`argomenti.json`](https://saf-vvf.github.io/saf-documenti/dati/argomenti.json) | argomenti usati per classificare i documenti |

Indirizzi alternativi: `https://raw.githubusercontent.com/saf-vvf/saf-documenti/main/dati/<file>.json`.

## I collegamenti in ogni voce

- **`pdf`**: il file PDF.
- **`apri`**: il PDF nel lettore di SAFe, già alla pagina giusta per schede, allegati e sezione italiana dei bugiardini. Il titolo leggibile è passato con il parametro `n`.
- **`app`**: la stessa voce dentro l'app SAFe, con la sua scheda, le schede collegate e i documenti correlati.

Sezioni dell'app: `https://saf-vvf.github.io/saf-documenti/#manuali`, `#circolari`, `#bugiardini`, `#altri`.

Il testo completo dei PDF, usato per la ricerca, è in [`testo.json`](https://saf-vvf.github.io/saf-documenti/testo.json) (circa 5 MB): per ogni file ci sono le pagine numerate.

## Avvertenze

- I manuali e le circolari sono documenti del Corpo Nazionale dei Vigili del Fuoco; i bugiardini appartengono ai rispettivi produttori. Questi dati servono a consultarli e a collegarli, non a modificarli.
- Gli identificativi (`id`) non cambiano. Quando esce una nuova versione di un documento, il nuovo documento riceve un nuovo `id`.
- Per segnalazioni scrivi a app.safe.vvf@gmail.com.
