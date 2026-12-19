# NetManager Hosting Enterprise Pro — Manual de utilizare și instalare

**Versiunea 1.35.4** · Panou de web hosting (echivalent cPanel + WHM + aaPanel), curat, modular, fără telemetrie. Instalare dintr-o comandă pe Proxmox LXC, 14 zile de probă, apoi licență pe viață.

**NIS2.** Platforma servește **analizelor de risc NIS2** și face parte dintr-o ofertă de **soluții complete pentru conformarea NIS2**: evaluare inițială → analiză de risc → implementare și securizare → mentenanță. Protejăm infrastructura IT a spitalelor, instituțiilor publice și companiilor prin măsuri adaptate riscurilor operaționale — de la identificarea vulnerabilităților până la operarea infrastructurii în condiții de securitate. Ce oferă panoul concret, măsurat, și ce nu acoperă: [secțiunea 14](#14-nis2-ce-oferă-panoul-și-ce-rămâne-organizațional).

> NetManager Hosting rulează pe un server Ubuntu dedicat sau într-un container LXC pe Proxmox. Administrarea se face dintr-un panou web pe portul `8443`, cu autentificare în doi pași (2FA). Platforma e construită pe o arhitectură cu privilegii separate: nimic din interfața web nu rulează ca `root`.

---

## Cuprins

1. [Ce este și cum e construit](#1-ce-este-și-cum-e-construit)
2. [Funcționalități](#2-funcționalități)
3. [Cerințe de sistem](#3-cerințe-de-sistem)
4. [Instalare pe Proxmox (recomandat)](#4-instalare-pe-proxmox-recomandat)
5. [Instalare pe un server Ubuntu dedicat](#5-instalare-pe-un-server-ubuntu-dedicat)
6. [Configurare inițială](#6-configurare-inițială)
7. [Ghid pe module](#7-ghid-pe-module)
8. [API și tokenuri](#8-api-și-tokenuri)
9. [Actualizări](#9-actualizări)
10. [Backup și recuperare după dezastru](#10-backup-și-recuperare-după-dezastru)
11. [Licențiere](#11-licențiere)
12. [Depanare](#12-depanare)
13. [Securitate](#13-securitate)
14. [NIS2: ce oferă panoul și ce rămâne organizațional](#14-nis2-ce-oferă-panoul-și-ce-rămâne-organizațional)
15. [Arhitectura de hosting, livrare și retenție](#15-arhitectura-de-hosting-livrare-și-retenție)

---

## 1. Ce este și cum e construit

NetManager Hosting Enterprise Pro este un panou de control pentru găzduire web: conturi de hosting, site-uri, baze de date, DNS, e-mail, certificate SSL, Docker, backup și multe altele — toate dintr-o singură interfață.

**Arhitectură (privilegii separate):**

```
browser ──HTTPS 8443──▶ nginx ──socket──▶ backend FastAPI (utilizator nmhosting, FĂRĂ rețea)
                                              │ (o linie JSON pe socket Unix, SO_PEERCRED)
                                              ▼
                                    daemon privilegiat (root, listă albă de acțiuni, fără shell)
```

- **nginx** — primește conexiunile pe `8443` și servește interfața.
- **backend FastAPI** — rulează ca utilizatorul `nmhosting`, fără acces la rețea; validează sesiuni, CSRF, roluri (RBAC), jurnal de audit (lanț SHA-256 imutabil).
- **daemon privilegiat** — singurul care rulează ca `root`; acceptă doar acțiuni dintr-o listă albă (whitelist Pydantic), nu execută shell arbitrar.

**Tehnologii:** Python (FastAPI) + daemon, Vue 3 + TypeScript (interfață), SQLite (WAL), nginx. Fără dependențe cloud.

---

## 2. Funcționalități

Platforma e împărțită în module. Toate cele de mai jos sunt **implementate** în versiunea acestui manual (rândul „Versiunea” de sus).

### Nucleu

| Modul | Ce face |
|---|---|
| **Panou de bord** | Stare live a serverului, servicii, resurse |
| **Servicii** | Pornire/oprire/stare pentru serviciile de sistem |
| **Firewall și Fail2Ban** | UFW cu anti-blocare + jail-uri fail2ban (SSH, panou, mail, webmail) |
| **Utilizatori panou și audit** | Conturi de panou, roluri, 2FA (TOTP), jurnal de audit imutabil |

### Hosting

| Modul | Ce face |
|---|---|
| **Conturi hosting** | Conturi izolate, fiecare cu utilizatorul lui de sistem și pool PHP propriu |
| **Pachete** | Planuri cu limite (spațiu, baze de date, domenii etc.) |
| **Site-uri** | Vhost-uri nginx generate automat |
| **Domenii** | Domenii și subdomenii pe cont |
| **Reverse proxy** | Publicare de aplicații interne (ex. pe `127.0.0.1`) cu SSL |
| **PHP** | Versiuni PHP și setări per cont (pool FPM) |
| **Baze de date** | MariaDB — baze, utilizatori, drepturi |
| **Manager de fișiere** | Navigare, editare, încărcare/descărcare în dosarul contului |
| **FTP / SFTP** | Acces SFTP izolat (chroot) pe cont |
| **Certificate SSL** | Let's Encrypt (client ACME) cu reînnoire automată |
| **Reselleri** | Conturi de reseller cu pachete permise și limite |
| **Aplicații** | Instalator dintr-un clic (ca Softaculous): WordPress, Joomla, Drupal, PrestaShop, OpenCart, Nextcloud, Matomo, phpMyAdmin, Adminer; actualizare automată (opțională, pe instalare); pentru WordPress, și un panou de **module și teme** legat la wordpress.org (căutare, instalare, activare, actualizare în masă, ștergere). Versiunea se ia singură de la producător (din numele arhivei publicate, nu din etichetă) și se verifică cu suma publicată de el; extensiile PHP cerute se verifică înainte de instalare; actualizare dintr-un clic, cu copie de siguranță înainte și revenire automată dacă ceva cade; clonă / site de probă pentru WordPress |

### DNS și e-mail

| Modul | Ce face |
|---|---|
| **DNS (BIND9)** | Zone DNS, inclusiv transfer către un server secundar (AXFR cu cheie TSIG) |
| **IP-uri și reverse DNS** | IP-uri, PTR, zone inverse |
| **E-mail** | Postfix + Dovecot + OpenDKIM (SPF/DKIM/DMARC), căsuțe pe domeniu |
| **Webmail** | Roundcube servit din panou |

### Enterprise

| Modul | Ce face |
|---|---|
| **Migrare cPanel** | Import din backup complet cPanel (structură, DNS, e-mail cu mesaje, fișiere, opțional baze de date) |
| **Backup** | Copii pe cont/server, rotație, destinații criptate (local, SFTP/NAS, S3) |
| **Recuperare după dezastru** | Verificarea copiilor și restaurare completă pe server nou |
| **Docker** | Doar admin — containere, imagini, volume, compose, porturi pe `127.0.0.1` prin reverse proxy |
| **Cron și sarcini** | Sarcini programate, rulate ca utilizatorul contului |
| **Terminal** | Terminal în browser (root — oprit implicit; sau ca utilizatorul contului), sesiuni înregistrate |
| **Rețea** | Numai vizualizare + diagnostic (interfețe, rute, DNS, ping, traceroute, test port, MTU) |
| **Actualizări** | Actualizarea panoului din interfață (pachet verificat, rulat prin systemd) |
| **Notificări** | Veghe la 5 min + alarme pe e-mail și ntfy |

### Platformă

| Modul | Ce face |
|---|---|
| **Profilul firmei** | Date firmă, logo, GPS, GeoIP — folosite în banner, facturi, licență |
| **API și tokenuri** | Tokenuri de API per utilizator, cu drepturi pe zone ([secțiunea 8](#8-api-și-tokenuri)) |
| **Igienă și audit (NIS2)** | Inventar al resturilor și audit de securitate (scanare numai citire), cu raport JSON / Markdown, plan de acțiune și corespondență NIS2; curățarea se aplică numai prin carantină cu revenire (din 1.35.0; numai administrator) |
| **SEO și Webmaster** | Evidența domeniilor, dovada că domeniul e al tău (înregistrare TXT în DNS), audit tehnic (HTTPS, redirecționări, `robots.txt`, sitemap, antete) făcut de un lucrător izolat, fără rețea către rețeaua internă; modulul e generic, fără niciun domeniu scris în cod |
| **Integrare ARIA** | Asistentul ARIA vede panoul și propune acțiuni, aprobate de pe telefon |
| **Licență** | Probă 14 zile → licență pe viață ([secțiunea 11](#11-licențiere)) |

---

## 3. Cerințe de sistem

| | Minim | Recomandat |
|---|---|---|
| **Sistem de operare** | Ubuntu **22.04 / 24.04 / 26.04 LTS** | 24.04 LTS |
| **Arhitectură** | x86_64 | x86_64 |
| **Python** | 3.10–3.14 (vine cu Ubuntu) | — |
| **init** | systemd ca PID 1 | systemd |
| **CPU** | 1 vCPU | **cel puțin 4 vCPU** (hosting complet) |
| **RAM** | 1 GB | **8 GB sau mai mult** (hosting + mail) |
| **Disc liber** | 2 GB | 20 GB+ |
| **Hostname** | oricare | **FQDN** (ex. `srv1.domeniu.ro`) — necesar pentru mail și PTR |

**Porturi folosite:** `8443` (panoul), `80`/`443` (site-uri), `25`/`465`/`587` (e-mail), `53` (DNS), `993`/`995` (IMAP/POP securizat).

> Instalarea se face pe o mașină **curată** (Ubuntu proaspăt), nu peste un server cu nginx/Apache configurat manual.

---

## 4. Instalare pe Proxmox (recomandat)

Scriptul `install-cpanel.sh` creează un container LXC, descarcă pachetul de pe GitHub și instalează panoul — totul dintr-o singură comandă.

### 4.1. O singură comandă

În **consola nodului Proxmox** (ca `root`):

```bash
bash -c "$(curl -fsSL https://github.com/stochianmircea/general-securiti-klm-ai-noc/releases/latest/download/install-cpanel.sh)"
```

Scriptul, pe rând:

1. verifică/descarcă template-ul LXC (Ubuntu) pe storage-ul de template-uri;
2. creează containerul (`pct create`, neprivilegiat, cu `nesting` + `keyctl`);
3. îl pornește și așteaptă rețeaua și `systemd`;
4. descarcă pachetul panoului de pe GitHub, verifică suma SHA-256 și rulează instalarea;
5. afișează la final **starea serviciilor, CTID-ul, adresa IP și URL-ul** de acces.

### 4.2. Parametri (opțional)

Îi pui **înainte** de comandă, fără să editezi scriptul:

```bash
CTID=131 HOSTNAME_CT=cpanel DISK_SIZE=40 CORES=4 RAM=4096 STORAGE=local-lvm \
  bash -c "$(curl -fsSL https://github.com/stochianmircea/general-securiti-klm-ai-noc/releases/latest/download/install-cpanel.sh)"
```

| Variabilă | Implicit | Ce e |
|---|---|---|
| `CTID` | `auto` | ID container (auto = următorul liber) |
| `HOSTNAME_CT` | `cpanel` | numele containerului |
| `DISK_SIZE` | `30` | disc rootfs (GB) |
| `CORES` | `2` | nuclee CPU |
| `RAM` | `2048` | memorie (MB) |
| `STORAGE` | `local-lvm` | storage pentru rootfs |
| `TEMPLATE_STORAGE` | `local` | storage pentru template-uri LXC |
| `BRIDGE` | `vmbr0` | puntea de rețea |
| `IP` | `dhcp` | `dhcp` sau CIDR static (ex. `192.0.2.50/24`, atunci pune și `GATEWAY`) |
| `TEMPLATE` | `ubuntu-24.04-standard` | template-ul LXC |
| `PANEL_PORT` | `8443` | portul panoului |

### 4.3. După instalare

```bash
pct enter <CTID>                           # intri în container
nmh-admin create-admin --username admin    # creezi primul administrator (parola o tastezi tu)
```

Apoi deschizi `https://<IP>:8443` în browser. Continuă cu [Configurare inițială](#6-configurare-inițială).

---

## 5. Instalare pe un server Ubuntu dedicat

Dacă instalezi direct pe o mașină Ubuntu (nu în LXC):

```bash
tar -xzf netmanager-hosting-<versiune>.tar.gz
cd netmanager-hosting
sudo bash install.sh
```

**Opțiuni utile:**

| Opțiune | Efect |
|---|---|
| `--yes` | aprobă automat pașii care cer confirmare |
| `--panel-port N` | portul panoului (implicit `8443`) |
| `--enable-ufw` | pornește UFW (după ce adaugă regulile pentru SSH și panou) |
| `--config FIȘIER` | instalare fără întrebări, din `KEY=VALUE` (fișier `0600`, al lui root) |
| `--skip-tests` | nu rulează verificarea finală |
| `--restart` | reia de la început |

Instalatorul e **idempotent** (se poate relua), nu suprascrie configurații existente fără aprobare și nu folosește parole implicite. Jurnalul complet: `/var/log/netmanager-hosting/install.log`.

---

## 6. Configurare inițială

### Pasul 1 — Primul administrator

Nu există parolă implicită. O creezi tu:

```bash
nmh-admin create-admin --username admin
```

La prima autentificare, panoul cere **activarea 2FA** (aplicație TOTP — Google Authenticator, Aegis etc.).

### Pasul 2 — Certificatul panoului

La instalare, panoul primește un certificat **auto-semnat**. La prima vizită, browserul avertizează — compară **amprenta SHA-256** afișată de instalator cu cea din browser, apoi acceptă.
Mai târziu, din modulul **Certificate SSL**, poți emite un certificat Let's Encrypt real pentru numele panoului (ex. `cp.domeniul-tau.ro`).

### Pasul 3 — Profilul firmei

În **Profilul firmei** completezi: nume, CUI, adresă, telefon, logo, (opțional) GPS. Datele apar în bannerul de autentificare, în subsol, în antetul e-mailurilor și în licență/facturi.

### Pasul 4 — Rețea și DNS (dacă găzduiești public)

- Deschide porturile necesare spre server (vezi [secțiunea 3](#3-cerințe-de-sistem)).
- Setează **PTR-ul** IP-ului public la furnizorul tău (panoul îți spune ce valoare trebuie).
- DNS-ul poate rămâne la registrar sau pe BIND-ul din panou (modulul **DNS**).

### Pasul 5 — Licența

Panoul pornește cu **14 zile de probă**. Pentru licența pe viață, vezi [secțiunea 11](#11-licențiere).

---

## 7. Ghid pe module

> Interfață comercială: listele lungi arată **primii 10 + căutare + „next"**, iar la **Editează** se deschide doar elementul respectiv, cu tot ce ține de el într-un loc.

- **Conturi hosting** → „Adaugă cont": alegi domeniul principal, pachetul și versiunea PHP. Fiecare cont are utilizatorul lui de sistem și e izolat în `/srv/hosting/<cont>`.
- **Site-uri / Domenii** → adaugi domenii și subdomenii; vhost-ul nginx se generează automat. Pe fiecare site cu director web, administratorul și revânzătorul au butonul **Repară permisiunile** (scutul): resetează recursiv proprietarul și drepturile din directorul web (directoare 755, fișiere 644, fișierele cu parole 600; rădăcina web rămâne 750 `cont:www-data`; acasa contului nu se atinge).
- **Certificate SSL** → emiti Let's Encrypt pentru domeniile contului; reînnoirea e automată.
- **Baze de date** → creezi baze MariaDB și utilizatori, cu drepturi.
- **E-mail** → creezi căsuțe pe domeniu; panoul configurează SPF/DKIM/DMARC. **Webmail** (Roundcube) e servit de panou.
- **Aplicații** → instalezi WordPress/Joomla etc. într-un clic.
- **Docker** (doar admin) → lansezi proiecte din `compose`; porturile se publică doar pe `127.0.0.1` și se expun prin **Reverse proxy** cu SSL.
- **Backup** → vezi [secțiunea 10](#10-backup-și-recuperare-după-dezastru).
- **Terminal** → terminal în browser; cel de `root` e **oprit implicit** și se pornește din Setări, cu parolă + 2FA la fiecare sesiune.
- **API și tokenuri AI** → asistentul AI din panou, cheile tale și tokenii ARIA:
  - **Cheile tale (BYOK)** — pui oricâte chei pe furnizor (OpenAI, Anthropic, Gemini, Meta), fiecare cu o **etichetă** (`hosting`, `client-x`, `rezerva`) și, dacă vrei, un **buget lunar** de tokeni cu prag de alertă. Cheia se păstrează criptată și nu se mai afișează. Plătești direct la furnizor.
  - **Tokeni ARIA** — cumperi pachete de la noi; pui tokenul tău ARIA și apeși „Verifică și Confirmă", iar soldul se sincronizează. ARIA e și furnizor în rută.
  - **Ruta de ieșire** — „Auto" (cheile tale, apoi ARIA) sau **„Rută personalizată"**: un lanț, pasul 1 → pasul 2 → … Dacă un pas nu poate (cheie respinsă, prea multe cereri, buget consumat, sold 0), se trece **singur** la următorul. Sub lanț vezi exact cum se încearcă acum.
  - **Consumul** se vede pe fiecare etichetă: cereri, tokeni, cost estimat în RON, % din buget. Costul apare numai după ce administratorul pune prețurile furnizorului (RON la 1.000.000 de tokeni).

---

## 8. API și tokenuri

Fiecare utilizator (admin, reseller, client) își face **tokenuri proprii**. Un token vede exact ce vede creatorul lui și are drepturi pe **zone**.

### 8.1. Format și trimitere

- Format: `nmht_<12 hex>_<secret>`. În baza de date rămâne **numai SHA-256** al tokenului — tokenul în clar se vede o singură dată, la creare.
- Se trimite în antet:

```
Authorization: Bearer nmht_xxxxxxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

- Cererile cu token **nu au cookie**, deci nici CSRF. Maxim **20 de tokenuri** per utilizator.
- Opțional: **listă de IP-uri permise** și **dată de expirare**.
- **Operațiile critice** (cele care cer reconfirmarea parolei — root, ștergeri, instalări) **NU merg prin token**; răspunsul e `403 token_critical`.

### 8.2. Zone și drepturi

Un token primește pe fiecare zonă dreptul **citire** (read) sau **citire + scriere** (write).

| Zonă | Acoperă |
|---|---|
| `accounts` | conturi, pachete, hosting, reselleri |
| `sites` | site-uri, domenii, reverse proxy, PHP |
| `databases` | baze de date |
| `files` | manager de fișiere, SFTP |
| `ssl` | certificate |
| `dns` | DNS, IP-uri |
| `mail` | e-mail, webmail |
| `cron` | sarcini programate |
| `backups` | backup |

Zone numai pentru **admin**: `migration`, `docker`, `network`, `notifications`, `system`, `aria`.

### 8.3. Exemple

```bash
# Lista conturilor de hosting (token cu zona accounts:read)
curl -s https://cp.domeniul-tau.ro:8443/api/v1/accounts \
  -H "Authorization: Bearer nmht_xxxxxxxxxxxx_..."

# Creează o zonă DNS (token cu zona dns:write)
curl -s -X POST https://cp.domeniul-tau.ro:8443/api/v1/dns/zones \
  -H "Authorization: Bearer nmht_xxxxxxxxxxxx_..." \
  -H "Content-Type: application/json" \
  -d '{"domain":"exemplu.ro"}'
```

> Pagina **API și tokenuri** din panou are documentația completă a rutelor și un generator de tokenuri cu alegerea zonelor.

---

## 9. Actualizări

Din modulul **Actualizări**: urci pachetul noii versiuni (`netmanager-hosting-<versiune>.tar.gz`), poți completa și suma SHA-256 publicată lângă el, iar panoul îl verifică și îl aplică prin `systemd`. Înainte de aplicare face singur o **copie de siguranță** (codul, baza de date și configurația), iar **dacă instalarea cade, pune la loc versiunea de dinainte**. Pagina arată jurnalul până la „✓ actualizat la <versiune>”.

**Verificarea pachetului înainte de a-l urca.** Fiecare Release are lângă arhivă un fișier `.sha256`. Compară-le:

```bash
sha256sum netmanager-hosting-<versiune>.tar.gz
cat netmanager-hosting-<versiune>.tar.gz.sha256
```

Cele două sume trebuie să fie identice. Linkul care duce mereu la ultima versiune este `https://github.com/stochianmircea/general-securiti-klm-ai-noc/releases/latest/download/netmanager-hosting.tar.gz`.

**Copiile de dinaintea actualizărilor** rămân pe disc până le ștergi din pagină (cea mai nouă nu poate fi ștearsă). Detalii despre retenție și revenire: [secțiunea 15](#15-arhitectura-de-hosting-livrare-și-retenție).

---

## 10. Backup și recuperare după dezastru

- **Backup** — copii pe cont și pe server, cu **rotație** (ex. 7 zilnice + 4 săptămânale). Destinații: local, server/NAS prin **SFTP** (criptat), sau **cloud S3** compatibil (criptat). Programare automată.
- **Recuperare după dezastru** — verifică periodic că backup-urile se pot citi (cu cheia de recuperare confirmată) și, la nevoie, restaurează complet platforma pe un **server nou**.

---

## 11. Licențiere

Panoul rulează **14 zile de probă** de la instalare. Pentru licența pe viață:

1. În panou, la **Licență**, apeși „Cerere de licență" — formularul e **precompletat** din Profilul firmei (nume, CUI, adresă, e-mail), plus acordul **GDPR**.
2. Cererea ajunge la furnizor (NetManager), care generează **factura**; în panou vezi factura, suma și **IBAN-ul** de plată.
3. La confirmarea plății, licența se **trimite singură** — nu copiezi nicio cheie. Panoul trece automat în stare licențiată.

Dacă licența lipsește după probă, panoul intră în **mod restrâns** (răspuns `402`), dar **nu oprește site-urile găzduite**.

---

## 12. Depanare

| Simptom | Cauză probabilă / soluție |
|---|---|
| Instalarea se oprește cu `OS`/`arch`/`python` FAIL | Sistemul nu e Ubuntu 22.04/24.04/26.04 x86_64 cu Python 3.10–3.14. Folosește o mașină conformă ([secțiunea 3](#3-cerințe-de-sistem)). |
| `preflight`: port ocupat | Alt serviciu folosește `8443` (sau alt port). Alege alt port cu `--panel-port`, sau eliberează-l. |
| Serviciile „nu pornesc" în container | Containerul are nevoie de `systemd` (PID 1). Scriptul Proxmox pornește containerul cu `nesting`+`keyctl`; dacă instalezi manual, asigură-te că rulează `systemd`. |
| Browserul avertizează la certificat | Normal la început (auto-semnat). Compară amprenta SHA-256; apoi emite Let's Encrypt din **Certificate SSL**. |
| Nu pot intra — am pierdut 2FA | Din consola serverului: `nmh-admin reset-2fa <utilizator>`. |
| Am uitat parola de admin | `nmh-admin reset-password <utilizator>` (parola se tastează; cere schimbarea la următoarea autentificare). |
| Containerul „nu are internet/DNS" | Verifică `BRIDGE`, `IP`/`GATEWAY` și `NAMESERVER` din scriptul Proxmox. |
| Scriptul Proxmox: template lipsă | Îl descarcă singur; dacă nu-l găsește, verifică numele cu `TEMPLATE=…` și storage-ul cu `TEMPLATE_STORAGE=…`. |
| `install.sh` a picat la un pas | E idempotent — rulează-l din nou, reia de la pasul căzut. Jurnal: `/var/log/netmanager-hosting/install.log`. |
| Token API refuzat cu `403 token_critical` | Operația e critică (root/ștergere/instalare) — nu merge prin token, trebuie făcută din panou cu reconfirmarea parolei. |

**Jurnale utile** (pe server):

```
/var/log/netmanager-hosting/install.log      # instalarea
/var/log/netmanager-hosting/daemon.log        # daemonul privilegiat
/var/log/netmanager-hosting/panel/audit.log   # audit (lanț SHA-256)
/var/log/netmanager-hosting/panel/auth.log    # autentificări
```

---

## 13. Securitate

- **Privilegii separate** — interfața web nu rulează niciodată ca `root`; doar daemonul privilegiat o face, și acceptă doar acțiuni dintr-o listă albă.
- **2FA obligatoriu** pentru administratori (TOTP).
- **Jurnal de audit imutabil** — lanț SHA-256, orice acțiune e înregistrată.
- **Fără parole implicite** — primul administrator se creează manual, parola se tastează.
- **fail2ban** pe SSH, panou, e-mail și webmail.
- **UFW** cu anti-blocare (nu te scoate singur afară).
- **Operații critice** cer reconfirmarea parolei și nu sunt accesibile prin token.
- **Terminalul root** e oprit implicit; fiecare sesiune cere parolă + 2FA și e înregistrată.
- **Tokenuri API** stocate doar ca SHA-256, cu drepturi pe zone, IP-uri permise și expirare.

---

## 14. NIS2: ce oferă panoul și ce rămâne organizațional

Directiva (UE) 2022/2555 (NIS2) cere entităților vizate (spitale, instituții publice, companii din sectoare esențiale și importante) **măsuri de gestionare a riscurilor de securitate cibernetică** (art. 21 alin. 2, literele a–j). NetManager Hosting acoperă partea **tehnică** a infrastructurii de găzduire și produce **probe** pentru ea. **Conformitatea rămâne a entității**: politici, responsabilitatea conducerii, instruire, proceduri de incident și raportare către autoritate nu se obțin prin instalarea unui produs.

| Măsură NIS2 | Ce oferă panoul (măsurat) |
|---|---|
| Analiza riscurilor și securitatea sistemelor | Inventar de conturi, site-uri, domenii și certificate; audit tehnic al domeniilor; model de registru de riscuri |
| Gestionarea incidentelor | Jurnal de audit cu lanț SHA-256, jurnale de autentificare, fail2ban, veghe la 5 minute cu alarme pe e-mail și ntfy |
| Continuitatea (backup, recuperare) | Backup pe cont și pe server cu rotație, destinații criptate, verificarea copiilor, restaurare pe server nou |
| Lanțul de aprovizionare | Pachete verificate prin SHA-256, aplicații cu sumă de la producător, fără telemetrie |
| Mentenanță și vulnerabilități | Actualizări cu copie și revenire, actualizarea aplicațiilor dintr-un clic, „Repară permisiunile”, teste înainte de fiecare publicare |
| Criptografie | HTTPS cu Let's Encrypt și reînnoire automată, backup criptat, parole Argon2id |
| Controlul accesului | Roluri și perimetre, conturi izolate, SFTP în chroot, tokenuri API cu zone, 2FA obligatoriu pentru administratori |

**Ce NU acoperă panoul:** politicile scrise, instruirea personalului, procedura de incident și notificarea către autoritate, evaluarea furnizorilor, securitatea fizică, rețeaua internă a entității (stații, echipamente medicale sau industriale), responsabilitatea conducerii. Un raport tehnic fără constatări nu înseamnă „în siguranță”.

**Din 1.34.0 — Igienă și audit (numai citire):** modulul **Optimizare, Curățare și Audit Securitate (NIS2)** are acum prima etapă: pagina „Igienă și audit” (numai administrator) sau comanda `nmh-admin hygiene-scan` fac un inventar al resturilor (versiuni și arhive vechi, copii, sesiuni PHP vechi, jurnale) și un audit de securitate (drepturi, legături simbolice, PHP în încărcări, fișiere de depanare expuse, protecția pool-ului PHP, HTTPS), cu raport JSON / Markdown, plan de acțiune și corespondența literelor (a)–(j). Scanarea nu modifică nimic. **Din 1.35.0** unele pași ai planului se pot aplica din pagină, în doi timpi (previzualizare, apoi parola) și **numai prin carantină**: elementele se mută, nu se șterg, se pot restaura, iar ștergerea definitivă e o acțiune separată, cu confirmare scrisă. **Nu sunt în pachet:** comprimarea jurnalelor și regula `logrotate`.

Corespondența completă, litera cu litera, cu limitele ei, este în [docs/NIS2_RISK_AUDIT.md](https://github.com/stochianmircea/general-securiti-klm-ai-noc/blob/main/docs/NIS2_RISK_AUDIT.md).

---

## 15. Arhitectura de hosting, livrare și retenție

- **Contul pe disc:** acasa `/srv/hosting/<cont>` este `root:<cont>` **0751** (cerința SFTP chroot) și nu se schimbă niciodată către cont; `public_html` este `<cont>:www-data` 0750; `logs` 0750, `tmp` 0700, `backups` 0700. O rădăcină de cont curată conține numai `backups`, `logs`, `public_html`, `tmp`.
- **Actualizarea aplicațiilor** lucrează cu `public_html.nou` / `.vechi` în acasa contului; fiindcă acasa e a lui `root`, aceste puține operații le face daemonul privilegiat, iar tot ce e în interiorul contului rămâne la lucrătorul care rulează ca cont. Rezultat: fără `PermissionError`, SFTP-ul neatins.
- **„Repară permisiunile”** (scutul de pe site): proprietar `<cont>:<cont>`, directoare 755, fișiere 644, fișierele cu parole 600, rădăcina web 750 `<cont>:www-data`; nu urmează legături simbolice și nu atinge acasa.
- **Livrarea unei versiuni:** teste → depozit privat → pachet public curat (domeniile proprii înlocuite cu exemple neutre, scanare de secrete) → Release GitHub cu arhiva, fișierul `.sha256` și scriptul de instalare → încărcare în pagina Actualizări. După publicare se verifică: instalarea, fiecare site găzduit, rădăcinile conturilor și jurnalul de audit.
- **Retenție:** ultimele 5 pachete urcate se păstrează automat; copiile de dinaintea actualizărilor se șterg din pagină; backup-urile au rotație configurabilă. **Sesiunile PHP din `tmp`-ul contului nu se curăță singure**: din 1.34.0 raportul de igienă arată câte sunt vechi, iar din 1.35.0 curățarea se face din pagină, prin carantină cu revenire.

Descrierea completă: [docs/CPANEL_ARCHITECTURE_1.33.2.md](https://github.com/stochianmircea/general-securiti-klm-ai-noc/blob/main/docs/CPANEL_ARCHITECTURE_1.33.2.md).

---

*NetManager Hosting Enterprise Pro © Stochian IT Service. Manual pentru versiunea 1.35.4.*
