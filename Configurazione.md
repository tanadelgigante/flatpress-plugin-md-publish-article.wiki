# Configurazione

[Home](Home) · [Installazione](Installazione) · **Configurazione** · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Dove

Pannello di configurazione: area admin → **Gestione → Plugin → Publish Article** (azione `pubartcfg`). Implementato in `panels/admin.plugin.panel.pubartcfg.php`.

## Opzioni del pannello

| Opzione | Default | Descrizione |
| --- | --- | --- |
| `import_folder` | `fp-content/content/import-in/` | Cartella sorgente dei file Markdown. |
| `import_frequency` | `every_page_load` | Intervallo di import: `manual`, `every_page_load` oppure un'**espressione cron** (es. `*/15 * * * *`). |
| `default_category` | *(nessuna)* | ID categoria per gli articoli che non specificano categorie. |
| `default_status` | `publish` | Stato di default: `publish` oppure `draft`. |
| `done_subdir` | `done` | Sottocartella per i file importati con successo. |
| `failed_subdir` | `failed` | Sottocartella per i file non importati (errore). |
| `log_level` | `info` | Soglia di verbosità del log: `debug` \| `info` \| `warn`. |

Il valore `log_level` viene normalizzato da `PublishArticleLogger::normalizeLevel()`: valori non validi ricadono su `info`, quindi l'opzione salvata dal pannello è sempre ben formata.

## Livelli di log (`log_level`)

| Valore | Messaggi emessi | Note |
| --- | --- | --- |
| `debug` | DEBUG + INFO + WARN + ERROR + FATAL | Massima verbosità (oltre al dettaglio di `info` aggiunge i messaggi di debug). |
| `info` | INFO + WARN + ERROR + FATAL | Default: messaggi standard + problemi. |
| `warn` | WARN + ERROR + FATAL | Solo avvisi ed errori (silenzia i messaggi di routine). |

**WARN, ERROR e FATAL sono sempre attivi**: in qualunque configurazione vengono emessi (mai disattivabili).

Output: `error_log()` di PHP con prefisso `[publisharticle]`, nel formato `[publisharticle] <LIVELLO> <messaggio> [chiave=valore ...]`. Esempio:

```text
[publisharticle] INFO ArticleProcessor::process: entry published [id=entry260919-000001]
```

La guida completa del logger è in `publisharticle/PublishArticleLogger.php`.

## Formati dei file supportati

File di import: **`.md`**, **`.markdown`**, **`.mdown`**, **`.txt`**. Il frontmatter in testa al file controlla i metadati (vedi [Flusso di lavoro](Flusso-di-lavoro)).

## Note

- Le opzioni vengono salvate tramite l'API FlatPress `plugin_addoption()` + `plugin_saveoptions()`.
- Gli install precedenti (senza `log_level` salvato) funzionano senza migrazione: i default vengono fusi con i valori memorizzati.

## Link correlati

- [Flusso di lavoro](Flusso-di-lavoro) — come usare frontmatter e pubblicazione programmata.
- [FAQ](FAQ) — "Dove finiscono i log?"