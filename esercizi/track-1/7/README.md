# Track 1, step 7: permessi, gruppi, esercizi sulla shell

Assegnato da: … il AAAA-MM-GG. Consegna: AAAA-MM-GG.

## Consegna

Scegliere una delle VM installate nello step 5 ed eseguire i seguenti step

Creare file di nome "foo.log" tramite comando "touch"
Assegnare permessi di lettura, scrittura ed esecuzione per il proprietario al file foo.log
Creare un gruppo denominato "foobar"
Cambiare il gruppo proprietario di foo.log in foobar
Seguire passo passo gli esercizi svolti (quindi replicarli) del seguente PDF shell_linux.pdf
Seguire passo passo gli esercizi svolti (quindi replicarli) del seguente PDF 15-soluzioni.pdf

## Stato

| # | Punto | Stato |
|---|---|---|
| 1 | Scelta della VM | ✅ `rock_clone`, la stessa dello step 6 |
| 2 | `foo.log` creato con `touch` | ✅ nasce `-rw-r--r--` (umask `0022`) |
| 3 | Lettura, scrittura ed esecuzione per il proprietario | ✅ `chmod u+rwx`, diventa `-rwxr--r--` |
| 4 | Gruppo `foobar` | ✅ `sudo groupadd foobar` |
| 5 | `foo.log` al gruppo `foobar` | ✅ `sudo chgrp`, senza `sudo` è negato |
| 6 | Esercizi di `shell_linux.pdf` | ⏳ 0/6 |
| 7 | Esercizi di `15-soluzioni.pdf` | — |

## Implementazione

VM: `rock_clone` (Rocky Linux 9), `ssh -p 2225 remoto@127.0.0.1`, utente `remoto`, nella home.

### `foo.log` e i permessi del proprietario

Previsione: umask `0022`, quindi il file nasce `0666 & ~0022 = 0644`, cioè `-rw-r--r--`.

Al primo tentativo `foo.log` esisteva già da una prova precedente: `touch` ha aggiornato solo le date e il file era già `-rwxr--r--`. L'ho cancellato e ricreato:

```
[remoto@rock-web ~]$ umask
0022
[remoto@rock-web ~]$ rm foo.log
[remoto@rock-web ~]$ touch foo.log
[remoto@rock-web ~]$ ls -l foo.log
-rw-r--r--. 1 remoto remoto 0 Dec 15 16:18 foo.log
[remoto@rock-web ~]$ chmod u+rwx foo.log
[remoto@rock-web ~]$ ls -l foo.log
-rwxr--r--. 1 remoto remoto 0 Dec 15 16:18 foo.log
```

### Gruppo `foobar` e `chgrp`

Previsione: `groupadd` vuole `sudo`, `chgrp` no, perché `remoto` è il proprietario del file. Sbagliata per `chgrp`:

```
[remoto@rock-web ~]$ sudo groupadd foobar
[remoto@rock-web ~]$ chgrp foobar foo.log
chgrp: changing group of 'foo.log': Operation not permitted
[remoto@rock-web ~]$ sudo chgrp foobar foo.log
[remoto@rock-web ~]$ ls -l
-rwxr--r--. 1 remoto foobar 0 Dec 15 16:18 foo.log
```

Con `id` si vede che `remoto` non è in `foobar`. Senza privilegi, il proprietario può cambiare il gruppo del file solo verso un gruppo a cui appartiene. Approfondimento: [[../../../studio/06-comandi/permessi|Permessi, proprietario e gruppo]].

### Esercizi di `shell_linux.pdf`

1. Determinare il numero di files nella directory /bin la cui prima lettera è “c”.
2. Creare un file contenente i nomi dei primi 7 files della directory /etc.
3. Determinare il numero dei files della current directory nel cui nome compare la stringa “string”.
4. Creare un file contenente una lista col nome di 10 comandi di /bin ordinati secondo il momento dell’ultimo accesso.
5. Creare un file contenente i nomi dei primi 7 files e gli ultimi 6 files (in ordine alfabetico) della directory /etc.
6. Creare un file contenente una lista coi nomi di 8 files in /usr/sbin ordinati secondo il momento dell’ultima modifica.

## Resoconto
