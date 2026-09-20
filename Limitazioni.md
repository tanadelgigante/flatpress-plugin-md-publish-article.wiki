# Limitazioni

[Home](Home) · [Installazione](Installazione) · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · **Limitazioni**

Limitazioni note e documentate del plugin (nessun fix previsto; comportamento verificato su FlatPress 1.5.1).

## `[hr]` non renderizzato dal BBCode di FlatPress

Il conversore Markdown → BBCode emette `[hr]` per i separatori `---`, ma il plugin `bbcode` di FlatPress non dispone del tag `[hr]`: in pagina appare il testo letterale `[hr]`. La limitazione è segnalata nel codice (`KNOWN LIMITATION`); il tag non è stato rimosso dal conversore.

## Liste Markdown non convertite in `[list]`

Le liste Markdown (`-`, `*`, `1.`) restano testo piatto nell'entry: non vengono convertite in `[list]` / `[list=#]` del BBCode. Una conversione regex naive romperebbe i blocchi `[code]`; una conversione riga-per-riga è fuori dal perimetro "diff minimale" scelto per il progetto.

## Il file programmato resta in `import-in/`

La pubblicazione programmata non sposta il file in una cartella `pending/`: il file con `publish_date` futura **resta nella cartella di import** finché non scade la data, poi viene pubblicato e archiviato in `done/`. La spec storica del piano (`pending/`) non corrisponde al comportamento reale; quella documentata qui è la verità osservata.

## Conflitti di nome immagine

L'import di un'immagine con nome già presente in `fp-content/images/` (o duplicato nella cartella di import) fa fallire l'intero import dell'articolo, che viene archiviato in `failed/` con un `.note` esplicativo. Le immagini esistenti non vengono mai sovrascritte.

## Note ambientali (non correlati al plugin)

- Il rendering delle immagini `[img]` richiede l'estensione PHP **GD** (usata dal core plugin `thumb` di FlatPress).
- Con il server built-in `php -S` possono comparire notice di sessione dovute ai permessi della directory sessioni; il fuso orario dei log è quello configurato in PHP (di default UTC).

## Link correlati

- [FAQ](FAQ) — risposte alle domande frequenti su queste limitazioni.
- [Flusso di lavoro](Flusso-di-lavoro) — ciclo di vita reale dei file.