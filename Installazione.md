# Installazione

[Home](Home) · **Installazione** · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · [CI/CD skip-ci](CI-CD-skip-ci) · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Requisiti

- **FlatPress 1.4.x** oppure **1.5.x** (verifica completa su 1.5.1, retrocompatibilità 1.4.x verificata).
- **PHP 8.x** (testato con PHP 8.3 in locale e PHP 8.4 nel runner CI).
- Per FlatPress 1.5.x: l'estensione PHP **mbstring** è richiesta da Smarty 5 (inclusa nel core).
- Per il rendering delle immagini `[img]`: l'estensione PHP **GD** è richiesta dal core plugin `thumb` di FlatPress (prerequisito del blog, non del plugin).
- Nessuna dipendenza runtime Composer per il plugin (le dev-deps servono solo per i test).

## Installazione

1. Copiare la cartella `publisharticle/` in `fp-plugins/` dell'installazione FlatPress:

   ```text
   fp-plugins/
     publisharticle/
       plugin.publisharticle.php     ← entry point del plugin
       ArticleComposer.php
       ArticleImporter.php
       ArticleParser.php
       ArticleProcessor.php
       ArticleWriter.php
       CategoryResolver.php
       ImageUploader.php
       PublishArticleLogger.php
       panels/
         admin.plugin.panel.publisharticle.php   ← pannello upload
         admin.plugin.panel.pubartcfg.php        ← pannello configurazione
       lang/
       tpls/
       ...
   ```

2. Abilitare il plugin: area admin → **Gestione → Plugin** → **Publish Markdown Article Plugin**. Il file principale deve chiamarsi `plugin.publisharticle.php` perché FlatPress lo riconosca.

3. Verificare che la cartella di import (di default `fp-content/content/import-in/`) sia scrivibile dal server web. Se non è scrivibile, il plugin marca i file in place (`*.md.done` / `*.md.failed`) e protegge la cartella con `.htaccess` (Apache/LiteSpeed) o fornisce uno snippet per Caddy.

## Dipendenze per i test

- Dev deps Composer (`publisharticle/composer.json`): `phpunit ^10 || ^11`.
- Suite PHPUnit con stub delle API FlatPress in `tests/bootstrap.php`; fixtures in `tests/fixtures/content/`.
- Il CI (Gitea Actions) esegue `php -l` (job `lint`) su tutti i file PHP e la suite PHPUnit (job `test`).

## Link correlati

- [Configurazione](Configurazione) — opzioni del pannello di configurazione.
- [Flusso di lavoro](Flusso-di-lavoro) — come pubblicare un articolo.
- [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) — versioni FlatPress supportate.