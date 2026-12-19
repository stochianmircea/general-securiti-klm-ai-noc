# NetManager Hosting — arhitectura de hosting, actualizare și livrare (valabil de la 1.33.2)

Acest document descrie **cum e făcut și cum se operează** panoul de hosting: aranjarea conturilor pe disc, de ce și cum a fost reparată actualizarea aplicațiilor din `public_html`, butonul „Repară permisiunile”, drumul unei versiuni de la scriere până pe server, verificările de după publicare, retenția copiilor, arhivarea și revenirea. Exemplele folosesc nume neutre (`cont1`, `exemplu.ro`, `cp.exemplu.ro`).

Ce e **măsurat** (rulat, cu rezultat) este spus ca atare; ce e **dedus** din cod sau din configurație este marcat „dedus”.

---

## 1. Componente și granițe de încredere

```
browser ──HTTPS 8443──▶ nginx ──socket Unix──▶ backend FastAPI (utilizator nmhosting, FĂRĂ rețea)
                                                     │ o linie JSON pe socket Unix, SO_PEERCRED
                                                     ▼
                                      daemon privilegiat (root, listă albă de acțiuni, fără shell)
                                                     │ pentru lucrul DIN INTERIORUL contului
                                                     ▼
                                      lucrător (appworker.py) care rulează CA UTILIZATORUL CONTULUI
```

- **Backend:** validează sesiunea, CSRF, rolul (administrator / revânzător / client) și perimetrul. Nu are rețea și nu e `root`.
- **Daemon:** singurul proces `root`. Primește numai acțiuni dintr-o listă albă (`protocol.py`, modele Pydantic stricte); nu execută shell arbitrar. Numele de utilizator și directorul web vin **din baza panoului**, niciodată din cerere.
- **Lucrătorul contului:** codul care umblă în fișierele unui cont (descărcare, desfacere, copiere, ștergere) rulează ca acel cont, cu `umask 022`. Un cont nu poate afecta alt cont.

## 2. Aranjarea unui cont pe disc

| Cale | Proprietar și drepturi | De ce |
|---|---|---|
| `/srv/hosting/cont1` (acasa) | `root:cont1` **0751** | Cerința SFTP chroot: directorul-rădăcină al chroot-ului trebuie să fie al lui `root` și să nu fie scriibil de cont. **Nu se schimbă niciodată către cont.** |
| `/srv/hosting/cont1/public_html` | `cont1:www-data` **0750** | Bariera dintre conturi: nginx citește prin grupul `www-data`, alte conturi nu pot citi. |
| `/srv/hosting/cont1/logs` | `cont1:cont1` 0750 | Jurnalele domeniilor contului. |
| `/srv/hosting/cont1/tmp` | `cont1:cont1` 0700 | Încărcări temporare PHP și sesiuni PHP (`upload_tmp_dir`, `session.save_path`, `sys_temp_dir` pointează aici). |
| `/srv/hosting/cont1/backups` | `cont1:cont1` 0700 | Exporturile de baze de date ale contului. |

Fiecare cont are propriul utilizator de sistem și propriul pool PHP-FPM, cu `open_basedir` pe propria acasă și cu funcțiile de execuție dezactivate (`exec`, `shell_exec`, `system`, `proc_open`, `popen`, …).

**Rădăcina contului curat conține numai:** `backups`, `logs`, `public_html`, `tmp`. Orice altceva apărut acolo (de pildă `public_html.nou`, `public_html.vechi`) este rest al unei actualizări întrerupte sau fișier pus de mână.

## 3. Actualizarea aplicațiilor din `public_html` — cauza și reparația (1.33.2)

### 3.1. Simptomul (măsurat)

La actualizarea unui WordPress de la 7.1.5 la 7.2, panoul a arătat:

```
PermissionError: [Errno 13] Permission denied: 'public_html.nou'
```

### 3.2. Cauza (măsurată pe serverul real, apoi reprodusă în teste cu utilizatori Linux reali)

Nu era o permisiune greșită pe fișierele aplicației. Actualizarea cu arhivă lucrează cu directoare-surori ale lui `public_html` — `public_html.nou` (conținutul nou), `public_html.vechi` (cel de dinainte, pentru revenire), `public_html.stricat` — iar acestea trebuie create **în acasa contului**. Acasa e `root:cont1` 0751 (secțiunea 2), deci **contul nu poate crea, redenumi sau șterge nimic direct în ea**.

Un `chown cont1` pe acasă ar fi făcut eroarea să dispară și ar fi stricat SFTP-ul (chroot-ul refuză un director-rădăcină care nu e al lui `root`). De aceea s-a ales altă reparație.

### 3.3. Reparația

Puținele operații **pe elemente de sus din acasă** sunt făcute acum de **daemon** (root), pe nume validate, cu descriptori de fișier și fără urmarea legăturilor simbolice (`apps.py`, funcțiile `_home_*`):

