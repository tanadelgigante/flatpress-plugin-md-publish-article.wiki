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

- **v1.0** — versione corrente del plugin (header `plugin.publisharticle.php` → Version: 1.0; `version.ini` → `1.0.0-SNAPSHOT`):
  - tag VERSION dinamico: `system_ver()` con fallback `fp-1.5.1` (`FALLBACK_VERSION`) e override per-entry via frontmatter `version:`;
  - compatibilità verificata con FlatPress 1.5.1, retrocompatibilità con 1.4.x;
  - CI/CD con gate `[skip-ci]` (Opzione B);
  - logging a livelli (opzione `log_level`).
- **v0.9** — versione precedente (legacy): tag VERSION hardcoded `fp-1.4.1`; le entry legacy restano leggibili.