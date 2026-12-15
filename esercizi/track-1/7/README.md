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
| 6 | Esercizi di `shell_linux.pdf` | ✅ 6/6 |
| 7 | Esercizi di `15-soluzioni.pdf` | ⏳ manca il PDF |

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

#### Esercizio 1

```
[remoto@rock-web ~]$ ls /bin | grep -E ^c | wc -l
42
```

Primo tentativo: `ls -l /bin | grep -E ^c | wc -l`. Due problemi:
- con `-l` ogni riga comincia con i permessi, quindi `^c` cerca la `c` dei permessi e non l'iniziale del nome;
- su Rocky `/bin` è un collegamento simbolico a `usr/bin` (usrmerge). Con `-l`, `ls` mostra il collegamento stesso, `/bin -> usr/bin`, e non il contenuto. Senza `-l` lo segue.

Il conteggio è giusto perché in una pipe `ls` stampa un nome per riga.

#### Esercizio 2

```
[remoto@rock-web ~]$ ls /etc/ | head -7 > file.txt
[remoto@rock-web ~]$ cat file.txt
adjtime
aliases
alternatives
anacrontab
audit
authselect
bash_completion.d
```

«I primi 7» dipendono dal locale. Avevo previsto la stessa lista con `LC_ALL=C`, ma lì le maiuscole vengono prima:

```
[remoto@rock-web ~]$ LC_ALL=C ls /etc/ | head -7
DIR_COLORS
DIR_COLORS.lightbgcolor
GREP_COLORS
NetworkManager
X11
adjtime
aliases
```

#### Esercizio 3

```
ls -a | grep string | wc -l
```

Primo tentativo: `ls | grep string | wc -l`. Provato in `~/prova3` con `string.txt`, `mystring`, `nostr` e `.string_nascosto`, dava 2, perché senza `-a` `ls` salta i nomi che cominciano con il punto. Con `-a` dà 3. `-a` mostra anche `.` e `..`, che qui non danno fastidio; `-A` li esclude.

#### Esercizio 4

```
[remoto@rock-web prova3]$ ls -u /bin | head -10 > file.txt
[remoto@rock-web prova3]$ cat file.txt
stat
vi
less
captoinfo
infotocap
reset
scsi-rescan
ex
rvi
rview
```

Le date di un file sono quattro: `atime` (accesso), `mtime` (modifica del contenuto), `ctime` (cambiamento dell'inode, non la creazione) e `btime` (nascita, con `statx()`). Avevo messo nell'elenco anche `utime`, che non è una data ma una vecchia system call. Con GNU `ls`, `-u` da solo ordina per `atime`; con `-l` serve aggiungere `-t`.

Esperimento: `cat /usr/bin/less > /dev/null` non ha portato `less` in cima. Avevo previsto di sì. La `/` è montata `relatime`: l'`atime` si aggiorna solo se è più vecchio di `mtime` o `ctime`, oppure di più di 24 ore. Approfondimento: [[../../../studio/03-storage/inode|Inode]], sezione sulle date.

#### Esercizio 5

```
[remoto@rock-web prova3]$ a=$(ls /etc); head -7 <<< "$a" >file.txt; tail -6 <<< "$a" >>file.txt
[remoto@rock-web prova3]$ cat file.txt
adjtime
aliases
alternatives
anacrontab
audit
authselect
bash_completion.d
X11
xattr.conf
xdg
yum
yum.conf
yum.repos.d
```

Tentativi:
- `head -7 "$a"`: `head` prende la lista come **nome** di un file da aprire;
- `head -7 < "$a"`: anche `<` vuole il nome di un file;
- `head -7 <<< "$a"`: la here-string passa il **testo** come standard input.

`X11` tra gli ultimi conferma l'ordinamento del locale visto nell'esercizio 2.

#### Esercizio 6

```
[remoto@rock-web prova3]$ ls -t /usr/sbin | head -8 > file.txt
[remoto@rock-web prova3]$ cat file.txt
arptables
arptables-restore
arptables-save
ebtables
ebtables-restore
ebtables-save
ip6tables
ip6tables-restore
```

`-t` ordina per `mtime`. Avevo previsto in cima i file aggiornati dall'ultimo `dnf update`. In cima ci sono invece collegamenti simbolici verso `/etc/alternatives`, creati il 14 dicembre alle 15:57 durante un'installazione. I file veri hanno l'`mtime` della compilazione, non dell'installazione, perché `rpm` conserva le date del pacchetto:

```
[remoto@rock-web prova3]$ ls -l /usr/sbin/sshd
-rwxr-xr-x. 1 root root 416696 May 20  2026 /usr/sbin/sshd
[remoto@rock-web prova3]$ rpm -qi openssh-server | grep -E 'Build Date|Install Date'
Install Date: Mon 14 Dec 2026 03:58:34 PM CET
Build Date  : Wed 20 May 2026 02:47:47 AM CEST
```

## Resoconto
