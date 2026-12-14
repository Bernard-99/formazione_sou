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
| 2 | Vagrant | — |
| 3 | Docker | ⏳ installato con MacPorts, mai usato |
| 4 | Rocky Linux 9 da ISO, senza desktop | ✅ reinstallata il 2026-12-14, *Minimal Install*, `multi-user.target` |
| 5 | Debian da ISO, senza desktop | ✅ reinstallata il 2026-12-14, nessun pacchetto desktop, `multi-user.target` |
| 6 | Partizioni custom (almeno 2 oltre `/`) | ✅ verificate con `lsblk -f` su tutte e due |
| 7 | Ping fra le VM | ✅ `.3` ↔ `.4`, 0% di perdita nei due sensi |
| 8 | Apache sulla Rocky | — |
| 9 | `curl` dalla Debian, «Hello DevOpsTribe!» | — |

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

## Da fare

1. Apache sulla Rocky, `curl` dalla Debian con «Hello DevOpsTribe!».
2. Vagrant: installarlo e provarlo.
3. Docker: almeno un container di prova.
4. Resoconto (lo scrivo io).

## Resoconto

