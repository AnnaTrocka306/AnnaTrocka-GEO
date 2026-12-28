---
title: "Sauna Italia — Audit del sito web"
company: "DAM S.r.l. / Sauna Italia"
website: "https://www.saunaitalia.com/"
language: it
audit_period: "17–21 dicembre 2026"
report_date: 2026-12-28
methodology: "Octopus — SEO / GEO / Agentic Readiness"
scope: "Audit esterno di 176 URL presenti nelle sitemap XML"
status: "Audit esterno preliminare; versione da approvare"
---

# Sauna Italia — Audit del sito web

**Obiettivo dell'audit:** valutare in che misura il sito rappresenti l'azienda come produttore di apparecchiature professionali per l'estetica e il wellness, renda le informazioni accessibili ai clienti, ai motori di ricerca e ai sistemi di intelligenza artificiale e supporti gli obiettivi commerciali dell'impresa.

## Sintesi

Il sito dispone di una buona base informativa: cinque versioni linguistiche, pagine dedicate alle apparecchiature, caratteristiche tecniche e cataloghi. Tutti i 176 URL esaminati restituiscono lo stato HTTP 200.

Le principali criticità sono di natura strutturale: identificazione digitale incompleta del produttore, assenza di dati strutturati relativi ai prodotti, irregolarità nella gerarchia dei titoli, organizzazione non ottimale dei contenuti commerciali e tempi di visualizzazione elevati su alcune pagine. Questi aspetti limitano il potenziale del sito come strumento di promozione internazionale, informazione dei clienti e presenza nelle raccomandazioni dei sistemi di intelligenza artificiale.

## Risultati dell'audit