| Operație cerută de actualizare | Cine o face acum |
|---|---|
| creare `public_html.nou` (și alte directoare de sus) | daemon: `mkdir` cu proprietar `cont1:www-data`, 0750 |
| creare `backups` | daemon: `mkdir` 0700, proprietar cont |
| schimbarea `public_html` ↔ `public_html.nou` (două redenumiri) | daemon; dacă a doua redenumire cade, **prima se pune la loc** |
| scoaterea `*.vechi` / `*.stricat` | lucrătorul golește conținutul (ca cont), daemonul scoate directorul gol de sus |
| tot ce e **în interiorul** directoarelor contului | rămâne la lucrătorul care rulează ca cont |

Nu se atinge: `public_html`, `logs`, `tmp` nu pot fi scoase prin această cale; acasa rămâne `root:cont1` 0751.

### 3.4. Verificarea

`tests/test_1332.py` (31 de teste, cu utilizatori Linux reali și acasa deținută de `root`): reparare pe un director stricat în toate felurile, idempotență, legături simbolice / dure / fișiere speciale / alt sistem de fișiere, limitele de adâncime, schimbarea și întoarcerea arborilor pe un cont real, rutele (roluri, perimetru, jurnal). Defecte puse intenționat în cod (mutații de control): 11 din 11 prinse.

Pe server (măsurat după instalare): patru instalări WordPress au trecut de la 7.1.5 la versiunea nouă, fără eroare, cu butonul „Revino la copie” disponibil.

## 4. Butonul „Repară permisiunile pe site”

Pe fiecare site cu director web (PHP sau static) administratorul și revânzătorul (în perimetrul lor) văd pictograma scut. Fereastra de confirmare enumeră regulile; rezultatul (câte directoare și fișiere, câte schimbate) apare în fereastră și în jurnalul de audit (`sites.repair_perms`).

| Element | Regula aplicată |
|---|---|
| Proprietar | `cont1:cont1` pe tot arborele directorului web |
| Directoare | 0755 |
| Fișiere | 0644 (dispar setuid / setgid) |
| Fișiere cu parole (`wp-config.php`, `configuration.php`, `.env*`, `*.key`, `*.pem`, `*.p12`, `*.pfx`) | **0600** — 0644 le-ar face citibile de nginx |
| Rădăcina web (`public_html`) | `cont1:www-data` **0750**, nu 0755 |
| Acasa contului | **nu se atinge** |

**Ce NU face, intenționat:** nu urmează legături simbolice; sare peste fișiere cu legături dure (`nlink > 1`), fișiere speciale și alte sisteme de fișiere; nu lucrează pe conturi care nu au fost create de panou; are limite (adâncime 40, 3.000.000 de intrări, 600 de secunde) și raportează dacă s-a oprit din cauza lor.

**Cum e făcut sigur:** mersul se face cu descriptori deschiși cu `O_NOFOLLOW`; înainte de orice schimbare se verifică din nou, pe descriptor, că intrarea e cea așteptată (inode), iar schimbarea se face cu `fchown` / `fchmod` pe descriptor. Un cont care ar muta un director sau ar pune o legătură simbolică în timpul lucrului nu poate duce schimbarea în afara arborelui.

**Cerere vs. execuție:** ruta `POST /sites/{id}/repair-permissions` ia numele contului și directorul web **din baza panoului**; cererea nu poate numi o altă cale. Răspunsul `422 no_docroot` apare la site-urile fără director web (redirecționare, reverse proxy); `409 suspended` la conturi suspendate.

## 5. Drumul unei versiuni (livrare)

```
scriere + teste ─▶ depozit privat ─▶ pachet public curat ─▶ GitHub Release ─▶ pagina Actualizări a panoului
```

