# Compatibilità FlatPress 1.4.x / 1.5.x

[Home](Home) · [Installazione](Installazione) · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · **Compatibilità** · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Matrice

| Aspetto | FlatPress 1.4.x | FlatPress 1.5.x |
| --- | --- | --- |
| VERSION delle entry | `fp-1.4.1` (dinamico via `system_ver()`) | `fp-1.5.1` (dinamico via `system_ver()`) |
| Fallback senza `system_ver()` | `fp-1.5.1` (`FALLBACK_VERSION` in `ArticleComposer`) | `fp-1.5.1` |
| Override per-entry | frontmatter `version:` | frontmatter `version:` |
| Entry legacy `fp-1.4.1` | lette (formato nativo) | ancora leggibili (formato invariato) |
| Smarty | sintassi classica | sintassi classica (verificata con Smarty 5) |
| PHP | 8.x | 8.x (estensione `mbstring` richiesta da Smarty 5) |
| API FlatPress usate dal plugin (`plugin_getoptions`, `admin_addpanelaction`, `entry_dir`, `entry_init`, `entry_index::add`, `do_action('publish_post')`, `CONTENT_DIR`, `IMAGES_DIR`) | firme note | **firme identiche** |

## Note

- **VERSION è dinamico**: `system_ver()` se disponibile (su 1.5.1 restituisce `fp-1.5.1`), altrimenti il fallback `fp-1.5.1` (`FALLBACK_VERSION`, costante in `ArticleComposer`, usato anche dai test senza FlatPress). Su FlatPress 1.4.x il valore resta `fp-1.4.1`, invariato rispetto al comportamento storico. Il valore è forzabile per singola entry con il frontmatter `version:`.
- **Verifica funzionale**: eseguita su **FlatPress 1.5.1** — checklist 10/10 (pannelli admin, upload `.md`, import da cartella, scheduling, immagini, categorie, Markdown→BBCode, index/RSS, sweep E_ALL senza warning/deprecation).
- **Retrocompatibilità 1.4.x**: verificata per **confronto statico delle API** (firme identiche) e per il formato entry nativo comune: le entry scritte dal plugin sono lette senza errori dalle due major.
- **Report di riferimento**: `test-manual/fp151-compat-report.md` (nel repo, **ignorato da git** — non incluso nei commit; disponibile localmente come riferimento).
- **CI/CD**: la release **v1.0.0** è stata pubblicata via `workflow_dispatch job=release` (tag `v1.0.0` @ commit `28fe878`); di conseguenza l'hit del workflow su push di tag (`refs/tags/v*`) non è stato esercitato per questa release.

## Link correlati

- [Installazione](Installazione) — requisiti e installazione.
- [Flusso di lavoro](Flusso-di-lavoro) — il tag VERSION nelle entry.
- [Limitazioni](Limitazioni) — limitazioni note della conversione Markdown→BBCode.