| Criterio di valutazione | Situazione rilevata | Implicazioni per l'azienda |
|---|---|---|
| **Accessibilità tecnica** | | |
| HTTPS | Presente | Protegge la trasmissione dei dati tra il visitatore e il sito. |
| Disponibilità delle pagine | 176 URL su 176 restituiscono HTTP 200 | Le pagine sono accessibili e possono essere caricate. È un requisito essenziale per il funzionamento del sito, ma non costituisce una conferma dell'indicizzazione o di un buon posizionamento nei risultati di ricerca. |
| Sitemap XML | Presente; 176 URL esaminati | Aiuta i motori di ricerca a individuare le pagine del sito, comprese le versioni linguistiche e le schede prodotto. |
| robots.txt | HTTP 404 | Consente di definire le regole di scansione del sito. L'assenza del file non impedisce a Google di eseguire la scansione, ma l'azienda non utilizza questo strumento per gestire esplicitamente l'accesso dei crawler. |
| Noindex | Nessuna direttiva di esclusione rilevata sulle 176 pagine | Non sono stati individuati divieti di indicizzazione sulle pagine esaminate. La loro effettiva presenza nell'indice dei motori di ricerca deve essere verificata separatamente. |
| Accessibilità ai crawler | 30 richieste a cinque URL con sei User-Agent hanno restituito HTTP 200; il testo principale coincide | Le informazioni risultano accessibili simulando le richieste dei crawler dei motori di ricerca e dei sistemi di IA. L'accesso effettivo e l'attività di questi crawler devono essere verificati tramite i log del server. |
| **Struttura e SEO** | | |
| H1 — titolo principale | Assente su 155 pagine; più H1 su 5 pagine; un solo H1 su 16 pagine | Identifica l'argomento principale della pagina. L'assenza o la ripetizione dei titoli rende meno chiara l'organizzazione delle informazioni su apparecchiature e tecnologie. Non dimostra, di per sé, un peggioramento del posizionamento. |
| H1 delle homepage | Su ciascuna delle cinque homepage sono presenti tre H1 identici: SAUNA ITALIA® | Il nome del marchio non chiarisce il settore di specializzazione dell'azienda. Visitatori e sistemi automatizzati ricevono un'indicazione poco esplicita dell'attività di produzione di apparecchiature per l'estetica. |
| Gerarchia H1–H6 | Rilevate irregolarità | Una gerarchia logica dei titoli facilita la lettura, la navigazione e l'estrazione delle informazioni relative alle tecnologie, alle finalità d'uso e ai vantaggi delle apparecchiature. |
| Title | Rilevati titoli di pagina poco informativi | Contribuisce a identificare il contenuto della pagina nei risultati di ricerca. Una formulazione poco specifica limita la possibilità di presentare le apparecchiature in funzione della tecnologia e della destinazione d'uso, anziché soltanto del nome del modello. |
| Meta Description | Assente su tutte le 176 pagine | Consente di proporre al motore di ricerca una breve descrizione dell'offerta commerciale. In assenza di tale descrizione, il motore di ricerca genera autonomamente il testo da mostrare. Anche quando è presente, Google può scegliere un testo diverso. |
| Canonical | 175 pagine con canonical autoreferenziale; assente sulla pagina Notizie | Aiuta a indicare la versione preferita di una pagina e a gestire i contenuti duplicati. L'assenza o l'uso non corretto del canonical può rendere più difficile il consolidamento dei segnali SEO. |
| Duplicazione | Due URL inglesi relativi a Lumina nella sitemap, con canonical distinti; uno privo del testo principale sul prodotto | Il potenziale acquirente può accedere a una pagina incompleta. I motori di ricerca ricevono più indirizzi per la stessa offerta, anziché un'unica pagina informativa completa. |
| Attributi ALT delle immagini | Una parte degli attributi è assente | Le descrizioni testuali aiutano gli utenti che utilizzano tecnologie assistive e i motori di ricerca a comprendere il contenuto delle immagini delle apparecchiature. |
| Nomi dei file delle immagini | Rilevati nomi poco descrittivi | Nomi significativi aiutano a identificare le apparecchiature raffigurate. Si tratta di un elemento complementare, non di un fattore autonomo di visibilità digitale. |
| Open Graph | Assente su tutte le 176 pagine | Permette di gestire l'anteprima dei link condivisi sui social network e nelle applicazioni di messaggistica che supportano questo standard. In sua assenza, l'azienda ha un controllo minore sulla presentazione visiva della propria offerta. |
| Link al dominio dello sviluppatore | Presenti su 10 pagine | La dipendenza da un dominio tecnico di terzi comporta il rischio che alcuni materiali diventino inaccessibili e rende più complessa la gestione delle risorse digitali aziendali. |
| Download dei cataloghi | Lumina e Slim Up Ultra disponibili; il link al catalogo Beauty Total Solution sul dominio dello sviluppatore ha restituito HTTP 404 a una richiesta HEAD | I cataloghi consentono al cliente di approfondire le caratteristiche delle apparecchiature e supportano la decisione d'acquisto. Un link non accessibile costituisce un ostacolo in questa fase. |
| **Presenza internazionale** | | |
| Versioni linguistiche | 5: italiano, inglese, russo, spagnolo e portoghese | Costituiscono una base per rivolgersi ad acquirenti e distributori internazionali nelle rispettive lingue. |
| Hreflang | 170 pagine presentano cinque riferimenti linguistici, 4 ne presentano quattro e 2 non ne presentano alcuno | Aiuta i motori di ricerca a selezionare la versione linguistica più appropriata. Collegamenti incompleti possono determinare la visualizzazione di una versione meno adatta al cliente estero. |
| Denominazione sociale | DAM S.r.l. è presente nel testo di tutte le 176 pagine | Contribuisce a identificare giuridicamente l'impresa, ma la semplice menzione testuale non sostituisce una rappresentazione strutturata del rapporto tra produttore, marchio e prodotti. |
| Partita IVA (VAT) | Rilevata su 35 pagine italiane; non rilevata nelle altre versioni linguistiche esaminate | Un'identificazione uniforme della società facilita le verifiche sulla controparte commerciale da parte dei clienti B2B internazionali. |
| **GEO — Identificazione digitale e raccomandazioni dell'IA** | | |
| Organization Schema | 352 blocchi Organization privi di dati | Una descrizione strutturata dell'organizzazione aiuta a identificare in modo univoco il produttore, il suo sito ufficiale e le entità a esso collegate. I blocchi privi di dati non trasmettono queste informazioni. |
| Product Schema | Non rilevato su nessuna delle 176 pagine | Consente di fornire dati leggibili automaticamente sulle apparecchiature, sul marchio, sul modello, sulle caratteristiche e sul produttore. L'assenza del markup rende più difficile l'identificazione automatica e univoca dei prodotti e limita le possibilità di una loro presentazione arricchita nei sistemi che supportano tali dati strutturati. Questo non significa che l'IA non possa leggere il normale testo della pagina. |
| JSON-LD e RDFa | Non sono state rilevate entità tipizzate | Questi formati consentono di descrivere in modo strutturato l'azienda, i prodotti e le loro relazioni. La loro assenza non costituisce di per sé un errore, qualora le informazioni necessarie siano correttamente rappresentate mediante un altro formato supportato; in questo caso, tuttavia, non è stato rilevato un modello completo del produttore e dei prodotti. |
| Collegamento tra produttore, marchio e prodotti | Non è stato rilevato un modello strutturato completo DAM S.r.l. → Sauna Italia → apparecchiature | Consente ai motori di ricerca e ai sistemi di IA di associare una determinata apparecchiatura al produttore e al marchio corretti. Un collegamento insufficiente aumenta il rischio di un'identificazione incompleta o errata. |
| Identificazione del settore di attività | Il nome Sauna Italia e i titoli principali non chiariscono sufficientemente la specializzazione nella produzione di apparecchiature per l'estetica | Un potenziale cliente alla ricerca di un produttore di apparecchiature estetiche deve poter identificare chiaramente il profilo dell'azienda. Il nome, se non accompagnato da una spiegazione, può essere associato prevalentemente al settore delle saune. |
| Struttura del catalogo | Organizzata prevalentemente in base ai nomi delle apparecchiature | I clienti spesso iniziano la ricerca partendo da un'esigenza o da una tecnologia, senza conoscere il nome del modello. Organizzare le informazioni per tecnologie e ambiti di applicazione facilita l'individuazione delle apparecchiature adatte. |
| OEM / Private Label | Non è stata rilevata un'offerta commerciale specifica nelle pagine esaminate; la produzione conto terzi è dichiarata in un catalogo fieristico pubblico | Il cliente alla ricerca di un produttore in grado di realizzare apparecchiature con il suo marchio dovrebbe poter individuare e comprendere questa offerta direttamente sul sito del produttore. |
| Documentazione a supporto | Caratteristiche tecniche e cataloghi presenti; il certificato ISO 9001:2015 pubblicato riporta come data di scadenza il 14.05.2021 | Una documentazione aggiornata e accessibile consente agli acquirenti di verificare le competenze del produttore e di motivare la scelta delle apparecchiature. La scadenza del documento pubblicato non dimostra che l'azienda sia attualmente priva di una certificazione valida. |
| **Prestazioni e accessibilità** | | |
| Performance — homepage | Mobile 62/100; Desktop 60/100 | La velocità e la stabilità di visualizzazione influiscono sulla facilità con cui i visitatori possono conoscere l'azienda. Un caricamento lento può ostacolare la consultazione del sito. |
| Performance — Slim Up Ultra | Mobile 67/100; Desktop 94/100 | Evidenzia una differenza significativa tra l'esperienza su dispositivi mobili e quella su computer nella consultazione della pagina prodotto. |
| LCP — homepage | Mobile 26,9 s; Desktop 4,7 s | Misura il tempo necessario alla visualizzazione dell'elemento di maggiori dimensioni all'interno dell'area visibile. Tempi di attesa elevati ostacolano l'accesso rapido ai contenuti principali. |
| LCP — Slim Up Ultra | Mobile 6,5 s; Desktop 0,9 s | Nel test di laboratorio, il visitatore da dispositivo mobile attende più a lungo la visualizzazione dell'elemento principale della pagina prodotto. |
| Dimensioni della homepage | Circa 15,9 MiB, di cui circa 6,4 MiB di video | Un volume elevato di dati da scaricare richiede una connessione più performante e può compromettere la fruibilità del sito su dispositivi mobili. |
| Ottimizzazione delle immagini | Risparmio potenziale di circa 4315 KiB sulla homepage mobile e 1298 KiB sulla pagina mobile di Slim Up Ultra | L'ottimizzazione permette di ridurre il volume di dati trasferiti, preservando la qualità della presentazione visiva dei prodotti. |
| Risorse che bloccano il rendering | Circa 1650 ms sulla homepage mobile; 1550 ms sulla pagina mobile di Slim Up Ultra | Ritardano la visualizzazione dei contenuti con cui il visitatore deve interagire. |
| Accessibility — homepage | 87/100 su dispositivi mobili e computer | L'accessibilità consente agli utenti con esigenze diverse di comprendere le informazioni e utilizzare l'interfaccia. |
| Accessibility — Slim Up Ultra | 83/100 su dispositivi mobili e computer | Le criticità rilevate possono ostacolare la consultazione delle informazioni sulle apparecchiature e l'utilizzo degli elementi interattivi. |
| Lighthouse SEO | 75/100 in tutti e quattro i test | Indica il rispetto di una parte dei requisiti tecnici di base valutati dallo strumento. Non misura il posizionamento effettivo nei risultati di ricerca. |
| **Agentic Readiness — Interazione dell'IA con il sito** | | |
| Agentic Browsing | Homepage: Mobile 1/2, Desktop 0/2; Slim Up Ultra: 1/2 su entrambi i dispositivi | Evidenzia, in via preliminare, ostacoli tecnici alla navigazione automatizzata. La capacità degli agenti di IA di eseguire azioni specifiche deve essere verificata mediante test pratici separati. |
| Accessibility Tree e ARIA | Criticità nell'albero di accessibilità in tutti e quattro i test; irregolarità ARIA nella pagina prodotto; elementi interattivi privi di nomi accessibili | Una semantica corretta aiuta le tecnologie assistive e gli strumenti automatizzati a comprendere la funzione degli elementi dell'interfaccia. Le criticità rendono più difficili la navigazione e l'interazione. |

