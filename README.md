# Raven-Cyberconsole

**La tua Console All-in-One per la cybersecurity — applicativi locali per Windows e Linux.**

Raven-Cyberconsole riunisce strumenti di analisi di rete, intelligence, gestione delle indagini e reportistica in un'unica interfaccia desktop dal tema dark terminal. È pensata per analisti, amministratori di sistema, professionisti della sicurezza e attività di formazione in ambienti autorizzati.

Questo README descrive esclusivamente le **app locali Windows e Linux**.

> **Uso autorizzato:** esegui scansioni, test e operazioni di amministrazione solo su sistemi tuoi o per i quali hai un'autorizzazione esplicita. Raven non sostituisce una valutazione professionale, un EDR o un sistema di monitoraggio continuo.

## Indice

- [Caratteristiche principali](#caratteristiche-principali)
- [Avvio delle applicazioni](#avvio-delle-applicazioni)
- [Moduli e funzionalità](#moduli-e-funzionalità)
- [Configurazione dell'AI](#configurazione-dellai)
- [Esempi di utilizzo](#esempi-di-utilizzo)
- [Dati, privacy e indipendenza](#dati-privacy-e-indipendenza)
- [Strumenti opzionali e permessi](#strumenti-opzionali-e-permessi)
- [Tor e cambio MAC](#tor-e-cambio-mac)
- [Esportazioni](#esportazioni)
- [Limiti e buone pratiche](#limiti-e-buone-pratiche)

## Caratteristiche principali

- Applicativi desktop per **Windows e Linux**.
- Interfaccia in **italiano e inglese**.
- **Più finestre** per lavorare su sezioni differenti, anche su più monitor.
- Analisi di rete e scansione di subnet, comprese le reti locali tramite il modulo desktop dedicato.
- Raccolta OSINT su domini e IP, intelligence CVE e analisi degli header di sicurezza.
- Estrazione degli IOC da testo, defanging/refanging e generazione di regole di rilevamento.
- Casi d'indagine con note, risultati, timeline e **Case Map interattiva**.
- Report **Pentest** e **Incident** con spiegazioni, impatto e mitigazioni.
- Assistente AI tramite motori locali o endpoint con chiave personale.
- Steganografia, cifratura dei file, cambio MAC e proxy Tor per il traffico compatibile dell'app.

## Avvio delle applicazioni

### Windows

1. Scarica il pacchetto Windows da una fonte attendibile.
2. Estrai **l'intero archivio** in una cartella: non spostare soltanto l'eseguibile.
3. Avvia `Raven Cyberconsole.exe`.
4. Se Windows segnala che l'app non è firmata, verifica prima provenienza e integrità del pacchetto. Procedi solo se ti fidi della copia scaricata.

Non è necessario avviare tutta l'app come amministratore. Le operazioni che richiedono privilegi aggiuntivi, come il cambio MAC, chiedono una conferma specifica.

### Linux

1. Scarica ed estrai l'intero pacchetto Linux.
2. Apri un terminale nella cartella estratta.
3. Se necessario, assegna il permesso di esecuzione e avvia:

```bash
chmod +x raven-cyberconsole
./raven-cyberconsole
```

Le dipendenze disponibili e i permessi del sistema possono influire sugli strumenti nativi. Consulta anche il file `LEGGIMI.txt` incluso nel pacchetto.

### Multitasking e aggiornamenti

Usa **+ FINESTRA** oppure **Ctrl+Shift+N** per aprire un'altra console. Puoi mantenere una finestra sulle mappe, una sugli strumenti di rete e una sul caso d'indagine.

Le finestre dello stesso profilo dell'app condividono i casi salvati; non sono ambienti separati per utenti diversi. Tor è una configurazione condivisa dell'app e i cambi MAC vengono gestiti evitando operazioni simultanee.

Gli aggiornamenti sono **manuali**: chiudi l'app, conserva una copia delle esportazioni importanti e sostituisci la cartella del programma con il nuovo pacchetto, senza cancellare i dati utente.

## Moduli e funzionalità

### Dashboard, Links, News e mappe

- Accesso rapido ai moduli della console e ricerca tramite Omnibar.
- Collegamenti a servizi come Censys, VirusTotal, Hybrid Analysis, Shodan, crt.sh e Wayback Machine.
- Risorse di formazione e knowledge, tra cui OWASP, HackTricks, Hack The Box, TryHackMe, Ethical Hackers Italiani e TCM Security.
- Fonti di notizie cybersecurity, tra cui Red Hot Cyber, e collegamenti a mappe delle minacce.

I servizi esterni mantengono le proprie condizioni d'uso. Notizie, mappe e fonti OSINT richiedono Internet; una fonte può essere non raggiungibile, limitata o non aggiornata.

### NET — strumenti di rete

- Verifica di raggiungibilità TCP, latenza e banner, quando disponibili.
- Ping, traceroute, WHOIS, DNS lookup e reverse lookup secondo il metodo supportato.
- Profili per verificare porte web, database e accesso remoto.
- Comandi pronti da copiare per SSH, SFTP, RDP, Telnet, FTP, netcat e altri servizi.

**Distinzione importante:** un test di porta non apre automaticamente una sessione interattiva SSH o RDP. I comandi proposti richiedono il relativo client e vengono eseguiti dall'utente.

Alcune verifiche possono utilizzare sonde esterne, ad esempio Globalping: in quel caso la misura viene effettuata dalla sonda, non direttamente dalla scheda di rete del PC.

### Network Scan

- Inserimento di una subnet CIDR o di un intervallo IP.
- Ricerca degli host tramite ICMP, TCP, ARP/tabella dei vicini o Nmap, secondo il metodo selezionato e le dipendenze disponibili.
- Scansione delle reti private attraverso il modulo locale dedicato.
- Griglia degli indirizzi con stato visivo degli host, vista tabellare ed esportazione CSV.

Un host che non risponde non è necessariamente spento: firewall, filtri ICMP e restrizioni di rete possono impedire il rilevamento.

### Packet Crafter

- Costruzione di pacchetti IPv4 TCP, UDP e ICMP.
- Personalizzazione degli header, del payload e dei flag TCP, inclusi SYN, ACK, FIN, RST, PSH e URG.
- Registro delle operazioni ed esportazione PCAP per l'analisi con Wireshark.

**Non è un motore completo di invio raw:** le operazioni reali supportate sono distinte dalla sola generazione dei pacchetti. Le risposte rappresentate possono essere ricostruite dall'esito reale della connessione o della sonda; il PCAP non va interpretato come una cattura integrale del traffico sulla scheda di rete. Flag arbitrari e pacchetti UDP generati non implicano un invio raw effettivo.

### Target Dossier e Recon Graph

- Raccolta coordinata di DNS, WHOIS, Shodan InternetDB, sottodomini da crt.sh ed endpoint storici da Wayback Machine.
- Metriche riepilogative e risultati distinti per fonte.
- Grafo interattivo delle relazioni raccolte, con dettagli e collegamenti per ulteriori analisi.
- Esportazione Markdown e JSON e invio delle evidenze al caso corrente.

### Intelligence CVE ed exploit

- Ricerca delle CVE e consultazione del punteggio CVSS, quando disponibile.
- EPSS con percentile e verifica della presenza nel catalogo CISA KEV.
- Collegamenti a documentazione, PoC e risorse exploit.
- Associazione delle CVE al caso e supporto AI per spiegazioni tecniche o executive.

Una CVE associata da una fonte OSINT richiede una verifica di applicabilità. Un PoC disponibile o un punteggio elevato non dimostrano da soli che il target sia vulnerabile o compromesso.

### Audit e rischio

- Analisi di HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy e CORS.
- Verifica dei flag dei cookie e delle informazioni HTTPS disponibili.
- Valutazione degli header con grado **A+–F** e suggerimenti per Nginx, Apache e Cloudflare.
- Punteggio di rischio sintetico basato sulle evidenze disponibili, con priorità e raccomandazioni.

I dati mancanti restano **non valutati**, non diventano automaticamente risultati positivi. Il grado degli header non è una certificazione completa TLS e non sostituisce un penetration test.

### IOC Analyzer e Defanging Center

- Estrazione locale di IPv4, IPv6, domini, URL, email e hash MD5/SHA1/SHA256 da testo incollato.
- Defang/refang, copia rapida ed esportazione CSV, JSON e TXT.
- Invio al caso e collegamenti verso Dossier, NET e Intelligence.
- Pivot espliciti verso VirusTotal, AbuseIPDB, Shodan e AlienVault OTX.

Il testo viene analizzato localmente. Il contatto con un servizio esterno avviene quando l'utente avvia il relativo approfondimento.

### Casi d'indagine e Case Map

- Creazione e gestione di casi con target, IOC, CVE, note e timeline cronologica.
- Collegamento dei risultati dai moduli che offrono l'azione di salvataggio al caso.
- Riapertura degli strumenti di analisi a partire dagli elementi del caso.
- Esportazione del caso in Markdown e JSON.

La **Case Map** ricava nodi dalle informazioni associate al caso: host, IP, porte, protocolli, servizi, versioni, CVE, esposizioni esplicite, IOC, note ed eventi.

Le evidenze equivalenti vengono aggregate mantenendo le fonti. Le porte e i servizi restano associati al rispettivo host; il pannello di dettaglio conserva il contenuto delle fonti. È possibile spostare i nodi, conservare le posizioni ed esportare JSON o PNG.

Il parsing dipende dal formato e dal contenuto dello scan. La mappa **non inventa vulnerabilità** a partire da una porta o da una versione: rappresenta ciò che è effettivamente presente nelle evidenze.

### Playbook e Detection Rules

- Checklist per ransomware, compromissione credenziali, server web/API compromessi, phishing e malware, hardening base server.
- Generazione di comandi e script di triage Bash/PowerShell, con copia e download.
- Esportazione dei verbali Markdown e JSON.
- Generazione di regole Sigma, YARA e Suricata/Snort a partire dagli indicatori supportati.

Gli script sono **da esaminare ed eseguire manualmente**, non vengono lanciati automaticamente. Le regole generate devono essere validate e adattate ai log, alla rete e alle versioni degli strumenti utilizzati. Le checklist dei playbook sono di sessione: esporta il lavoro prima di chiudere o ricaricare.

### Report Studio

Creazione di **Penetration Test Report** e **Incident Report** con metadati, caso selezionato, evidenze e dati del target raccolti nel modulo.

I report includono, secondo le informazioni disponibili:

- Executive summary e contesto dell'analisi.
- Rilievi con evidenze e spiegazione del loro significato.
- Impatto tecnico e operativo, priorità e motivazione dell'urgenza.
- Matrice di rischio/severità e limiti della valutazione.
- Opzioni di mitigazione e verifiche successive alla correzione.
- Ricostruzione dell'incidente e piano di risposta per gli Incident Report.

L'esportazione **HTML** è leggibile e stampabile; **Stampa / PDF** utilizza la funzione di stampa del sistema. Il riepilogo può essere modificato dall'analista o assistito dall'AI configurata. La generazione del report non richiede necessariamente un modello AI.

### Toolbox

- Steganografia di testo o file con password, tramite PNG LSB o dati accodati a un file contenitore.
- Cifratura e decifratura locale AES-256-CBC con PBKDF2, compatibile con i parametri OpenSSL indicati dall'app.
- Comandi e indicazioni per Steghide, VeraCrypt, zuluCrypt e cryptsetup.
- Cambio MAC sulle schede supportate e risorse per VPN esterne.

I contenitori steganografici creati da Raven usano il suo formato e **non sono compatibili con Steghide**; per Steghide occorre utilizzare i comandi dedicati. La cifratura dei file non equivale alla creazione automatica di volumi VeraCrypt e non sostituisce una soluzione di cifratura autenticata o di cifratura completa del disco.

## Configurazione dell'AI

Raven utilizza **motori locali oppure endpoint con chiave personale**. Non impiega motori che consumano crediti Lovable.

Apri il pulsante **Motore AI** e segui la guida del servizio scelto. L'assistente può aiutare nel triage, nell'interpretazione delle CVE, nella narrativa dei casi e nel riepilogo dei report.

### Ollama — modello sul PC

1. Installa e avvia [Ollama](https://ollama.com/download).
2. Seleziona Ollama nelle impostazioni AI e controlla l'endpoint, normalmente `http://localhost:11434/v1`.
3. Inserisci il nome esatto di un modello supportato, ad esempio `llama3.1:8b`, valutando prima RAM, spazio disco e capacità del PC.
4. Se il modello non è presente, premi **Scarica e collega** e conferma l'operazione. Raven richiede il download a Ollama locale e mostra l'avanzamento.
5. Se il modello è già disponibile, usa **Verifica e collega**.

Raven non installa automaticamente il programma Ollama. Il primo download del modello richiede Internet e può occupare diversi gigabyte; l'inferenza successiva può restare locale.

### LM Studio — modello sul PC

1. Installa [LM Studio](https://lmstudio.ai/download).
2. Cerca e scarica un modello dall'app LM Studio.
3. Caricalo e avvia il server locale nella sezione Developer / Local Server, abilitando CORS se necessario.
4. In Raven inserisci l'endpoint, normalmente `http://localhost:1234/v1`, e l'identificativo del modello caricato.
5. Premi **Verifica e collega**.

Il download del modello avviene in LM Studio, non tramite Raven.

### Gemini, Groq e altri endpoint compatibili

1. Crea una chiave personale presso il provider scelto.
2. Seleziona il servizio o inserisci un endpoint OpenAI compatibile.
3. Inserisci chiave e identificativo del modello, quindi usa **Verifica e collega**.

Questi servizi richiedono Internet e ricevono il contesto inviato all'assistente. Eventuali piani gratuiti hanno limiti e possono prevedere costi propri. **Per indagini riservate, preferisci un modello realmente locale e verifica le politiche prima di usare un provider esterno.**

Le risposte AI sono un supporto all'analista, non una prova: controlla sempre fatti, comandi e mitigazioni proposti.

## Esempi di utilizzo

### Ricognizione autorizzata di un'infrastruttura

1. Crea un caso e annota ambito, autorizzazione e obiettivi.
2. Raccogli le informazioni sul dominio con Target Dossier.
3. Usa NET o Network Scan per le verifiche consentite, scegliendo il metodo adatto.
4. Collega le evidenze al caso e approfondisci le CVE esplicitamente rilevate.
5. Consulta Recon Graph e Case Map per relazioni, duplicati e fonti.
6. Prepara un Pentest Report, verifica i rilievi e assegna le azioni correttive.

### Triage di un incidente

1. Crea un caso e registra la prima segnalazione con data e contesto.
2. Incolla gli indicatori nell'IOC Analyzer e salva quelli rilevanti.
3. Aggiungi scan, note e riscontri alla timeline.
4. Usa il playbook pertinente e controlla ogni comando prima dell'esecuzione.
5. Genera e valida le regole di rilevamento necessarie.
6. Produci un Incident Report distinguendo fatti osservati, ipotesi e informazioni mancanti.

### Formazione e laboratorio

Utilizza ambienti di test autorizzati per comprendere porte e protocolli, generare PCAP da esaminare con Wireshark, praticare la lettura degli IOC e costruire report a partire dalle evidenze.

## Dati, privacy e indipendenza

- Le app scaricate sono **standalone**: non richiedono account, login, AI o risorse necessarie di Lovable. Le connessioni ai domini della piattaforma sono bloccate nell'app.
- Casi, note, mappe e impostazioni vengono conservati nel profilo locale dell'app; non è prevista una sincronizzazione automatica tra PC o utenti.
- Due PC con profili distinti non condividono automaticamente scansioni o indagini.
- Due persone che usano **lo stesso profilo locale** possono invece accedere agli stessi casi: usa account di sistema separati quando serve isolamento.
- Le operazioni di rete vengono avviate dal PC. Le API esterne e le sonde interrogate ricevono le richieste necessarie al loro servizio.
- Un endpoint AI esterno riceve le evidenze inviate all'assistente; un modello su loopback le elabora sul PC.
- Le chiavi personali sono conservate nelle impostazioni locali: non inserirle nei report, nei commit Git o nelle schermate condivise.

**Standalone non significa che ogni funzione sia offline.** Casi, mappe dei casi, parsing IOC, operazioni sui file e report su dati già disponibili possono essere usati senza servizi remoti. News, mappe online, raccolta OSINT, download dei modelli e AI esterna richiedono una connessione.

Esporta regolarmente i casi importanti. La cancellazione del profilo o dei dati locali può eliminarli; una finestra lasciata aperta non è un backup.

## Strumenti opzionali e permessi

Alcune funzioni e alcuni comandi richiedono strumenti installati separatamente: Nmap, WHOIS, OpenSSH, netcat, traceroute, utility DNS, OpenSSL, Steghide e altri, secondo il sistema.

Il pacchetto include script di supporto:

| Sistema | Script | Note |
| --- | --- | --- |
| Linux | `install-deps.sh` | Per distribuzioni con APT, DNF o Pacman; richiede privilegi per installare pacchetti. |
| Windows | `install-deps.ps1` | Utilizza WinGet e funzionalità Windows; richiede PowerShell amministrativo. |

**Leggi gli script prima di eseguirli.** Installano software e modificano componenti del sistema: lo script Windows include anche l'installazione di Proton VPN. Non sono necessari per tutte le funzioni e puoi installare soltanto le dipendenze che ti servono. Una VPN esterna richiede comunque la propria configurazione e non viene attivata automaticamente da Raven.

Su Windows `hping3` non è disponibile nativamente; lo script indica `nping`, incluso in Nmap, come alternativa. Driver, policy aziendali e permessi possono limitare scansioni o operazioni sulle schede di rete.

## Tor e cambio MAC

### Proxy Tor dell'app

Il controllo **ANONIMIZZA** avvia Tor incluso nel pacchetto e configura il proxy per il traffico compatibile dell'app.

- **Non è una VPN dell'intero PC.**
- Non protegge automaticamente altri programmi, comandi nativi, Nmap, hping3 o gli invii reali del Packet Crafter.
- Non garantisce anonimato assoluto.
- L'audit HTTP/HTTPS diretto viene sospeso con Tor attivo per evitare richieste fuori dal proxy.

Per proteggere il traffico dell'intero sistema occorre una VPN esterna, correttamente configurata e verificata.

### Cambio MAC

Nel Toolbox puoi selezionare una scheda fisica, proporre un MAC casuale o specifico e richiedere il cambio. Raven chiede conferma e privilegi per l'operazione e verifica il risultato sull'adattatore.

Il driver deve supportare il cambio. La scheda può essere riavviata e la connessione può interrompersi. Il ripristino è disponibile quando è possibile recuperare il MAC permanente.

**Cambiare MAC non modifica l'IP pubblico, non è una VPN e non rende anonimi su Internet.**

## Esportazioni

| Contenuto | Formati / modalità |
| --- | --- |
| Target Dossier | Markdown, JSON |
| Casi d'indagine | Markdown, JSON |
| Case Map | JSON, PNG |
| IOC | CSV, JSON, TXT |
| Network Scan | CSV |
| Packet Crafter | PCAP |
| Playbook e verbali | Markdown, JSON; script Bash/PowerShell |
| Detection Rules | Copia ed export delle regole generate |
| Pentest / Incident Report | HTML, stampa e PDF tramite stampa di sistema |

Le esportazioni possono contenere informazioni sensibili. Controllale prima di inviarle a terzi o inserirle in un repository GitLab.

## Limiti e buone pratiche

- Definisci lo scope prima di ogni scansione e rispetta limiti, autorizzazioni e condizioni dei servizi interrogati.
- Distingui la raccolta OSINT dalle verifiche attive: le fonti possono essere incomplete o riferite a osservazioni precedenti.
- Non confondere un servizio esposto con una vulnerabilità confermata, né una CVE segnalata con un exploit riuscito.
- Header, scoring e report sintetizzano evidenze disponibili: non certificano l'assenza di vulnerabilità.
- Controlla script, regole e suggerimenti AI prima dell'uso operativo.
- Conserva le evidenze originali e annota i limiti dei metodi impiegati.
- Proteggi account di sistema, profilo locale, chiavi API ed esportazioni con misure adeguate.
- La disponibilità di API, news, mappe e modelli dipende anche dai rispettivi fornitori.
- L'avvio nativo e le funzioni che dipendono da driver o privilegi devono essere verificati sulla specifica configurazione Windows o Linux utilizzata.

---

**Raven-Cyberconsole: una console locale per raccogliere evidenze, collegarle e trasformarle in analisi comprensibili e azioni verificabili.**
