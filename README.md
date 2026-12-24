# Sviluppo-Saso — spazio personale di Saso

Qui si caricano i progetti per le prove personali di Saso.

## Struttura

- `index.html`: pagina principale dell'ambiente. Contiene il meta tag `spazio` usato da Main-Home per riconoscere e mostrare questo ambiente.
- `autore-nomeprogetto/`: una cartella per progetto, con nome in minuscolo e parole separate da trattini.
  - `index.html`: pagina del progetto (obbligatorio).
  - `info.json`: scheda del progetto mostrata nell'elenco, se previsto dall'indice automatico dell'ambiente (obbligatorio).

## Scheda `info.json`

Ogni progetto deve usare questo formato:

```json
{
  "titolo": "Nome",
  "autore": "Soprannome",
  "data": "GG/MM/AAAA",
  "versione": "1.0",
  "stato": "in prova",
  "descrizione": "Cosa fa, in breve",
  "modifica": "Ultima modifica"
}
```

La versione cambia solo per modifiche importanti.

## Regole per chi scrive il codice

- Solo HTML, CSS e JavaScript, senza installazioni né compilazione.
- Usare percorsi relativi; niente database.
- Progettare prima per il telefono, mantenendo la leggibilità su PC.
- Supportare tema chiaro e scuro quando pertinente al progetto.
- Nominare i dati salvati nel browser con il prefisso `saso-nomeprogetto:`.
- Mantenere il codice leggibile a mano.
- Le funzioni nuove importanti devono avere un commento con data, autore, cosa e perché.
- Non inserire password, chiavi o dati personali: il contenuto è pubblico.
- Consegnare sempre `index.html` e `info.json` completi, indicando la cartella.
- Non modificare le cartelle degli altri progetti.

## Pubblicazione

- Usare messaggi di commit chiari nel formato: `nomeprogetto: cosa è cambiato`.
- Non modificare la configurazione di GitHub Pages o i file di altri ambienti senza autorizzazione.
- Il passaggio in Produzione richiede l'approvazione di un amministratore.

## Primo test

La pagina principale `index.html` mostra la scritta **Funziona!** ed è pensata per verificare il primo commit e la pubblicazione tramite GitHub Pages.

Per essere rilevato da Main-Home, il repository deve essere pubblico, avere GitHub Pages attivo e iniziare con `sviluppo` nel nome. La configurazione iniziale di Pages e i permessi devono essere gestiti da un amministratore.
