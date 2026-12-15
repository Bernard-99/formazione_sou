# Track 1, step 5: virtualizzazione, due VM, partizioni custom, Apache

Assegnato da: … il AAAA-MM-GG. Consegna: AAAA-MM-GG.

## Consegna

Installazione e configurazione tool di virtualizzazione e containerizzazione
su workstation con architettura x86 "VirtualBox"
su workstation con architettura ARM (chip Apple, mac M1/M2/M3) provare tramite "VMWare Fusion"
vagrant - https://www.vagrantup.com/
docker - https://www.docker.com/
Installare due VM (Virtual Machine) in modo manuale (con installazione da zero del sistema operativo tramite ISO) scegliendo per una VM Rocky Linux 9 e per l'altra Debian
installare le versioni senza desktop environment
configurare l'utilizzo di partizioni custom rispetto al default (almeno 2 oltre root /)
fare in modo che le due VMs si parlino a livello di rete (quindi provare comunicazione tramite ping)
installare sulla prima VM Apache WeServer
sulla seconda VM avere la possibilità di chiamare Apache Webserver tramite il comando "curl". Apache Web Server deve esporre la stringa "Hello DevOpsTribe!"

## Stato

| # | Punto | Stato |
|---|---|---|
| 1 | VirtualBox (il Mac è `x86_64`, Fusion non serve) | ✅ |
| 2 | Vagrant | ✅ box `bento/rockylinux-9` su VirtualBox, ssh sulla 2230, rifatta da zero con `destroy` e `up` |
| 3 | Docker | ✅ client da MacPorts, daemon nella VM di Colima; `hello-world` uscito con 0 |
| 4 | Rocky Linux 9 da ISO, senza desktop | ✅ reinstallata il 2026-12-14, *Minimal Install*, `multi-user.target` |
| 5 | Debian da ISO, senza desktop | ✅ reinstallata il 2026-12-14, nessun pacchetto desktop, `multi-user.target` |
| 6 | Partizioni custom (almeno 2 oltre `/`) | ✅ verificate con `lsblk -f` su tutte e due |
| 7 | Ping fra le VM | ✅ `.3` ↔ `.4`, 0% di perdita nei due sensi |
| 8 | Apache sulla Rocky | ✅ `httpd` abilitato e attivo, in ascolto su `*:80`, risponde in loopback con «Hello DevOpsTribe!» |
| 9 | `curl` dalla Debian, «Hello DevOpsTribe!» | ✅ `200 OK` dopo aver aperto `http` su firewalld |

## Implementazione

### Le due VM

Si usano i cloni del laboratorio port scanner, reinstallati da zero: la configurazione VirtualBox (rete `labnet`, inoltri, controller) è della VM e resta; il disco è nuovo.

| VM | Ruolo | Firmware / tabella | Rete | Indirizzo (prima) | SSH dal Mac |
|---|---|---|---|---|---|
| `rock_clone` | server web | EFI / GPT | NAT Network `labnet` | `192.168.77.3` | `ssh -p 2225 remoto@127.0.0.1` |
| `deb_clone` | client | BIOS / MBR | NAT Network `labnet` | `192.168.77.4` | `ssh -p 2226 remoto@127.0.0.1` |

Disco da 20 GiB ciascuna, 2048 MB di RAM. ISO: `~/Downloads/Rocky-9.8-x86_64-minimal.iso` e `~/Downloads/debian-13.8.0-amd64-netinst.iso`, sulla porta `SATA-1-0`.

### Prima: i layout di default

L'installazione precedente aveva le partizioni scelte dagli installer, quindi non valeva per la consegna:

- **Rocky:** automatico di Anaconda. `/boot/efi`, `/boot`, e un PV LVM con il VG `rlm` (`root` e `swap`).
- **Debian:** guidato «tutti i file in una partizione». `sda1` `/` ext4, `sda2` partizione estesa, `sda5` swap logica.

### Gli schemi scelti

Il server ha più partizioni del client perché ospita il servizio; su uno LVM, sull'altro partizioni semplici, per mostrare i due approcci.

**Rocky (schema «server web», su LVM):**

| Dispositivo | Dimensione | Mount | FS |
|---|---|---|---|
| `sda1` | 600 MiB | `/boot/efi` | vfat (EFI System Partition) |
| `sda2` | 1 GiB | `/boot` | xfs |
| `sda3` → PV del VG `rl` | 18,4 GiB | | |
| `rl-root` | 8 GiB | `/` | xfs |
| `rl-var` | 4 GiB | `/var` | xfs |
| `rl-log` | 2 GiB | `/var/log` | xfs |
| `rl-www` | 1 GiB | `/var/www` | xfs |
| `rl-swap` | 2 GiB | swap | |
| libero nel VG | 1,41 GiB | | per un futuro `lvextend` (XFS cresce ma non si riduce) |

Motivi: `/var` cresce senza controllo; `/var/log` separato perché i log di un servizio possono riempire tutto; `/var/www` separa il contenuto del sito dal sistema.

**Debian (schema «server classico», partizioni semplici MBR, tutte primarie):**

