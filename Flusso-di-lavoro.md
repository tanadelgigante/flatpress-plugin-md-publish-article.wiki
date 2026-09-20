# Flusso di lavoro

[Home](Home) · [Installazione](Installazione) · [Configurazione](Configurazione) · **Flusso di lavoro** · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Pubblicare un articolo

1. Depositare un file **Markdown** nella cartella di import (default `fp-content/content/import-in/`) con una delle estensioni supportate: `.md`, `.markdown`, `.mdown`, `.txt`.
2. Usare il **frontmatter** in testa al file per controllare i metadati:

   ```markdown
   ---
   subject: Il mio articolo
   author: admin
   date: 2026-09-20
   categories: News, Tech
   publish_date: 2026-09-21 10:00:00
   version: fp-1.5.1
   ---

   # Titolo dell'articolo

   Contenuto in Markdown...
   ```

   Campi supportati:

   | Campo | Descrizione |
   | --- | --- |
   | `version` | Versione del formato entry. Default **dinamico** (vedi sotto); si può forzare per questa entry. |
   | `subject` (alias `title`) | Titolo dell'entry. |
   | `author` | Autore (default `admin`). |
   | `date` | Data dell'entry (usata anche per l'Entry ID). |
   | `categories` | Nomi separati da virgola (es. `News, Tech`) oppure ID numerici (es. `5,15`); i nomi vengono tradotti in ID tramite `categories_encoded.dat` (o `categories.txt`). |
   | `publish_date` / `scheduled` / `scheduled_date` | Data futura per la **pubblicazione programmata**. |
   | `status` | `publish` oppure `draft`. |

3. L'import avviene al page-load secondo la frequenza configurata (vedi [Configurazione](Configurazione)). Il plugin:
   - converte il contenuto **Markdown → BBCode** (bold, italic, code, heading, quote, link, immagine, tabella HTML);
   - importa le **immagini** trovate nella cartella di import in `fp-content/images/` mantenendo il nome originale (nessuna sovrascrittura);
   - mappa le **categorie** per nome sugli ID FlatPress;
   - scrive l'entry nel formato nativo FlatPress e aggiorna l'indice.

## Ciclo di vita del file (comportamento reale, verificato su FlatPress 1.5.1)

- **Import immediato**: il file viene processato, l'entry pubblicata, il file archiviato in `done/` (con un file `.note`, es. "Published").
- **Errore**: il file finisce in `failed/` con un `.note` che descrive il motivo (es. conflitto di nome immagine).
- **Pubblicazione programmata** (data futura): il file **resta nella cartella di import** finché non scade la data; al primo page-load successivo viene pubblicato e archiviato in `done/`. **Attenzione**: il file programmato NON viene spostato in una cartella `pending/`; resta in `import-in/` fino alla data prevista (limitazione documentata, vedi [Limitazioni](Limitazioni)).
- **Cartella di import non scrivibile**: i file vengono marcati in place come `*.md.done` / `*.md.failed` (con `.note`) per non essere pubblicati due volte.

## Formato dell'entry scritta

L'entry viene scritta come file `entryYYMMDD-HHMMSS.txt` nell'albero normale di FlatPress (`fp-content/content/<yy>/<MM>/`), con le chiavi ordinate:

```text
VERSION|fp-1.5.1|SUBJECT|Titolo|CONTENT|...|AUTHOR|admin|DATE|1769020790|CATEGORIES|5,15|
```

- **VERSION è dinamico**: `system_ver()` se disponibile (es. `fp-1.5.1` su FlatPress 1.5.x, `fp-1.4.1` su 1.4.x), altrimenti il fallback `fp-1.5.1` (`FALLBACK_VERSION`, costante in `ArticleComposer`). Valore forzabile per-entry con il frontmatter `version:`.
- **Contatore visite**: viene creata l'entry sidecar `view_counter.txt`.
- Dopo la scrittura il plugin aggiorna l'indice (`entry_index::add()`) e lancia `do_action('publish_post', ...)`.

## Link correlati

- [Configurazione](Configurazione) — cartella di import, frequenza, categorie di default.
- [Limitazioni](Limitazioni) — comportamento programmato, `[hr]`, liste.
- [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) — il tag VERSION sulle versioni FlatPress.