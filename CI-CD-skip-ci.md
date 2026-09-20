# CI/CD: convenzione `[skip-ci]`

[Home](Home) · [Installazione](Installazione) · [Configurazione](Configurazione) · [Flusso di lavoro](Flusso-di-lavoro) · **CI/CD skip-ci** · [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) · [FAQ](FAQ) · [Limitazioni](Limitazioni)

## Scopo

Il workflow Gitea Actions (`.gitea/workflows/ci.yml`) esegue lint, test e release. Il commit di **bump di versione post-release** generato automaticamente dal job `release` non deve ri-triggerare inutilmente lint+test: per questo è stata introdotta la convenzione **`[skip-ci]`**.

## Come funziona

- Un **push** il cui commit (head) contiene la stringa `[skip-ci]` nel messaggio salta i job superflui: `lint`, `test` e, transitivamente, i job a valle (`package`/`testbed`).
- **Opzione B** (scelta adottata): con `[skip-ci]` vengono saltati **tutti** i job, comprensiva la **release** su tag `v*`. Una release può comunque avvenire su un tag il cui commit **non** contiene il token, oppure manualmente via `workflow_dispatch job=release` (con `package_run_id`).
- **`workflow_dispatch` non è mai skippato**: il trigger manuale esplicito esegue sempre.
- Il gate è implementato dal job `ci-skip-check` che calcola `should_skip`; i job a valle lo consumano via `needs` + `if`.

## Matrice dei casi

| Caso | Contenuto commit/evento | Comportamento |
| --- | --- | --- |
| Push normale su `main` | commit senza token | `lint` + `test` eseguiti; `package`/`testbed` saltati (come sempre su push); `release` non parte |
| Push con token | subject con `[skip-ci]` (es. `chore: bump ... [skip-ci]`) | Run creata con `ci-skip-check` ok; `lint`/`test` **skipped**; nessuna esecuzione docker |
| Tag `v*` senza token | commit di release normale | `lint` + `test` + `release` eseguiti; release creata; il bump post-release contiene `[skip-ci]` |
| Tag `v*` con token | commit contiene `[skip-ci]` (Opzione B) | **Tutto saltato**, release compresa; eventuale release di recupero via `workflow_dispatch job=release` con `package_run_id` |
| `workflow_dispatch` | avvio manuale (`job=package` / `job=release`) | Sempre eseguito, mai skippato |
| PR con token | titolo PR oppure messaggio del commit head contiene `[skip-ci]` | `lint`/`test` skipped |

## Dove compare il token

Il job `release`, dopo aver pubblicato la release, esegue il bump di `version.ini` e committa con subject:

```text
Bump version to 1.0.1-SNAPSHOT after release v1.0.0 [skip-ci]
```

Il token `[skip-ci]` è **aggiunto automaticamente** dal passo "Bump version to next SNAPSHOT". Il push di questo commit sul default branch non ri-triggera il workflow.

## Come si usa

- Inserire `[skip-ci]` nel messaggio del commit (subject) quando il commit è di servizio e non richiede lint/test/release.
- Per una release automatica pulita: il tag `v*` deve puntare a un commit **senza** token; la release parte dal push del tag e il bump successivo viaggia con `[skip-ci]`.
- Dopo uno skip totale (tag con token), la release di recupero si lancia manualmente: **Actions → Run workflow → job=release** (con `package_run_id`).

## Link correlati

- Compatibilità del workflow con la release: [Compatibilità](Compatibilita-FlatPress-1-4x-1-5x) (nota sui tag di release non esercitati in questa iterazione).