1. **Scriere și teste.** Codul se scrie și se testează pe stația de lucru; o modificare pleacă ca fișier-petic (`git format-patch`), cu suma SHA-256 comunicată separat.
2. **Aplicare pe stația de build.** Se verifică suma petecului și că arborele git e curat; `git apply --check`, apoi `git am`; `make test` pe testele atinse.
3. **`make release`.** Rulează suita completă (singurele eșecuri acceptate sunt cele din lista scrisă a eșecurilor cunoscute, fiecare cu motivul ei; orice altceva oprește publicarea), reconstruiește interfața (`frontend/dist` e urmărită de git și trebuie să fie cea de acum), face commit și push în depozitul privat, construiește **pachetul public**, creează Release-ul pe GitHub și actualizează manualul public.
4. **Pachetul public** (`scripts/export-public.sh`): se pornește numai din fișierele urmărite de git (`git archive`, fără istoric); se scot testele, notele interne, `CLAUDE.md`, comenzile de publicare; domeniile și adresele proprii se înlocuiesc cu exemple neutre; apoi **scanare de secrete** pe pachetul rezultat — dacă găsește ceva, arhiva nu se scrie și procesul se oprește. Se scriu `MANIFEST.json` și `SHA256SUMS` în pachet.
5. **Release-ul** conține `netmanager-hosting-X.Y.Z.tar.gz`, `…tar.gz.sha256`, `install-cpanel.sh` și o copie fără versiune în nume, `netmanager-hosting.tar.gz`, ca linkul static `https://github.com/<cont>/<depozit>/releases/latest/download/…` să meargă pentru orice versiune.
6. **Verificare înainte de instalare** (citire): suma arhivei coincide cu fișierul `.sha256`; `VERSION` din arhivă e cel așteptat; fișierele noi sunt în arhivă, iar testele nu (`tests/` nu pleacă public).
7. **Instalarea pe server:** arhiva se urcă din browser în pagina **Actualizări** a panoului (câmp opțional pentru suma SHA-256). Nu se scrie nimic în linia de comandă pe serverul de producție.

### 5.1. Ce face panoul la instalare

`update.sh` (lansat prin `systemd-run`): verifică `SHA256SUMS` din pachet; cere cel puțin 1 GB liber pe `/opt`; face **copia de siguranță** `update-<data>-<ora>` în `/var/backups/netmanager-hosting/` (codul, baza SQLite copiată coerent, configurația, rădăcină 0700); rulează instalatorul idempotent, cu migrațiile; rulează verificarea finală. **Dacă oricare pas cade, pune la loc codul și baza de dinainte** și repornește serviciile. Pagina arată jurnalul până la „✓ actualizat la X.Y.Z”.

### 5.2. Verificările de după publicare (se rulează după fiecare versiune care atinge hostingul)

| Verificare | Ce înseamnă „trecut” | Natura dovezii |
|---|---|---|
| Instalare | pagina Actualizări arată „✓ actualizat la X.Y.Z”; verificarea finală toate ✓ | măsurat (jurnalul paginii) |
| Site-urile | **fiecare** site găzduit se încarcă fără eroare (cod 200 / redirect normal, fără pagină de eroare PHP) | măsurat de om / de ping extern |
| Rădăcina conturilor | fiecare cont conține **numai** `backups`, `logs`, `public_html`, `tmp` — niciun `*.nou`, `*.vechi`, `*.stricat` rămas | măsurat (listare, numai citire) |
| Aplicații | o actualizare de test a unei aplicații trece, cu „Revino la copie” disponibil | măsurat |
| Jurnal de audit | lanțul SHA-256 al jurnalului se verifică fără întrerupere | măsurat de panou |
| Notificări | veghea de 5 minute n-a ridicat o alarmă nouă după actualizare | măsurat |

Verificarea „rădăcina conturilor” este exact cea care ar fi prins resturile unei actualizări de aplicație întrerupte; ea rămâne în lista de după publicare.

## 6. Retenția copiilor și a resturilor

| Ce | Politica actuală | Natura |
|---|---|---|
| Copiile `update-<data>` (cod + bază + configurație de dinaintea fiecărei actualizări) | **nu se șterg singure**; pagina Actualizări permite ștergerea uneia sau a tuturor în afara ultimelor N; cea mai nouă nu poate fi ștearsă (e pentru revenirea la versiunea de dinainte) | măsurat în cod |
| Pachetele urcate în pagina Actualizări (`updates/<id>/`, cu jurnalul instalării) | se păstrează automat **ultimele 5**, la fiecare încărcare; un pachet în curs de instalare nu se șterge | măsurat în cod |
| Backup-urile zilnice pe cont / pe server | rotație configurabilă (de pildă 7 zilnice + 4 săptămânale), destinații criptate (local, SFTP, S3) | măsurat în cod și teste |
| Arhivele conturilor șterse (`accounts/`) | rămân până le scoate administratorul | măsurat în cod |
| **Sesiunile PHP din `cont1/tmp`** | **nu sunt curățate de nimeni.** Panoul pune `session.save_path` pe `tmp` al contului, iar curățarea de sistem a sesiunilor PHP acoperă numai calea implicită PHP | măsurat: 3594 de fișiere `sess_*` de câte 103 octeți pe un cont; cauza e dedusă din configurație |
| Jurnalele domeniilor (`cont1/logs`) | fără politică automată de rotație sau compresie | dedus din cod |
| Fișiere ajutătoare lăsate la rădăcina contului sau a directorului de lucru al administratorului (arhive vechi, copii `*-before-*`, `check.php`, `index.php` orfan) | fără politică; se curăță de mână | măsurat (listare) |

Ultimele trei rânduri sunt motivul modulului de **igienă și audit** (secțiunea 8): din 1.34.0 inventarul și auditul se fac numai în citire, iar din 1.35.0 curățarea se face prin carantină cu revenire; nimic nu se șterge direct.