| Partizione | Dimensione | Mount | FS |
|---|---|---|---|
| n° 1 | 10 GB | `/` | ext4 |
| n° 2 | 4 GB | `/var` | ext4 |
| n° 3 | 3 GB | `/home` | ext4 |
| n° 4 | il resto | swap | |

Quattro primarie sono il massimo di MBR: una quinta partizione richiederebbe un'estesa.

### Come è andata la Rocky

1. **Avvio dalla ISO:** con EFI il firmware ha ignorato l'ordine di avvio e ha avviato il vecchio sistema, perché nella NVRAM c'era la sua voce di boot. Soluzione: **Esc** all'avvio → *Boot Manager* → lettore DVD.
2. **Anaconda grafico inutilizzabile in VirtualBox:** nel partizionamento manuale non accettava l'input (né la capacità, né la riformattazione); ogni punto di mount nuovo prendeva tutto lo spazio. Blivet-GUI non c'è nella ISO minimal.
3. **Partizioni create a mano dalla shell dell'installer** (⌘ sinistro + F2): rimosso il vecchio VG (`vgremove rlm`, `pvremove`, `wipefs -a /dev/sda`), poi `parted` (GPT, ESP con flag `esp`, `/boot`, partizione con flag `lvm`), `pvcreate`, `vgcreate rl`, cinque `lvcreate`. `lvcreate` ha trovato una vecchia firma swap su `root`: residuo della vecchia installazione, cancellato.
4. **Installer in modalità testo:** `reboot`, in GRUB `e` e `inst.text` in fondo alla riga `linux`, Ctrl+X. *Installation Destination* → **Manually assign mount points** (attenzione: di default era selezionato *Use All Space*).
5. **Riformattare tutto:** `sda1`, `sda2`, `rl-log` e `rl-var` avevano ancora i filesystem della vecchia installazione (senza `*` nell'elenco). Tutti e sette segnati con `*`.
6. Fuso Europa/Roma, Kdump disattivato, nome host `rock-web`, utente `remoto` amministratore (gruppo `wheel`), root bloccato, *Minimal Install*.

Verifica: `lsblk -f` mostra lo schema completo; `vgs` dà `VFree` 1,41g. In `/etc/fstab` i volumi LVM sono per nome (`/dev/mapper/rl-root`, stabile perché lo decidi tu), le partizioni per UUID; l'ultima colonna è `0` sugli XFS perché `fsck` non fa niente su XFS (si ripara rileggendo il journal al mount; per i danni c'è `xfs_repair`).

### Come è andata la Debian

Installer testuale (**Install**, non *Graphical install*), partizionamento **Manuale**: nuova tabella msdos sulla riga del disco, poi le quattro partizioni da SPAZIO LIBERO.

Errore: in tasksel ho premuto Invio con le scelte di default e ha cominciato a installare GNOME. VM spenta e installazione rifatta, con solo **server SSH** e **utilità di sistema standard** (il server SSH mancava anche nella prima installazione). GRUB (`grub-pc`, versione BIOS) nel MBR di `/dev/sda`. Nome host `deb-client`, root senza password, quindi `remoto` è nel gruppo `sudo`.

Verifica: `lsblk -f` mostra `sda1` `/`, `sda2` `/var`, `sda3` `/home` (ext4) e `sda4` swap; `/etc/fstab` li monta per UUID. `systemctl get-default` diceva `graphical.target`, che su Debian è il default anche senza desktop; nessun pacchetto desktop installato (`dpkg -l`), quindi impostato `multi-user.target` con `systemctl set-default`.

### Indirizzi stabili: prenotazioni DHCP

Dopo la reinstallazione la Debian ha preso `192.168.77.7` invece di `.4`: per il DHCP un sistema nuovo è un client nuovo, anche con lo stesso MAC. L'inoltro `deb-ssh` (2226 → `.4:22`) puntava al vuoto e `ssh` restava appeso. Soluzione: prenotazioni sul server DHCP di `labnet`, riconosciute dal MAC della scheda.

```bash
VBoxManage dhcpserver modify --network=labnet --vm=rock_clone --nic=1 --fixed-address=192.168.77.3
VBoxManage dhcpserver modify --network=labnet --vm=deb_clone  --nic=1 --fixed-address=192.168.77.4
VBoxManage natnetwork stop  --netname labnet
VBoxManage natnetwork start --netname labnet
```

Dopo un riavvio la Debian ha di nuovo `192.168.77.4` ✅. Inoltri invariati: `rock-ssh` 2225 → `.3`, `deb-ssh` 2226 → `.4`.

### Apache sulla Rocky