## Conclusioni

La priorità è definire una chiara architettura informativa del sito: produttore → settore di attività → tecnologia → apparecchiatura → ambito di applicazione → documentazione a supporto. In via preliminare, si raccomanda una ristrutturazione del sito che mantenga il dominio e preservi il patrimonio SEO esistente; qualora si modifichino gli URL, sarà necessario predisporre i relativi redirect 301. La scelta definitiva tra una ristrutturazione e lo sviluppo di un nuovo sito richiede un'analisi della struttura interna, dei backlink e dei dati di Google Search Console.

## Limiti dell'analisi e fonti

I risultati descrivono lo stato del sito nelle date dell'audit esterno e non derivano da una nuova verifica effettuata alla data di pubblicazione. Sono stati esaminati 176 URL presenti nelle cinque sitemap delle pagine WordPress; ciò non garantisce che l'analisi comprenda tutte le pagine esistenti. Non sono stati analizzati Google Search Console, i log del server, il grafo completo dei collegamenti interni o i dati relativi agli utenti reali. PageSpeed Insights: misurazioni di laboratorio su due pagine effettuate il 21.12.2026 (Lighthouse 13.8.0); non sono disponibili dati sul campo CrUX. Per il test della homepage, PageSpeed ha utilizzato la versione inglese. Agentic Browsing è una valutazione sperimentale, non un fattore di ranking accertato. L'audit non ha accertato il posizionamento effettivo, la frequenza delle raccomandazioni da parte dei sistemi di IA né eventuali perdite economiche.

