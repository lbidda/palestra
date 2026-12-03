# Palestra

App per segnare gli allenamenti in palestra. Funziona su iPhone come app dalla schermata Home, anche offline.
I dati (allenamenti, schede modificate, colore) restano **solo sul telefono**: in questa cartella c'è solo il codice.

## File
- `index.html`: tutta l'app (grafica, logica, schede predefinite).
- `manifest.webmanifest`, `icon-*.png`: nome e icona per la schermata Home.
- `sw.js`: fa funzionare l'app senza connessione.

## Cosa si modifica dall'app (senza toccare il codice)
Esercizi, serie, ripetizioni, recuperi, incrementi, note, nuovi allenamenti (scheda **Scheda**),
liste di stretching e mobilità e colore (scheda **Altro**).

## Cosa si modifica nel codice (`index.html`)
- **Schede predefinite**: cerca `const DEFAULT_CFG`. Valgono solo finché non salvi modifiche dall'app,
  o quando premi "Ripristina schede originali".
- **Colori di base**: le variabili in cima allo stile (`:root{ ... }`).
- **Testi**: sono scritti direttamente nell'HTML/JS, in italiano.

Dopo aver salvato una modifica su GitHub, aspetta un minuto e riapri l'app con la connessione attiva.

## Backup
Da **Altro → Esporta backup** salvi un file `.json` (su iPhone: "Salva su File" o iCloud Drive).
Con **Importa backup** lo ricarichi, anche su un telefono nuovo. Fallo ogni tanto:
se cancelli l'app dalla Home o i dati di Safari, i dati sul telefono si perdono.
