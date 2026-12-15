---
tags:
  - storage
  - nota
aliases:
  - Inode e scrittura dei file
---
# Inode e scrittura dei file

## Come funziona quando salvi un file
  
Quando salvi un file, il file system avvia una complessa operazione di scomposizione e registrazione, dividendo il lavoro in 3 fasi principali.
### La frammentazione in "cluster" (la scomposizione)

Siccome il file system lavora in cluster, ovvero blocchi logici di settori, prima capisce quanto spazio è necessario, poi va alla ricerca dei settori liberi anche distanti fra loro. È questo il motivo per cui si chiama frammentazione.
### Scrittura fisica sul disco

Il file system invia i comandi all'hardware, cioè alla testina dell'hard disk o ai chip della memoria SSD, e ordina di scrivere i dati suddivisi per cluster.

A questo livello, l'hardware ha scritto solo una sequenza di 0 e 1 magnetici o elettrici.
### La registrazione nell'indice centrale

Ogni file system ha un indice centrale, chiamato **MFT** su Windows NTFS o **Tabella degli inode** su Linux.

La tabella è fatta così:
```text

INODE: 125403

--------------------------------------------------------------------------

Tipo di file:      File regolare (non è una cartella o un link)

Permessi (Chmod):  rw-r--r-- (lettura/scrittura per il proprietario,

                   solo lettura per gli altri)

ID Proprietario:   1000 (utente: matteo)

ID Gruppo:         1000 (gruppo: users)

Dimensione:        245760 bytes (240 KB)

Conteggio Link:    1 (quanti nomi puntano a questo inode)

  

DATE E ORARI:

  Accesso (atime):  19 Ottobre 2026, 10:15:22

  Modifica (mtime): 19 Ottobre 2026, 12:30:00

  Cambio (ctime):   19 Ottobre 2026, 12:30:00

  

MAPPA DEI BLOCCHI FISICI (dove stanno i dati sul disco):

  [Blocco 0] -> Settore 4500123

  [Blocco 1] -> Settore 4500124

  [Blocco 2] -> Settore 4500125

  [Blocco 3] -> Settore 4580900  <-- (Vedi? Il file è frammentato, fa un salto!)

  [Blocco 4] -> Settore 4580901

--------------------------------------------------------------------------

```

  

L'inode contiene solo le proprietà del file, cioè chi lo possiede, quando è stato modificato e i permessi di sicurezza, oltre all'elenco esatto dei blocchi fisici di memoria in cui sono sparsi i pezzi del file.

## Le quattro date e `relatime`

| Data | Nome | Quando cambia |
|---|---|---|
| `atime` | *access time* | lettura del contenuto |
| `mtime` | *modification time* | scrittura del contenuto |
| `ctime` | *change time* | qualsiasi cambio dell'inode: permessi, proprietario, link, e anche il contenuto. **Non** è la data di creazione |
| `btime` | *birth time* | mai: la nascita del file. Si legge con `statx()` (2017), e non tutti i filesystem la hanno |

`utime` invece non è una data: è la vecchia system call che le cambia, oggi sostituita da `utimensat()` (la usa `touch`).

Aggiornare l'`atime` a ogni lettura vorrebbe dire una scrittura su disco per ogni lettura. Per questo il kernel offre tre opzioni di mount:
- `strictatime`: aggiorna sempre, come vuole POSIX;
- `noatime`: non aggiorna mai, ma rompe i programmi che confrontano `atime` e `mtime` (ad esempio `mutt`, per capire se c'è posta nuova);
- `relatime` (*relative atime*), il default da Linux 2.6.30 (2009): aggiorna solo se l'`atime` è più vecchio di `mtime` o `ctime`, oppure di più di 24 ore.

Si vede con `findmnt /` nella colonna `OPTIONS`. Nel [[../../esercizi/track-1/7/README|track 1, step 7]], `cat /usr/bin/less` non ha portato `less` in cima a `ls -u`, perché era già stato letto poco prima.

## Come si collega la tabella degli inode ai file?

I file hanno ognuno il proprio inode, che non dipende dal nome del file o dalla sua posizione. È un identificativo numerico.

Infatti, quando cambi la posizione del file o lo rinomini, cambia solo la posizione all'interno della cartella in cui lo posizioni o il suo nome nel file della cartella, ma l'inode rimane lo stesso.

---

**Area:** [[mappa-storage|Storage]]  
**Vedi anche:** [[filesystem|Filesystem]] · [[block-group|Block e block group]] · [[journaling|Journaling]] · [[integrita-fsck|Integrità del filesystem e fsck]]