- [Sito ufficiale](https://www.saunaitalia.com/)
- [Sitemap XML](https://www.saunaitalia.com/wp-sitemap.xml)
- [Homepage in inglese](https://www.saunaitalia.com/en/home-english/)
- [Slim Up Ultra](https://www.saunaitalia.com/en/slim-up-ultra-en/)
- [Lumina](https://www.saunaitalia.com/en/luminaen/) e [secondo URL](https://www.saunaitalia.com/en/lumina-en/)
- [Schema.org Validator — homepage](https://validator.schema.org/#url=https%3A%2F%2Fwww.saunaitalia.com%2F)
- [Schema.org Validator — Slim Up Ultra](https://validator.schema.org/#url=https%3A%2F%2Fwww.saunaitalia.com%2Fen%2Fslim-up-ultra-en%2F)
- [Google Rich Results Test](https://search.google.com/test/rich-results/result?id=aKySHDB9zxJZ-mpVXvLWOA)
- [PageSpeed — homepage Mobile](https://pagespeed.web.dev/analysis/https-www-saunaitalia-com/fvxkieyo7mjujcslnkhrcp?form_factor=mobile) / [Desktop](https://pagespeed.web.dev/analysis/https-www-saunaitalia-com/fvxkieyo7mjujcslnkhrcp?form_factor=desktop)
- [PageSpeed — Slim Up Ultra Mobile](https://pagespeed.web.dev/analysis/https-www-saunaitalia-com-en-slim-up-ultra-en/zf92xtot0qa6conxjfsdts?form_factor=mobile) / [Desktop](https://pagespeed.web.dev/analysis/https-www-saunaitalia-com-en-slim-up-ultra-en/zf92xtot0qa6conxjfsdts?form_factor=desktop)
- [Roma International Estetica 2026 — catalogo, pag. 34](https://www.romainternationalestetica.it/wp-content/uploads/2026/02/Catalogo_RIE26.pdf#page=34)
- [Certificato pubblicato](https://www.saunaitalia.com/wp-content/uploads/2024/01/certificati-2019-1.jpg)
