# Schema dei dati — Segnale Festival

## 1. Entità
Il sistema si basa sulle entità principali **Evento** e **Sede**, a cui si aggiunge l'entità facoltativa **Notizia** per la Home. I dati vengono letti da schede pubblicate come CSV da un foglio di calcolo Google (*Segnale — dati*) tramite Papa Parse, mentre i file JSON in `dati/` restano solo come copia di riferimento.

## 2. Campi di ciascuna entità

### Evento (scheda `eventi` in CSV; copia di riferimento `dati/eventi.json`)
- `id`: Stringa (nel CSV/foglio è letto come testo, es. `"1"`) — Chiave primaria.
- `titolo`: Stringa (es. `"Lettere in movimento"`).
- `tipo`: Stringa, categoria dell'appuntamento (es. `"Incontro"`, `"Laboratorio"`, `"Mostra"`).
- `data`: Stringa, giorno di svolgimento (es. `"Venerdì 12 giugno"`).
- `ora`: Stringa, orario di inizio (es. `"10:00"`).
- `descrizione`: Stringa, testo descrittivo dell'attività.
- `immagine`: Stringa, percorso del file grafico (es. `"assets/lettere-in-movimento.svg"`).
- `alt_immagine`: Stringa, descrizione testuale alternativa dell'immagine.
- `sede_id`: Stringa, identificativo della sede ospitante (es. `"sede-1"`).

### Sede (scheda `sedi` in CSV; copia di riferimento `dati/sedi.json`)
- `id`: Stringa (nel CSV/foglio è letto come testo, es. `"sede-1"`) — Chiave primaria.
- `nome`: Stringa, nome ufficiale della sede (es. `"Officina Nord"`).
- `indirizzo`: Stringa, via e numero civico (es. `"Corso Duca degli Abruzzi 24"`).

### Notizia *(facoltativo — scheda `notizie` in CSV)*
- `titolo`: Stringa, titolo della notizia ricavato dal feed RSS di ANSA Piemonte.
- `link`: Stringa, collegamento all'articolo originale.
- `data`: Stringa, data/ora di pubblicazione formattata in italiano nella Home.

## 3. Chiave primaria
- **Evento**: Il campo `id` è univoco e stabile all'interno dell'entità (letto come stringa dal CSV).
- **Sede**: Il campo `id` è univoco, stabile e funge da identificativo testuale.

## 4. Relazione
La relazione tra `Sede` e `Evento` è di **uno a molti (1:N)**:
- Una sede può ospitare più eventi.
- Ogni evento si svolge in una sola sede.
- Il campo `Evento.sede_id` fa riferimento a `Sede.id` creando il collegamento logico; se non trova corrispondenza o è vuoto, `programma.html` mostra *«Sede da definire»*.

## 5. Quantità
- **Eventi**: 6 record.
- **Sedi**: 3 record.
- **Notizie** *(facoltativo)*: fino a 5 record estratti dal feed RSS di ANSA Piemonte.

## 6. Aggiornamento dei dati
I dati vengono aggiornati direttamente nel foglio di calcolo Google pubblicato sul web (schede `eventi`, `sedi` e, se attiva, `notizie`), senza bisogno di modificare i file JSON o fare commit/push sulla repository. Non è richiesto l'uso di database dinamici, Node.js, npm o pannelli di controllo.

## 7. Cosa mostra la pagina
La pagina `programma.html` legge in modo dinamico gli indirizzi CSV pubblicati delle schede `eventi` e `sedi` tramite Papa Parse e genera le schede degli eventi a schermo, inserendo per ciascun evento dettagli, immagine e nome della sede associata (oppure *«Sede da definire»*). Se attiva, la Home (`index.html`) legge il CSV della scheda `notizie` e mostra fino a 5 notizie con data in italiano, titolo collegato all'articolo e citazione della fonte ANSA Piemonte, isolando eventuali errori senza bloccare il resto della pagina.

---

## Schema Entità-Relazione (Mermaid)

```mermaid
erDiagram
    SEDE {
        string id PK
        string nome
        string indirizzo
    }
    EVENTO {
        string id PK
        string titolo
        string tipo
        string data
        string ora
        string descrizione
        string immagine
        string alt_immagine
        string sede_id FK
    }
    NOTIZIA {
        string titolo
        string link
        string data
    }
    SEDE ||--o{ EVENTO : "ospita"