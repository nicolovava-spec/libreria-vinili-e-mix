# Libreria Vinili e Mix

Versione attuale: **1.9.13**

Questo repository contiene il progetto **Libreria Vinili e Mix**. Il repository non è vuoto: in radice sono presenti gli archivi ZIP del progetto. Questo README serve a rendere subito visibile che cosa contiene ciascun file e da dove ripartire per continuare il lavoro.

## Da dove iniziare: codice 1.9.13 in un unico ZIP

Per lavorare sul codice dell'ultima versione scarica:

- [`libreria-vinili-e-mix-1.9.13-codice.zip`](libreria-vinili-e-mix-1.9.13-codice.zip)

È un unico archivio (circa 460 KB) con il **codice completo della versione 1.9.13**, senza le librerie e senza le copertine. È il file da usare per leggere, correggere e far evolvere l'app senza dover ricomporre archivi in più parti.

## Archivi completi in parti ZIP

Accanto allo ZIP del solo codice ci sono le versioni complete, divise in parti perché includono anche librerie e copertine e quindi pesano molto di più. Ogni versione è divisa in quattro parti con estensione `.zip.part-00` … `.zip.part-03`:

| Versione | Parti |
| --- | --- |
| 1.9.13 | `libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-00` … `part-03` |
| 1.9.12 | `libreria-vinili-e-mix-1.9.12-sorgenti.zip.part-00` … `part-03` |
| 1.9.11 | `libreria-vinili-e-mix-1.9.11-sorgenti.zip.part-00` … `part-03` |
| 1.9.9 | `libreria-vinili-e-mix-1.9.9-sorgenti.zip.part-00` … `part-03` |

Per ricostruire una versione completa servono **tutte e quattro le parti della stessa versione** (da `part-00` a `part-03`): scaricale tutte nella stessa cartella, uniscile in ordine per ricomporre l'archivio ZIP e poi estrailo. Non mescolare parti di versioni diverse.

In sintesi:

- **Solo codice, leggero e pronto da modificare:** `libreria-vinili-e-mix-1.9.13-codice.zip`
- **Progetto completo con librerie e copertine:** le quattro parti `libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-00` … `part-03`
- **Versioni precedenti:** le parti `1.9.12`, `1.9.11` e `1.9.9`, conservate come storico/backup.

## Struttura del repository

```text
libreria-vinili-e-mix/
├── README.md                                            ← questo file
├── libreria-vinili-e-mix-1.9.13-codice.zip              ← codice completo 1.9.13 (senza librerie/copertine)
├── libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-00    ┐
├── libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-01    │ versione completa 1.9.13
├── libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-02    │ (librerie + copertine)
├── libreria-vinili-e-mix-1.9.13-sorgenti.zip.part-03    ┘
├── libreria-vinili-e-mix-1.9.12-sorgenti.zip.part-00…03 ← versione completa precedente
├── libreria-vinili-e-mix-1.9.11-sorgenti.zip.part-00…03 ← versione completa precedente
└── libreria-vinili-e-mix-1.9.9-sorgenti.zip.part-00…03  ← versione completa precedente
```

Il codice dell'app sta dentro gli ZIP: una volta estratto `libreria-vinili-e-mix-1.9.13-codice.zip` si trova l'intero codice sorgente della 1.9.13. Librerie e copertine, escluse da quello ZIP per mantenerlo leggero, stanno invece negli archivi completi in parti.

## Come continuare

1. Scarica `libreria-vinili-e-mix-1.9.13-codice.zip` ed estrailo in una cartella di lavoro.
2. Se servono anche librerie e copertine, scarica le quattro parti `1.9.13-sorgenti`, ricomponi l'archivio completo e uniscilo alla stessa cartella di lavoro.
3. Lavora sul codice estratto; tieni le parti ZIP originali come backup intatto della 1.9.13.
4. A ogni nuova versione, carica in radice un nuovo ZIP del solo codice (es. `libreria-vinili-e-mix-<versione>-codice.zip`), aggiorna il numero di versione in questo README e, se serve la copia completa, aggiungi le nuove parti ZIP.