1. `httpd` installato con `dnf` (su Rocky il pacchetto di Apache si chiama così; su Debian `apache2`).
2. `systemctl start httpd` lo avvia adesso, `systemctl enable httpd` lo fa partire all'avvio (collegamento in `multi-user.target.wants/`): sono due cose diverse, `status` le mostra nelle righe `Active:` e `Loaded:`.
3. `ss -tln`: `LISTEN 0 511 *:80`, tutti gli indirizzi IPv4 e IPv6.
4. Pagina in `/var/www/html/index.html` (la DocumentRoot, sul volume `rl-www`), creata lì dentro perché prenda l'etichetta SELinux giusta.
5. Prova in loopback: `nc -p 80` è sbagliato (`-p` è la porta sorgente, il `bind` fallisce); `nc 127.0.0.1 80` si collega ma Apache aspetta una richiesta HTTP. `curl -v 127.0.0.1` → `200 OK`, `Content-Length: 19` (18 caratteri più l'a capo di `echo`). La prova in loopback non vede il firewall.

### `curl` dalla Debian e il firewall della Rocky

6. `curl` sulla Debian c'è già.
7. Prima del firewall: `curl -v 192.168.77.3` → «Nessun instradamento per l'host». È firewalld della Rocky che rifiuta (*REJECT*, ICMP *admin prohibited*). Per confronto, `curl` verso la Debian stessa (`.4`, nessuno sulla 80) → «Connessione rifiutata», `RST` del kernel.
8. `firewall-cmd --list-all`: zona `public` (`target: default`, cioè *REJECT*), interfaccia `enp0s3`, servizi `cockpit dhcpv6-client ssh`. Aggiunto il servizio invece di cambiare il target (tutto chiuso, si apre solo ciò che serve):

   ```bash
   sudo firewall-cmd --permanent --zone=public --add-service=http
   sudo firewall-cmd --reload
   ```

   `--permanent` scrive su disco, `--reload` lo rende attivo adesso.
9. `curl -v 192.168.77.3` dalla Debian → `HTTP/1.1 200 OK`, «Hello DevOpsTribe!» ✅
10. Prova dopo il riavvio della Rocky: `uptime` sulla Rocky alle 12:49:15 dice `up 0 min`, il `curl` dalla Debian ha `Date: 11:49:22 GMT` (12:49:22 in Italia) e risponde ancora ✅. `enable` e `--permanent` reggono il riavvio.

### Docker con Colima

1. `docker version`: c'è solo il `Client` (`darwin/amd64`, context `default`); il daemon manca, `/var/run/docker.sock` non esiste. Sul Mac `dockerd` non gira: i container usano namespaces e cgroups del kernel Linux.
2. Colima (*Containers on Lima*) era già installato con MacPorts (0.10.3) ma mai avviato: `port install` non ha fatto nulla, e installato non vuol dire avviato.
3. `colima start`: scarica l'immagine, crea la VM Linux, ci avvia `dockerd` e crea il context `colima`. Ora `docker version` mostra anche `Server` (`linux/amd64`, API negoziata a 1.54) e la catena `dockerd` → `containerd` → `runc`.
4. `docker run hello-world`: immagine non trovata in locale, *pull* da Docker Hub (`library/` = immagini ufficiali, layer, digest `sha256`), container creato, messaggio stampato ✅
5. `docker ps` vuoto, `docker ps -a`: `Exited (0)`, codice di uscita di `/hello`; nome generato `determined_solomon`. Un container vive quanto il suo processo principale.
6. Avvio automatico: no. Colima non porta un `.plist` di launchd (`port contents colima`); si avvia a mano con `colima start` e si ferma con `colima stop`, così la VM non consuma risorse quando Docker non serve.

### Vagrant

1. Vagrant 2.4.9 era già installato (`.pkg` di HashiCorp in `/opt/vagrant`), mai usato: nessuna box, nessun ambiente.
2. Vagrantfile in [`vagrant/`](vagrant/Vagrantfile), accanto al resto dell'esercizio. Box `bento/rockylinux-9` (Chef, provider `virtualbox`, `amd64`), generato con `vagrant init --minimal bento/rockylinux-9`: senza il nome della box sarebbe uscito `config.vm.box = "base"`, che non esiste.
3. `init` scrive solo il file. `vagrant up`: scarica la box una volta in `~/.vagrant.d/boxes`, la importa in VirtualBox, inoltra `22 => 2222`, entra con la *insecure key* e la sostituisce con una coppia nuova, monta la cartella del Vagrantfile in `/vagrant`.
4. `vagrant ssh` → utente `vagrant`, Rocky Linux 9.6; in `/vagrant` ci sono `Vagrantfile` e `.vagrant`.
5. `.vagrant/` nel `.gitignore`: contiene `private_key` e l'`id` della VM nel VirtualBox locale. Su git va la descrizione dell'ambiente, non lo stato.
6. `vagrant destroy` e `vagrant up`: VM nuova dallo stesso Vagrantfile, senza riscaricare la box, con la chiave sostituita di nuovo.
7. Porta ssh fissa per non scontrarsi con la VM della palestra (2222): `config.vm.network "forwarded_port", guest: 22, host: 2230, id: "ssh", auto_correct: true`. Lo stesso `id` sostituisce l'inoltro predefinito; `auto_correct` sceglie un'altra porta se la 2230 è occupata al momento di `up`. Applicato con `vagrant reload` (`halt` più `up`, la VM resta la stessa) → `22 => 2230`, `vagrant ssh` funziona.

## Da fare

1. Resoconto (lo scrivo io).

## Resoconto