## 7. Arhivare și revenire

- **Revenirea unei actualizări de panou:** automată dacă instalarea cade (secțiunea 5.1); copia `update-<data>` rămâne pe disc. O revenire **voită**, după o instalare reușită, nu are buton în pagină (măsurat: nu există rută pentru ea); copia conține tot ce trebuie (codul, baza, configurația), iar punerea ei la loc se face de către administratorul de sistem, în aceiași pași pe care îi face singur `update.sh` la un eșec: oprirea backendului, restaurarea codului și a bazei, repornirea serviciilor. Un buton de revenire este o îmbunătățire posibilă, nu o funcție existentă.
- **Revenirea unei actualizări de aplicație** (WordPress etc.): panoul face copie înainte; dacă ceva cade, revine singur; butonul „Revino la copie” rămâne disponibil după actualizare.
- **Revenirea permisiunilor:** „Repară permisiunile” nu își face copie, fiindcă regulile sunt cunoscute și idempotente; rezultatul se vede în audit. Dacă un site avea intenționat alte drepturi (de pildă un director scriibil pentru o aplicație), după reparare se reface setarea respectivă din manager de fișiere.
- **Backup-ul și recuperarea după dezastru:** copiile se pot verifica periodic (cu cheia de recuperare confirmată) și restaura complet pe un server nou.

## 8. Igienă și audit: citirea (1.34.0) și aplicarea cu carantină (1.35.0)

Modulul **Optimizare, Curățare și Audit Securitate (NIS2)**, în două etape:

1. **Citire (dry-run) — în pachetul 1.34.0.** Pagina „Igienă și audit” (numai administrator) și comanda `nmh-admin hygiene-scan` cer daemonului o scanare **numai în citire** (acțiunea `hygiene.scan`, fără cale în parametri): inventar al versiunilor și arhivelor vechi, al resturilor, al sesiunilor și jurnalelor, plus audit de securitate (drepturi, legături simbolice, fișiere suspecte, expunere) cu raport JSON / Markdown, plan de acțiune ca propuneri și corespondență NIS2. Garanții: scanarea nu scrie, nu mută și nu șterge nimic (testat cu un instantaneu al arborelui înainte și după), nu urmează legături simbolice, nu trece în alt sistem de fișiere, are limite de adâncime, de număr de elemente și de timp, iar ce nu s-a citit complet e marcat „incomplet”, nu „curat”; identificatorii sesiunilor nu intră în raport.
2. **Aplicare — în pachetul 1.35.0.** Numai pe baza unui plan, în două timpi: previzualizare (nu schimbă nimic; fișier 0600 cu SHA-256, 15 minute, o singură folosință), apoi, cu parola reconfirmată, **mutarea în carantină** (`rename` pe același disc, **manifest 0400 cu sume SHA-256 scris înainte**, reverificarea fiecărui element) și revenire din carantină fără suprascriere; ștergerea definitivă e o operație separată, cu confirmare scrisă. Cererea nu poartă nicio cale: daemonul reconstruiește candidații din cont, tip și identificatori. Acțiunile sunt în `actions/quarantine.py`, separat de `actions/hygiene.py`, care rămâne numai citire. Jurnalul de audit e înlănțuit cu SHA-256 (nu semnat asimetric). Nu sunt în pachet: comprimarea jurnalelor și `logrotate`.

Tipurile de resturi care nu au pas executabil (de pildă copiile de actualizare ale panoului, jurnalele) se curăță în continuare de mână; raportul arată ce și cât.

## 9. Conformitate

Corespondența dintre măsurile tehnice ale panoului și cerințele NIS2 (Directiva (UE) 2022/2555, art. 21 alin. 2), cu limitele ei, este în [NIS2_RISK_AUDIT.md](NIS2_RISK_AUDIT.md). Pe scurt: panoul oferă măsuri **tehnice** măsurate; conformitatea unei entități rămâne una **organizatorică** și nu se obține prin instalarea unui produs.

## 10. Verificări rapide, numai citire

Pe serverul panoului, ca administrator de sistem:

```bash
# versiunea instalată
cat /opt/netmanager-hosting/VERSION

# ce conține rădăcina unui cont (trebuie: backups logs public_html tmp)
ls -la /srv/hosting/cont1

# proprietarul și drepturile acasei și ale rădăcinii web
stat -c '%U:%G %a %n' /srv/hosting/cont1 /srv/hosting/cont1/public_html

# câte sesiuni PHP s-au strâns într-un cont
find /srv/hosting/cont1/tmp -maxdepth 1 -name 'sess_*' | wc -l

# copiile de dinaintea actualizărilor
ls -1 /var/backups/netmanager-hosting | sort
```
