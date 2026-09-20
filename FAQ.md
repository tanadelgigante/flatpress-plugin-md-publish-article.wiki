# FAQ

[Home](Home) · [Installazione](Installazione) · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · **FAQ** · [Limitazioni](Limitazioni)

## Perché il mio file resta in `import-in/`?

Se il file ha una `publish_date` futura, è il **comportamento previsto**: la pubblicazione programmata non sposta il file in una cartella `pending/`; il file resta nella cartella di import, viene riscansionato a ogni run e pubblicato (poi archiviato in `done/`) al primo page-load successivo alla data prevista. Vedi [Flusso di lavoro](Flusso-di-lavoro) e [Limitazioni](Limitazioni).

## Perché VERSION è `fp-1.5.1`?

Il tag VERSION è **dinamico**: su FlatPress 1.5.x viene usato `system_ver()`, che restituisce `fp-1.5.1`. In ambienti senza FlatPress (es. unit test) o se `system_ver()` non è disponibile, viene usato il fallback `fp-1.5.1` (`FALLBACK_VERSION`). Su FlatPress 1.4.x il valore è `fp-1.4.1`. Puoi forzare un valore diverso per una singola entry con il frontmatter `version:`. Vedi [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x).

## `[hr]` non funziona: in pagina appare come testo letterale

Il conversore Markdown → BBCode emette il tag `[hr]` per i separatori `---`, ma il plugin `bbcode` di FlatPress **non ha un tag `[hr]`**: in pagina appare il testo letterale `[hr]`. È una limitazione documentata del lato di rendering FlatPress. Vedi [Limitazioni](Limitazioni).

## Le mie liste Markdown non diventano `[list]`

Le liste Markdown (`-`, `*`, `1.`) non vengono convertite in tag `[list]` del BBCode e restano testo piatto. È una limitazione documentata: una conversione regex naive romperebbe i blocchi `[code]`. Vedi [Limitazioni](Limitazioni).

## Dove finiscono i log?

I log vanno su `error_log()` di PHP con il prefisso `[publisharticle]`, nel formato `[publisharticle] <LIVELLO> <messaggio> [chiave=valore ...]`. La verbosità è controllata dall'opzione `log_level` del pannello di configurazione (`debug` / `info` / `warn`, default `info`); **WARN/ERROR/FATAL sono sempre emessi**. Vedi [Configurazione](Configurazione).

## Perché un'immagine fa fallire l'import?

L'import delle immagini non sovrascrive mai i file esistenti in `fp-content/images/`: se il nome è già in uso (o duplicato nella cartella di import), l'import dell'articolo fallisce e il file viene archiviato in `failed/` con un `.note` esplicativo. Vedi [Flusso di lavoro](Flusso-di-lavoro).

## Su quale PHP gira FlatPress 1.5 con il plugin?

PHP **8.x**: il plugin è testato con PHP 8.3 in locale e PHP 8.4 nel runner CI. Per FlatPress 1.5.x, Smarty 5 richiede l'estensione `mbstring`. Vedi [Installazione](Installazione).

## Qual è la differenza tra le versioni 0.9, 1.0.0 e 1.0.1?

La **v1.0.0** (prima release pubblicata) porta il tag VERSION dinamico (`system_ver()` con fallback `fp-1.5.1`), la compatibilità verificata con FlatPress 1.5.1, la robustezza `$_FILES` e il gate CI `[skip-ci]`. Il logging a livelli (opzione `log_level`) arriva invece con la **v1.0.1**. Le entry legacy `fp-1.4.1` prodotte dalla v0.9 restano leggibili. Vedi il changelog in [Home](Home).

## Dove trovo la guida tecnica su come si scrive un plugin FlatPress?

`docs/flatpress_plugin_docs.md` nel repository è una guida completa (struttura del plugin, hook action/filter, pannelli admin, BBCode, Smarty). Vedi i link in [Home](Home).