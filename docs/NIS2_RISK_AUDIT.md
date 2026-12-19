# NetManager Hosting — analiza de risc NIS2 și corespondența cu măsurile panoului

Versiunea documentului: valabil pentru NetManager Hosting **1.35.2**. Stare: **măsurat** înseamnă rulat și verificat cu rezultat; **dedus** înseamnă tras din cod sau din configurație, fără rulare pe un server real; **planificat** înseamnă că nu există încă în pachet.

## 1. Poziționare

NetManager Hosting se folosește la **analize de risc NIS2** pentru infrastructura de găzduire și face parte dintr-o ofertă de soluții complete pentru conformarea NIS2: **evaluare inițială → analiză de risc → implementare, securizare (hardening) → mentenanță**.

> Protejăm infrastructura IT a spitalelor, instituțiilor publice și companiilor prin măsuri adaptate riscurilor operaționale — de la identificarea vulnerabilităților până la operarea infrastructurii în condiții de securitate.

Fluxul, în patru pași:

| Pas | Ce se face | Ce produce |
|---|---|---|
| 1. Evaluare inițială | Inventarul serviciilor, al conturilor și al datelor găzduite; stabilirea perimetrului; verificarea aplicabilității NIS2 pentru entitate | Perimetru și inventar scrise |
| 2. Analiză de risc | Identificarea amenințărilor și a vulnerabilităților, estimarea probabilității și a impactului, alegerea tratamentului | Registrul de riscuri (secțiunea 3) |
| 3. Implementare și securizare | Aplicarea măsurilor tehnice (secțiunea 4), configurare, curățarea resturilor, verificări | Configurație măsurată, raport de verificare |
| 4. Mentenanță | Actualizări cu copie și revenire, backup verificat, veghe, reevaluarea riscurilor la schimbări | Jurnale, rapoarte periodice |

## 2. Ce este și ce nu este acest document

- Este o **corespondență tehnică** între ce face panoul (verificat) și măsurile din Directiva (UE) 2022/2555 (NIS2), art. 21 alin. (2), literele (a)–(j).
- **Nu** este opinie juridică și **nu** atestă conformitatea. Conformitatea NIS2 aparține **entității** (politici, responsabilitatea conducerii, proceduri, instruire, raportare către autoritate) și nu se obține prin instalarea unui produs. Panoul oferă **măsuri tehnice** și **probe** pentru ele.
- Transpunerea națională, încadrarea entității (esențială sau importantă) și autoritatea competentă se stabilesc cu consilierul juridic al entității; documentul nu le citează.

## 3. Metoda de analiză de risc (model de registru)

Pentru fiecare risc se notează: activul, amenințarea, vulnerabilitatea, probabilitatea (1–5), impactul (1–5), scorul (probabilitate × impact), controlul existent, riscul rezidual și tratamentul (reducere, transfer, acceptare, evitare), cu responsabil și termen.

Model, cu exemple neutre:

| # | Activ | Amenințare / vulnerabilitate | P | I | Scor | Control existent | Tratament |
|---|---|---|---|---|---|---|---|
| R1 | Directorul web al unui cont | Drepturi prea largi (de pildă scriere pentru oricine) permit modificarea codului | 3 | 4 | 12 | Drepturi 0755 / 0644; fișierele cu parole 0600; reparare pe site | Reducere: reparare periodică, audit |
| R2 | Date ale unui cont | Citirea de către alt cont găzduit | 2 | 5 | 10 | Utilizator de sistem și pool PHP separate; `open_basedir`; rădăcina web 0750 `cont:www-data` | Reducere: verificare periodică a drepturilor |
| R3 | Panoul de administrare | Preluarea unui cont de administrator | 2 | 5 | 10 | 2FA obligatoriu (TOTP), limitare de ritm la autentificare, fail2ban, operații critice cu reconfirmarea parolei | Reducere: revizuirea conturilor |
| R4 | Aplicațiile instalate (CMS) | Versiune veche cu vulnerabilități cunoscute | 4 | 4 | 16 | Actualizare dintr-un clic cu copie înainte și revenire automată | Reducere: actualizare la termen |
| R5 | Datele clienților | Pierdere prin defecțiune sau ștergere | 2 | 5 | 10 | Backup cu rotație, destinații criptate, verificarea copiilor, recuperare pe server nou | Reducere: test de restaurare periodic |
| R6 | Panoul | Actualizare eșuată | 3 | 3 | 9 | Copie de siguranță înainte; revenire automată; verificare SHA-256 a pachetului | Reducere |
| R7 | Mediul de lucru | Resturi neurmărite (sesiuni, arhive vechi, copii) cresc suprafața de atac și consumă disc | 4 | 2 | 8 | Parțial: ștergere manuală din pagina Actualizări | Reducere: inventar în citire din 1.34.0; curățare cu carantină și revenire din 1.35.0 (măsurată în laborator și pe un server de producție) |

