# PublishArticle Plugin

**Home** · [Installazione](Installazione) · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Cos'è

Il plugin **publisharticle** ("Publish Markdown Article Plugin", autore "Il Gigante") permette di pubblicare articoli su FlatPress partendo da file **Markdown**: si depositano i file nella cartella di import (`fp-content/content/import-in/` di default) e il plugin li converte in entry FlatPress nel formato nativo, gestendo **Markdown → BBCode**, immagini, categorie, pubblicazione programmata e conteggio visite.

Il plugin è compatibile con **FlatPress 1.4.x** e **1.5.x**.

## Pagine della wiki

- [Installazione](Installazione) — requisiti e installazione del plugin.
- [Configurazione](Configurazione) — opzioni del pannello di configurazione: cartella di import, frequenza/cron, immagini, categorie e `log_level`.
- [Flusso di lavoro](Flusso-di-lavoro) — come pubblicare un articolo: frontmatter, scheduling, ciclo di vita del file e formato dell'entry.
- [CI/CD skip-ci](CI-CD-skip-ci) — convenzione `[skip-ci]` per saltare i job CI/CD sui commit di servizio.
- [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) — matrice di compatibilità FlatPress 1.4.x vs 1.5.x.
- [FAQ](FAQ) — domande frequenti.
- [Limitazioni](Limitazioni) — limitazioni note e documentate.

## Link utili

- Repository: <https://repo.kenshiro.lab.tana/tanadelgigante/flatpress-plugin-md-publish-article>
- README del plugin: <https://repo.kenshiro.lab.tana/tanadelgigante/flatpress-plugin-md-publish-article/src/branch/main/README.md>
- Documentazione in `docs/`:
  - <https://repo.kenshiro.lab.tana/tanadelgigante/flatpress-plugin-md-publish-article/src/branch/main/docs/flatpress_plugin_docs.md> — guida "Creating a FlatPress Plugin"
  - <https://repo.kenshiro.lab.tana/tanadelgigante/flatpress-plugin-md-publish-article/src/branch/main/docs/WORKPLAN.md> — piano di lavoro e decisioni D1-D5

## Changelog semplificato

- **v1.0.0 — prima release pubblicata** (2026-09-20, tag `v1.0.0` @ commit `28fe878`; header `plugin.publisharticle.php` → Version: 1.0):
  - compatibilità verificata con **FlatPress 1.5.1**, retrocompatibilità con 1.4.x;
  - tag VERSION dinamico: `system_ver()` con fallback `fp-1.5.1` (`FALLBACK_VERSION`) e override per-entry via frontmatter `version:`;
  - robustezza nella gestione di `$_FILES`, correzione header plugin (`Version: 1.0`) e fix del testbed CI;
  - CI/CD con gate `[skip-ci]` (Opzione B).
  - La v1.0.0 **non include** la documentazione/logging della Fase 5 (pervengono con la v1.0.1).
- **v1.0.1 — in arrivo** (già su `main`, soglia `1.0.1-SNAPSHOT`): gestione dei log tramite `publisharticle/PublishArticleLogger.php` (livelli DEBUG/INFO/WARN/ERROR/FATAL, opzione `log_level` dal pannello config, default `info`, output su `error_log()` con prefisso `[publisharticle]`); ampi commenti nel codice e README aggiornato.
- **v0.9** — versione precedente (legacy, predecessore non pubblicato come release): tag VERSION hardcoded `fp-1.4.1`; le entry legacy restano leggibili.