# Track 1, step 6: scadenza delle password, utenti, chiavi ssh

Assegnato da: … il AAAA-MM-GG. Consegna: AAAA-MM-GG.

## Consegna

Scegliere una delle VM installate nello step 5 ed eseguire i seguenti step

Impostare le scadenze delle password e degli account utilizzando il file /etc/login.defs prima di aggiungere qualsiasi account utente.
Utilizzare i seguenti requisiti per le password: Le password devono scadere dopo 90 giorni, con un periodo di preavviso di cinque giorni
Utilizzate la riga di comando per creare cinque account utente da utilizzare nelle attività successive. Con questi account si sperimenteranno i permessi e la proprietà. Assegnate a ogni utente un nome unico, ma impostateli tutti con la stessa password (per una maggiore sicurezza).
Creare coppia di chiavi RSA tramite ssh-keygen
Riuscire ad autenticasi tramite chiavi ssh sul server

## Stato

| # | Punto | Stato |
|---|---|---|
| 1 | Scelta della VM | ✅ `rock_clone`, il server con Apache |
| 2 | Scadenze in `/etc/login.defs` (90 giorni, preavviso 5) | ✅ `PASS_MAX_DAYS 90`, `PASS_WARN_AGE 5` |
| 3 | Cinque utenti da riga di comando, stessa password | ✅ `user1`-`user5`, hash SHA-512, 90/5 in `shadow`, login via ssh |
| 4 | Coppia di chiavi RSA con `ssh-keygen` | ✅ RSA 4096 sul Mac, `~/.ssh/id_rsa`, senza passphrase |
| 5 | Accesso al server con le chiavi | ✅ `user1`-`user5` entrano dal Mac senza password |

## Implementazione

VM: `rock_clone` (Rocky Linux 9), `ssh -p 2225 remoto@127.0.0.1`. È il server dello step 5, quello con Apache.

### Scadenze in `/etc/login.defs`

Modificato con `sudo vi /etc/login.defs`, prima di creare qualsiasi utente:

```
131:PASS_MAX_DAYS       90
132:PASS_MIN_DAYS       0
133:PASS_WARN_AGE       5
```

- `PASS_MAX_DAYS` da `99999` (circa 273 anni, cioè mai) a `90`: giorni di validità della password dall'ultimo cambio.
- `PASS_WARN_AGE` da `7` a `5`: giorni di preavviso prima della scadenza.
- `PASS_MIN_DAYS` lasciato a `0`: la consegna non lo chiede.

`login.defs` lo legge `useradd` alla creazione e copia i valori nella riga dell'utente in `/etc/shadow`. Gli utenti già esistenti (`remoto`) non cambiano: per questo va fatto prima.

### Cinque utenti con la stessa password

Senza `passwd` interattivo: `useradd -p` vuole l'hash, non la password in chiaro, quindi l'hash si genera prima con `openssl passwd -6` (SHA-512, lo stesso `$6$` di `remoto`).

```
for i in {1..5}; do ash=$(openssl passwd -6 1234); useradd -p "$ash" user${i}; done
```

(lanciato con i privilegi di root). L'hash è calcolato dentro il ciclo: un sale diverso per ogni utente.

Verifica in `/etc/shadow`:

```
user1:$6$kN2sQe4v…:20802:0:90:5:::
```

Campo 3 `20802` = 2026-12-15 (ultimo cambio), 4 `0`, 5 `90`, 6 `5`: le regole di `login.defs` sono arrivate. Campi 7 e 8 (inattività e scadenza dell'account) vuoti.

Prova: `ssh -p 2225 user1@127.0.0.1` dal Mac, entrato con la password.

Scadenza dell'account (campo 8, `usermod -e`) e inattività (campo 7, `-f`) lasciate vuote, per scelta: la scadenza dell'account è una data assoluta che non si ripete e chiude l'account finché root non la sposta, adatta a un contratto a termine. Quella che si ripete ogni 90 giorni è la password, già impostata.

### Coppia di chiavi RSA

Generata sul Mac, il client: la privata resta lì, la pubblica va sul server.

```
ssh-keygen -t rsa -b 4096
```

- `~/.ssh/id_rsa` (privata, `600`) e `~/.ssh/id_rsa.pub` (pubblica, `644`); il nome di default era libero, sul Mac c'era solo `id_ed25519`.
- Fingerprint `SHA256:eWKhAQQbxnCUN7fE/VhA4aUUBp/pdXJ63pJ9pOsyQF0`, 4096 bit.
- Senza passphrase: chi copia `id_rsa` può usarla.

### Accesso con la chiave

La pubblica nell'`authorized_keys` di ogni utente, dal Mac (una password per utente, l'ultima volta):

```
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2225 user1@127.0.0.1
for i in {2..5}; do ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2225 user${i}@127.0.0.1; done
```

`-i` sceglie la chiave: sul Mac ci sono anche `id_ed25519` e un default avrebbe potuto copiare quella. Basta una coppia: identifica me, e la stessa pubblica sta nell'`authorized_keys` di tutti e cinque.

Prova: `ssh -p 2225 user1@127.0.0.1` entra senza chiedere la password. Per gli altri:

```
$ for i in {2..5}; do ssh -p 2225 user${i}@127.0.0.1 whoami; done
user2
user3
user4
user5
```

Approfondimento: [[ssh|Come funziona SSH]].

Approfondimento: [[password-shadow|Password e scadenze]].

## Resoconto
