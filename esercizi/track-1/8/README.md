# Track 1, step 8: Script Coding Mirroring

## Consegna

Creare un repo GitHub con i seguenti script versioni in appositi repo GIT.

Per ogni script creare un file con spiegazione del codice (aiutarsi con Google e con il man)

ref: https://tldp.org/LDP/abs/html/

- Example 2-1. cleanup: A script to clean up log files in /var/log
- Example 9-5. Am I root?
- Example 4-5. Positional Parameters
- Example 4-2. Plain Variable Assignment
- Example 6-1. exit / exit status
- Example 37-5. A simple address database
- Example 32-7. A Simple Implementation of a Progress Bar

Il codice degli esempi è quello dell'*Advanced Bash-Scripting Guide* ai link sopra.

## Stato

| # | Punto | Stato |
|---|---|---|
| 1 | Repo GitHub | ✅ script e spiegazioni in `formazione_sou`, `esercizi/track-1/8` |
| 2 | `2-1-cleanup` | ✅ provato su `lab-rocky`, spiegazione in `cleanup.md` |
| 3 | `4-2-naked-variables` | ✅ provato su `lab-rocky`, spiegazione in `naked-variables.md` |
| 4 | `4-5-positional-parameters` | ✅ provato su `lab-rocky`, spiegazione in `positional-parameters.md` |
| 5 | `6-1-exit-status` | ✅ spiegazione in `exit-status.md` |
| 6 | `9-5-am-i-root` | ✅ spiegazione in `am-i-root.md` |
| 7 | `32-7-progress-bar2` | ✅ spiegazione in `progress-bar2.md` |
| 8 | `37-5-fetch_address` | ✅ spiegazione in `fetch_address.md` |

Ogni esempio ha una cartella col suo numero nella guida, lo script e un `.md` con la spiegazione.

## Implementazione

## Resoconto

Ho messo i sette esempi della *Advanced Bash-Scripting Guide* in questo repo, in `esercizi/track-1/8`: una cartella per esempio, con il numero che ha nella guida, lo script copiato così com'è e un `.md` che lo spiega riga per riga. Ho lavorato su `lab-rocky`, come utente `remoto`.

In `cleanup` pensavo che `messages` e `wtmp` finissero in `/`. Invece dopo `cd /var/log` i nomi relativi si riferiscono a quella cartella. Lanciato da utente, lo script dà `Permesso negato`, e l'errore è firmato dalla shell (`cleanup.sh: riga 5:`), non da `cat`. Io pensavo che la shell controllasse se poteva leggere il file. In realtà per eseguire `>` la shell apre il file in scrittura e lo tronca prima di lanciare il comando: se l'apertura fallisce, `cat` non parte nemmeno, e lo script stampa comunque `Log cleaned up.`. Avevo anche detto che i due file li legge solo root. `ls -l` mostra invece `wtmp` come `-rw-rw-r-- root utmp`, tanto che `last` funziona senza `sudo`, mentre `messages` è `-rw-------`. Il `cat /dev/null` è superfluo: per svuotare un file basta `> file`, mentre `echo "" > file` lascia un a capo.

`naked-variables` mostra i modi di assegnare una variabile. `let` valuta l'aritmetica, e le sequenze `\"` che avevo preso per parentesi stampano le virgolette. Pensavo che dopo il `for` la variabile tornasse al valore di prima, ma resta all'ultimo della lista: l'ho visto con `x=prima; for x in 1 2 3`. Con `read a b` e tre parole, l'ultima variabile prende tutto il resto.

In `positional-parameters`, `$0` è il nome dello script così come l'ho scritto: compare `./` solo se lo lancio in quel modo, dopo `chmod +x`. `$10` senza graffe è `$1` seguito da uno `0`, e passando gli argomenti `1 … 10` l'errore non si vede, perché esce comunque `10`. `$*` lasciato fuori dalle virgolette perde gli spazi multipli.

`exit-status` mostra il codice di uscita, che la shell mette in `$?` e che vale sempre per l'ultimo comando: `0` è successo, `127` comando non trovato, `exit 113` lo restituisce a chi ha lanciato lo script. Il codice sta in 8 bit, quindi i codici propri si scelgono tra 1 e 125.

In `am-i-root` avevo spiegato il confronto con l'UID dicendo che l'UID è univoco e numerico. In realtà non è univoco: due nomi possono avere lo stesso UID. Il confronto è giusto perché il kernel concede i privilegi all'UID 0, non al nome `root`. `$UID` lo imposta bash, `-eq` confronta numeri e `=` stringhe, e per i permessi conta l'UID effettivo, `$EUID`.

`progress-bar2` è quello che mi ha insegnato di più. La `&` fa partire una subshell in background che stampa un puntino al secondo, mentre lo script principale lavora. Non conoscevo `trap`: sostituisce l'azione predefinita di un segnale con un comando. Avevo letto `kill -USR1 $pid` come se il PID andasse a `exit`, e pensavo che `kill` servisse solo a uccidere. In realtà `kill` manda un segnale, e il PID gli dice a quale processo. La barra ha una trappola che all'arrivo di `USR1` esegue `exit`. Senza la trappola su `EXIT` del principale, un Ctrl+C ucciderebbe solo il principale e la barra resterebbe orfana a stampare puntini. Il `wait` dopo il `kill` serve perché la barra esegue la trappola solo quando finisce lo `sleep` in corso, quindi può restare viva fino a un secondo dopo il segnale.

`fetch_address` usa un array associativo, cioè chiave e valore come in un dizionario, creato con `declare -A`. `${!address[*]}` dà le chiavi. Senza `declare -A`, bash tratta l'array come indicizzato: le chiavi diventano espressioni aritmetiche, `Charles` vale 0, e le tre assegnazioni finiscono tutte nella stessa casella. Resta solo l'ultimo indirizzo, e lo script non dà nessun errore. Lo shebang `#!/bin/bash4` punta a un file che non esiste, quindi lo script funziona solo lanciato con `bash`.
