# LumiaK — Fase 0 · Mappatura e discovery

Kit incontro cliente. Assistente digitale operativo per studio di architettura (Project Zorzet).

Le risposte si annotano in [FASE-0-INVENTARIO.md](./FASE-0-INVENTARIO.md). Il confronto con PraticheOffice è in [FASE-0-MAPPATURA.md](./FASE-0-MAPPATURA.md).

| Campo | Valore |
| --- | --- |
| Documento | Riservato — uso interno incontro cliente |
| Durata indicativa | 30–60 minuti |
| Data incontro | ____ / ____ / ________ · ora ________ |
| Partecipanti Lumiak | _______________________________________________ |
| Partecipanti studio | _______________________________________________ |

**LUMIAK S.R.L.** · C.so Giacomo Matteotti 42, Torino (TO) 10121 · P.IVA/CF 13434390012 · [lumiak.it](https://lumiak.it/) · info@lumiak.it

*Uniamo processi, persone e tecnologia · UNLOCK POTENTIAL*

---

## 1. Obiettivi dell’incontro

La Fase 0 non introduce ancora tooling produttivo. Serve a capire come lo studio lavora oggi, dove si perdono scadenze e decisioni, e quale pezzo del sistema conviene costruire per primo.

**Esito atteso in 30–60 minuti:** un quadro condiviso su NAS, posta Outlook, responsabilità pratiche, vincoli privacy e priorità MVP — sufficiente per redigere inventario e proposta di scope Fase 1.

### Cosa vogliamo ottenere

- Inventario operativo: cartelle NAS, naming progetti, tipi di pratica e scadenze rilevanti
- Mappa posta Microsoft 365 / Outlook (caselle, volume, allegati, uso reale)
- Regole di responsabilità: chi segue quale pratica / cantiere
- Definizione operativa di “risposta ricevuta” e soglie di sollecito
- Vincoli GDPR / hosting (NAS on-prem vs cloud EU) e accessi per collaboratore
- Priorità firmata: quale dolore affrontare per primo nell’MVP

### Cosa non è obiettivo oggi

- Dimostrazione di prodotto finito o chatbot generico
- Accesso produttivo ai sistemi dello studio (salvo accordi espliciti)
- Dimensionamento commerciale definitivo senza inventario
- Scelte architetturali chiuse prima dei vincoli IT e privacy

---

## 2. Agenda proposta

Tempo totale consigliato: **45 minuti** (compressibile a 30 o estendibile a 60).

| Tempo | Blocco | Focus |
| --- | --- | --- |
| 0–5 min | Apertura e cornice | Obiettivo Fase 0, perimetro progetto, regole di riservatezza |
| 5–15 min | Organizzazione e strumenti | Collaboratori, ruoli, volumi, tool già in uso |
| 15–25 min | NAS e pratiche edilizie | Struttura cartelle, naming, SCIA/PdC/oneri/integrazioni/fine lavori |
| 25–35 min | Outlook e follow-up | Caselle, email senza risposta, definizione di “risposta” |
| 35–40 min | Cantieri, privacy, priorità | Ricostruzione decisioni; hosting/accessi; dolore MVP |
| 40–45 min | Documentazione e chiusure | Materiali da inviare, progetti pilota, prossimi passi |

---

## 3. Ambito da esplorare

1. **Scadenze pratiche da NAS** — Estrarre da documenti e cartelle (SCIA, PdC, oneri, integrazioni, fine lavori) le scadenze e notificarle al responsabile.
2. **Ricerca intelligente su Outlook** — Domande in linguaggio naturale sulla corrispondenza, con citazione delle email (poi allegati).
3. **Email senza risposta / solleciti** — Monitorare preventivi, imprese, committenza, documenti richiesti; segnalare ritardi e proporre solleciti.
4. **Cruscotto studio / cantieri** — Vista per cliente/progetto/cantiere; integrazioni future con calendari, cronoprogrammi e fatturazione.

**Ipotesi di sequenza (da validare):** MVP su scadenze + notifiche → follow-up email → ricerca conversazionale → cruscotto quando i dati sono affidabili.

---

## 4. Domande da fare — checklist

Usare come traccia viva. Annotare le risposte sotto ogni domanda, oppure nella scheda inventario.

### A · Organizzazione studio

- [ ] Quanti collaboratori lavorano su pratiche/cantieri? Quali ruoli (titolari, progettisti, praticanti, segreteria, amministrazione)?
- [ ] Quanti progetti / pratiche / cantieri attivi in parallelo tipicamente?
- [ ] Esiste un organigramma formale o responsabilità «di fatto» per cliente/progetto?
- [ ] Come si assegna oggi il responsabile di una pratica o di un cantiere?

### B · NAS — accesso e struttura

- [ ] Marca/modello NAS (se noto)? Accesso da studio: SMB, VPN, altro?
- [ ] Esiste un account di servizio / utente tecnico in sola lettura, o solo account personali?
- [ ] Struttura cartelle tipica di un progetto? Naming progetti/cantieri?
- [ ] Dove stanno SCIA, PdC, oneri/rate, richieste di integrazione, fine lavori e adempimenti ricorrenti?
- [ ] Permessi: tutti vedono tutto, o segregazione per progetto/cliente?
- [ ] Ci sono eccezioni (progetti fuori schema, archivi storici, cartelle personali)?

### C · Pratiche e scadenze

- [ ] Quali tipi di pratica gestite più spesso (SCIA, PdC, CILA, autorizzazioni, ecc.)?
- [ ] Quali scadenze fanno più danno se dimenticate (integrazioni enti, oneri, fine lavori…)?
- [ ] Come funzionano oggi i reminder (calendario, Excel, a memoria, altro)?
- [ ] Casi tipici di dimenticanza negli ultimi 6–12 mesi?
- [ ] Le scadenze sono scritte nei documenti, nei nomi file, o solo nelle email?

### D · Posta Outlook / Microsoft 365

- [ ] Microsoft 365 attivo? Tenant unico? Chi è il referente admin?
- [ ] Caselle personali vs condivise (per progetto/studio)? Alias?
- [ ] Uso di cartelle, categorie, regole, flag? Convenzioni di naming nei subject?
- [ ] Volume orientativo: messaggi/giorno per persona; peso degli allegati (PDF, DWG…)?
- [ ] La corrispondenza di cantiere resta in Outlook o viene anche archiviata sul NAS?

### E · Follow-up e solleciti

- [ ] Cosa conta come «risposta ricevuta» (email di conferma, documento firmato, silenzio-assenso, altro)?
- [ ] Soglie di sollecito preferite (es. 5 / 10 / 15 giorni) e differenze per tipo di destinatario?
- [ ] Chi deve essere avvisato: mittente, responsabile pratica, titolare, segreteria?
- [ ] Tipi di invio da monitorare prioritariamente: preventivi, imprese/fornitori, committenza, enti, documenti richiesti?

### F · Cantieri e decisioni

- [ ] Come ricostruite oggi una decisione di cantiere (es. misura serramento 110 vs 120)?
- [ ] Le decisioni vivono soprattutto in email, verbale, WhatsApp, disegno, o mix?
- [ ] Quanto spesso serve ritrovare «chi ha deciso cosa e quando» a mesi di distanza?

### G · Tool già in uso

- [ ] Excel / fogli condivisi per scadenze o anagrafiche?
- [ ] Gestionale studio, Planner/To Do, calendari condivisi, software cantieri?
- [ ] Fatturazione / pagamenti / cronoprogrammi: quali prodotti e quanto sono aggiornati?
- [ ] Cosa funziona già bene e non va sostituito?

### H · Notifiche preferite

- [ ] Canale preferito: email, Microsoft Teams, altro?
- [ ] Frequenza accettabile (giornaliera / evento / digest) e orari «non disturbare»?
- [ ] Reminder anticipati utili: T-7 / T-30 / T-90 o altre soglie?

### I · Privacy / GDPR e accessi

- [ ] Vincolo hosting: solo on-prem/NAS, cloud EU accettabile, o ibrido?
- [ ] Policy di retention e cancellazione già esistenti?
- [ ] Accessi per collaboratore: minimo privilegio per progetto già in vigore?
- [ ] Dati particolarmente sensibili dei clienti da escludere o segregare?
- [ ] Serve audit log di «chi ha interrogato cosa» fin dal MVP?

### J · Priorità MVP

- [ ] Quale dolore è più urgente oggi: scadenze pratiche, solleciti email, o ricerca storica decisioni di cantiere?
- [ ] Su quanti progetti pilota siete disposti a partire (idealmente 3–5 con pratiche attive)?
- [ ] Cosa deve essere vero fra 8–12 settimane perché consideriate la Fase 1 un successo?

---

## 5. Documentazione da richiedere al cliente

Preferire campioni anonimizzati; materiali reali solo sotto NDA / accordo di riservatezza. Non richiedere password in chiaro in email.

| Documento / materiale | Perché serve |
| --- | --- |
| Esempio struttura cartelle NAS (screenshot o export albero di 1–2 progetti tipo) | Capire naming, profondità cartelle e dove vivono i documenti di pratica |
| 3–5 progetti pilota candidati (con pratiche attive) | Definire il perimetro MVP e validare estrazione scadenze su casi reali |
| Campioni (anonimizzati o sotto NDA): SCIA, richiesta integrazione ente, computo oneri/rate, comunicazione fine lavori | Calibrare estrazione campi e glossario documentale dello studio |
| Anagrafica responsabili pratiche (progetto → persona) | Associare notifiche e ownership senza ambiguità |
| Esempi email: preventivo senza risposta; richiesta a impresa; decisione committenza; richiesta documento | Definire intent, soglie di sollecito e pattern linguistici reali |
| Eventuale export elenco pratiche aperte / scadenze già note | Baseline per confronto e priorità dei tipi di scadenza |
| Policy IT esistenti; contatto admin Microsoft 365; schema accessi NAS | Valutare connettori, permessi, compliance e percorso di integrazione |
| Organigramma sintetico / elenco collaboratori | Dimensionare ruoli, destinatari notifiche e segregazione accessi |

---

## 6. Criteri di successo della Fase 0

La Fase 0 è conclusa quando esistono output condivisi e utilizzabili per avviare lo scope MVP — non quando esiste già un software in produzione.

- **Inventario** — struttura NAS (almeno su progetti tipo), tipi di pratica/scadenza, mappa posta, collaboratori e responsabilità
- **Priorità firmate** — ordinamento esplicito dei dolori sottoscritto dallo studio
- **Scope MVP** — bozza Fase 1: 2–3 tipi di scadenza, 3–5 progetti pilota, canale notifiche, ipotesi hosting/accessi
- **Materiali acquisiti o pianificati** — almeno un sottoinsieme della documentazione richiesta, con data di consegna per il resto
- **Vincoli chiari** — GDPR, retention, on-prem vs cloud EU, cosa non può uscire dal NAS

---

## 7. Prossimi passi post-incontro (bozza)

1. **Verbale sintetico** — Lumiak invia entro 2 giorni lavorativi: decisioni, aperti, elenco materiali, owner lato studio
2. **Raccolta documentazione** — lo studio carica campioni e alberi cartelle; Lumiak verifica e pone domande puntuali
3. **Inventario strutturato** — redazione inventario NAS / Outlook / responsabilità / vincoli privacy
4. **Proposta scope MVP (Fase 1)** — scadenze e notifiche su progetti pilota, con ipotesi tecniche e dipendenze
5. **Checkpoint di conferma** — breve call per firmare priorità e avviare Fase 1

**Owner da annotare:** referente operativo studio _______________ · referente IT/admin M365 _______________ · referente Lumiak _______________

---

## 8. Appendice — glossario minimo

| Termine | Significato |
| --- | --- |
| SCIA | Segnalazione Certificata di Inizio Attività |
| PdC | Permesso di Costruire |
| CILA / CIL | Comunicazione di lavori (variabile per Comune) |
| Oneri concessori | Importi dovuti al Comune; spesso rateizzati |
| Integrazione documentale | Richiesta dell’ente con termine di risposta |
| Fine lavori | Comunicazione / adempimenti di chiusura |
| NAS | Network Attached Storage dello studio |
| Microsoft Graph | API ufficiali Microsoft 365 (posta, calendario, ecc.) |
| MVP | Minimum Viable Product — primo perimetro utile |
| Responsabile pratica | Owner operativo di scadenze e solleciti |
| Thread aperti | Email che attendono ancora una risposta rilevante |
| Hosting ibrido | Documenti sul NAS; metadati/indici in cloud EU o on-prem |

### Chiusura incontro — memo rapido

- Priorità MVP dichiarata: _______________________________________________
- Progetti pilota: _______________________________________________________
- Materiali promessi entro: ____ / ____ / ________
- Prossimo checkpoint: ____ / ____ / ________
- Note libere: ___________________________________________________________