Valorile P și I din model sunt **ilustrative**; în fiecare analiză reală ele se stabilesc cu entitatea.

## 4. Corespondența cu art. 21 alin. (2) NIS2

Starea se referă la **funcționalitatea panoului**, nu la entitate.

| Lit. | Măsura NIS2 (rezumat) | Ce oferă panoul (1.34.0) | Ce rămâne în afara panoului | Stare |
|---|---|---|---|---|
| (a) | Politici privind analiza riscurilor și securitatea sistemelor informatice | Model de registru (secțiunea 3); inventar de conturi, site-uri, domenii, certificate; audit tehnic SEO / TLS al domeniilor; raport de igienă și audit în citire (1.34.0), cu corespondența literelor; excepții documentate (1.35.0) | Politicile scrise, aprobarea de către conducere, evaluarea riscului la nivelul întregii entități | Parțial; modul de audit planificat |
| (b) | Gestionarea incidentelor | Jurnal de audit cu lanț SHA-256 (nu poate fi modificat fără a rupe lanțul), jurnale de autentificare, fail2ban, veghe la 5 minute cu alarmă pe e-mail și ntfy, propuneri ARIA aprobate explicit de om | Procedura de incident, rolurile, **notificarea către autoritate** (termenele din art. 23: avertizare timpurie, notificare, raport final — de verificat în textul aplicabil), analiza după incident | Parțial |
| (c) | Continuitatea activității: backup, recuperare după dezastru, gestionarea crizelor | Backup pe cont și pe server cu rotație; destinații criptate (local, SFTP, S3); verificarea periodică a copiilor; restaurare completă pe server nou | Planul de continuitate al entității, testele de exercițiu, gestionarea crizei | Oferit |
| (d) | Securitatea lanțului de aprovizionare | Pachetele panoului se verifică prin SHA-256; aplicațiile se descarcă de la producător cu suma publicată de el sau, în lipsă, cu HTTPS și amprentă păstrată și comparată la fiecare descărcare; fără telemetrie; pachetul public e scanat de secrete înainte de publicare | Evaluarea furnizorilor și contractele cu aceștia | Oferit (partea tehnică) |
| (e) | Securitate în achiziție, dezvoltare și mentenanță, inclusiv tratarea vulnerabilităților | Actualizare cu copie și revenire; actualizarea aplicațiilor și a modulelor WordPress dintr-un clic; versiuni PHP pe cont; suită de teste rulată înainte de fiecare publicare, cu eșecurile acceptate scrise și motivate; „Repară permisiunile”; arhitectură cu privilegii separate | Politica de dezvăluire a vulnerabilităților a entității; evaluarea codului terților | Oferit (partea tehnică) |
| (f) | Evaluarea eficacității măsurilor | Verificare finală la instalare (selftest); raport de teste; verificările de după publicare (arhitectura, secțiunea 5.2); raportul de igienă și audit (1.34.0), repetabil și exportabil | Programul de audit intern, indicatori, revizuirea de către conducere | Parțial |
| (g) | Igiena cibernetică de bază și instruirea | Fără parole implicite; 2FA; terminalul `root` oprit implicit; drepturi reparabile dintr-un clic; inventarul resturilor (1.34.0); curățarea lor prin carantină cu revenire (1.35.0) | **Instruirea personalului** și programul ei | Parțial |
| (h) | Criptografie și, după caz, criptare | HTTPS pe panou și pe site-uri (Let's Encrypt cu reînnoire automată); backup criptat spre destinații externe; parole cu Argon2id; secrete criptate în baza panoului; tokenuri API păstrate numai ca SHA-256 | Politica de criptografie și gestionarea cheilor la nivelul entității | Oferit (partea tehnică) |
| (i) | Securitatea resurselor umane, controlul accesului, gestionarea activelor | Roluri (administrator, revânzător, client) și perimetre; conturi izolate; SFTP în chroot; tokenuri API cu zone, IP-uri permise și expirare; inventar de active hosting | Procedurile de angajare / plecare, revizuirea periodică a drepturilor | Parțial |
| (j) | Autentificare multifactor, comunicații securizate, comunicații de urgență | 2FA obligatoriu pentru administratori; HTTPS; alarme pe e-mail și ntfy | Canalele de urgență ale entității; MFA pe sistemele din afara panoului | Parțial |

## 5. Constatări măsurate (server real, date anonimizate)

| Constatare | Natura | Efect | Tratament |
|---|---|---|---|
| Actualizarea unui WordPress eșua cu `PermissionError` pe `public_html.nou` | măsurat; cauza: acasa contului e `root:cont` 0751 (cerință SFTP chroot) | Aplicații neactualizate, adică risc R4 crescut | Corectat în 1.33.2: operațiile pe elemente de sus din acasă le face daemonul ([arhitectura](CPANEL_ARCHITECTURE_1.33.2.md), secțiunea 3) |
| Un cont a strâns 3594 de fișiere `sess_*` în `tmp`, vechi de peste o săptămână | măsurat (listare); cauza dedusă: nicio curățare pe calea `tmp` a contului | Consum de disc și suprafață inutilă; nu e o vulnerabilitate în sine | Inventar cu termen de păstrare din 1.34.0 (se vede câte sesiuni sunt vechi); curățarea, cu carantină, planificată (1.35.0); până atunci, manual |
| Directorul personal al administratorului de sistem conținea arhive de versiuni vechi, copii `*-before-*`, copii de zonă, `check.php`, `index.php` | măsurat (listare) | Suprafață de atac și dezordine; fișierele de diagnostic lăsate la vedere sunt o expunere clasică | Inventar din 1.34.0 (numai citire; fișierele de diagnostic se propun „de verificat de om”); carantina, planificată (1.35.0) |
| Prima scanare de igienă pe un server real (1.34.0): 7 conturi, 0,26 s, parcurgere completă | măsurat | 22 de constatări, dintre care zece erau alarme false (fișiere ale codului de bază WordPress, prinse de reguli prea largi); pe un cont, 3620 de sesiuni PHP vechi din 13250 | Regulile corectate în 1.34.1; constatările rămase se verifică de om, raportul nu e verdict |

## 6. Modulul „Optimizare, Curățare și Audit Securitate (NIS2)” — citirea (1.34.0) și aplicarea cu carantină (1.35.0)

**Stare:** Etapa 1 (citire) e în pachetul **1.34.0** (pagina „Igienă și audit”, administrator, și comanda `nmh-admin hygiene-scan`); a fost verificată pe conturi Linux reale într-un mediu de laborator, iar rularea pe un server de producție se măsoară la prima folosire. **Etapa 2 (aplicarea)** e în pachetul **1.35.0**, verificată pe conturi Linux reale într-un mediu de laborator și **măsurată pe un server de producție** (mutare în carantină, restaurare, excepții documentate); ștergerea definitivă nu a fost încă încercată acolo. **Din 1.35.2** pachetul instalează și o regulă `logrotate` pentru jurnalele nginx ale site-urilor (zilnic, 14 zile, comprimate; o schimbare permanentă de configurare a serverului, editabilă); rotația propriu-zisă pe un server de producție se măsoară după instalare. **Nu e în pachetul 1.35.2:** comprimarea jurnalelor de către panou (planificată, fără dată). Cele două etape:

**Etapa 1 — citire (dry-run; din 1.34.0):**

- inventar: versiuni și arhive vechi ale panoului, copii `*-before-*` și de zonă, resturi (`*-original.*`, `check.php`, `index.php` orfan), sesiuni și temporare în `tmp` după termen de păstrare, mărimea, vârsta și compresia jurnalelor pe domeniu;
- audit de securitate: drepturi `777` și fișiere scriibile de oricine, proprietari greșiți, legături simbolice care ies din rădăcina contului, PHP executabil în directoare de încărcări / cache / `tmp` (etichetat „de verificat”, **nu** verdict de malware), `open_basedir` și pool PHP, HTTPS / TLS, antete de securitate, fișiere de depanare sau copii expuse în directorul web (`phpinfo`, `.env`, `.git`, `*.sql`, `*.bak`, `*.zip`);
- raport JSON și Markdown cu spațiul recuperabil, plan de acțiune (propuneri; se aplică numai din pagină, pe pașii marcați executabili, după previzualizare) și **corespondența cu art. 21 alin. (2)**, exportabil pentru audit intern sau instituțional; litera (d), lanțul de aprovizionare, apare ca „neverificat de raport”, iar un raport fără constatări nu înseamnă „conform”.

**Etapa 2 — aplicare, numai pe baza unui plan (din 1.35.0):**

- **dry-run obligatoriu** (previzualizare de 15 minute, de unică folosință, cu amprentă SHA-256) înainte de orice modificare; planul are identificator și expiră (30 de minute); fiecare element se reverifică la mutare (tip, mărime, proprietar, mtime, inod, conținut);
- **confirmare explicită** cu reconfirmarea parolei;
- **carantină cu revenire:** nimic nu se șterge direct; elementele se mută (pe același disc) într-o carantină cu manifest scris înainte de mutare (cale originală, sumă SHA-256, dimensiune, dată); restaurarea nu suprascrie nimic; ștergerea definitivă e o operație separată, cu confirmare scrisă;
- **jurnal de audit** (data, actorul, acțiunea, sumele), înlănțuit cu SHA-256 în același jurnal al panoului — protejat împotriva modificării neobservate, **nu** semnat asimetric;
- **zone interzise:** cererea nu conține nicio cale (numai cont, tip și identificatori din raport); se aplică doar trei tipuri de elemente, în directorul contului; legăturile simbolice și directoarele cu `.nmh-keep` se refuză; nicio atingere a codului panoului instalat;
- **excepții documentate:** o constatare voită (de pildă o pagină publică de verificare) se notează cu motiv și termen; **nu dispare** din raport, ci apare ca „acceptată”.

Testele etapei 1 acoperă: analiza raportului, regulile de excludere, blocarea ieșirii din cale, termenele pentru sesiuni și jurnale, corespondența NIS2 și faptul că scanarea nu scrie nimic (instantaneu al arborelui înainte și după). Testele etapei 2 (`tests/test_quarantine.py`) acoperă previzualizarea, mutarea, restaurarea, ștergerea separată, refuzurile (element schimbat, legătură înlocuită, alt disc, manifest modificat), rutele cu parolă și lanțul de audit.

## 7. Probe disponibile pentru un audit intern sau instituțional

| Probă | Unde | Ce dovedește |
|---|---|---|
| Jurnalul de audit al panoului, cu lanț SHA-256 | pagina de audit a panoului; `/var/log/netmanager-hosting/panel/audit.log` | Cine a făcut ce și când; nicio modificare neobservată |
| Jurnalul de autentificări | `/var/log/netmanager-hosting/panel/auth.log` | Accesul în panou |
| Jurnalul fiecărei actualizări și copia de dinaintea ei | pagina Actualizări; `/var/backups/netmanager-hosting/update-*` | Mentenanță controlată, cu revenire |
| `SHA256SUMS`, `MANIFEST.json` din pachet; fișierul `.sha256` al arhivei | pachetul și Release-ul public | Integritatea pachetului instalat |
| Raportul de teste al versiunii | `docs/TEST_REPORT.md` (în depozitul privat) | Ce s-a verificat înainte de publicare |
| Verificarea copiilor de backup | modulul Recuperare după dezastru | Că backup-urile se pot citi |
| Rezultatul „Repară permisiunile” | fereastra de rezultat și jurnalul de audit (`sites.repair_perms`) | Stare de drepturi aplicată și măsurată |

## 8. Limite

- Panoul **nu** înlocuiește politicile, instruirea, procedurile de incident, notificarea către autoritate, evaluarea furnizorilor, securitatea fizică și responsabilitatea conducerii (art. 20).
- Panoul vede serverul de găzduire, **nu** întreaga rețea a entității (stații, echipamente medicale sau industriale, rețea internă).
- Un raport de audit tehnic cu „fără constatări” nu înseamnă „în siguranță”: arată că regulile verificate n-au găsit nimic.
- Verificările automate de fișiere „de verificat” nu sunt un antivirus și nu emit verdicte de malware.
- Orice acțiune financiară sau de ștergere definitivă rămâne la decizia unui om.
