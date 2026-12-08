# Legacy Twitter Automation in Python

## English

A historical Python automation prototype created to explore Twitter workflows with Selenium. The script was originally stored in [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal). It attempted to log in, search for posts, record results locally and send automated replies.

**Status:** archived learning project. It uses old Twitter page selectors and Selenium APIs, and it has not been verified against the current platform. It is not a ready-to-run integration and may need substantial changes before it works. The current platform's access requirements and rules must be reviewed separately.

The original local ChromeDriver path and credential-file reading were removed. The historical script requests credentials interactively only after an explicit `--enable-legacy-automation` opt-in. **That mode can send public replies:** it should not be used without reviewing and updating the code. No credentials, account access or live posting were used to validate this repository.

`latest.csv` is expected by the legacy workflow, and output is written locally. These files and the historical `credential.csv` are ignored by Git. The script's syntax and disabled-by-default guard have been checked; the browser flow was not tested.

## Italiano

Un prototipo storico di automazione in Python creato per esplorare i flussi di Twitter con Selenium. Lo script era originariamente contenuto in [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal). Tentava di accedere, cercare post, salvare i risultati in locale e inviare risposte automatiche.

**Stato:** progetto didattico archiviato. Usa vecchi selettori delle pagine Twitter e API Selenium non recenti; non è stato verificato sulla piattaforma attuale. Non è un'integrazione pronta all'uso e potrebbe richiedere modifiche sostanziali. I requisiti di accesso e le regole attuali della piattaforma vanno verificati separatamente.

Sono stati rimossi il percorso locale originale di ChromeDriver e la lettura delle credenziali da file. Lo script storico richiede le credenziali in modo interattivo solo dopo l'attivazione esplicita con `--enable-legacy-automation`. **Questa modalità può inviare risposte pubbliche:** non usarla senza prima rivedere e aggiornare il codice. Non sono state usate credenziali, accessi o pubblicazioni reali per verificare il repository.

Il flusso storico si aspetta `latest.csv` e scrive i risultati in locale. Questi file e lo storico `credential.csv` sono esclusi da Git. Sono stati controllati la sintassi dello script e il blocco predefinito; il flusso nel browser non è stato testato.
