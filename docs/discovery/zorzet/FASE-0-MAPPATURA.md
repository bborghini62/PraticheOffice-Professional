# Fase 0 — Mappatura PraticheOffice verso Project Zorzet

Lettura interna, prima dell’incontro. Confronta i quattro ambiti del [kit](./FASE-0-KIT-INCONTRO.md) con lo stato reale di PraticheOffice Professional. Non è una proposta di scope e non chiude hosting, connettori o priorità: quelle restano domande per lo studio, da scrivere nella [scheda inventario](./FASE-0-INVENTARIO.md).

Riferimento codice: alpha in corso al 1 dicembre 2026 (Europe/Rome). I dati di esempio vivono nel browser (`localStorage`). Non c’è un archivio di studio, un NAS o una casella Outlook collegati.

## Quadro

| Ambito del kit | Nel prodotto oggi | Per la Fase 1 |
| --- | --- | --- |
| 1. Scadenze pratiche da NAS | Scadenze inserite a mano su pratica, attività e documento. Cruscotto e calendario le mostrano. Nessuna lettura di cartelle o di PDF. | Primo candidato, se lo studio conferma il dolore. L’estrazione dai file è tutta da costruire e dipende da struttura NAS e da dove è scritta la data. |
| 2. Ricerca su Outlook | Assente. Nessuna entità email, nessun Microsoft Graph. | Dopo la posta è mappata (tenant, caselle, volumi, citazione). |
| 3. Solleciti email | Assente come monitoraggio della corrispondenza. Esistono solo stati «in attesa» e attività scadute, compilati a mano. | Dipende dalla definizione di «risposta ricevuta» e dalle soglie per tipo di destinatario. |
| 4. Cruscotto cantieri | Cruscotto operativo presente: KPI, scadenze, attività, pratiche recenti, cronologia, carico per persona. Non esiste il cantiere come oggetto, né cronoprogramma o fatturazione. | Ha senso quando pratiche, scadenze e responsabili sono dati veri, non quando è la prima fetta. |

L’ipotesi di sequenza del kit (scadenze e notifiche, poi follow-up, poi ricerca, poi cruscotto sui dati affidabili) è coerente con questi vuoti. Va comunque fatta confermare allo studio: il cruscotto che vedrebbero in una demo legge scadenze già scritte nell’app, non le ricava dal NAS.

## Cosa si può dire in incontro

PraticheOffice è il modello operativo verso cui può convergere il lavoro di studio: cliente, pratica, responsabile, gruppo, attività, documento, scadenza, cronologia. È un’alpha con dati locali di esempio.

In Fase 0 non si promette l’estrazione dal NAS, la lettura di Outlook, i solleciti automatici o un assistente conversazionale. Se lo studio chiede di vedere qualcosa, si mostra il cruscotto e la scheda pratica dichiarando che le date sono inserite, non estratte.

## Modello già presente

| Concetto studio | Oggetto nel codice | Note utili in discovery |
| --- | --- | --- |
| Cliente / committenza / ente | `ClientRecord` | Tipi: azienda, privato, ente pubblico, professionista, associazione. Ha email e PEC. Non è una casella di posta. |
| Pratica | `PracticeRecord` | Codice, oggetto, stato, priorità, cliente, responsabile, gruppo, **una** data di scadenza. Manca il tipo pratica (SCIA, PdC, CILA). |
| Responsabile | stringa nome su pratica e attività | Non è un collegamento stabile all’utente. Un omonimo o un nome scritto diversamente spezza notifiche e filtri. |
| Gruppo di lavoro | `GroupRecord` e campo `group` | Nome, responsabile, membri. Non è la segregazione per progetto/cliente del NAS. |
| Attività / adempimento | `ActivityRecord` | Titolo, assegnatario, stato, inizio e scadenza. È il posto naturale per «integrazione entro il …» o «rata oneri», finché non esiste un tipo scadenza dedicato. |
| Documento | `DocumentRecord` | Categorie generiche: ricevuto, prodotto, comunicazione, firmato, allegato, altro. Una data documento e una scadenza. `logicalPath` è un percorso logico, non una share SMB. |
| Allegato | `DocumentAttachment` | Anteprima prevista anche per file CAD. Lo storage operativo è la memoria del browser. I provider Google Drive, Dropbox, filesystem ed SQLite non sono un collegamento NAS. |
| Scadenza in vista | Cruscotto e calendario | Il cruscotto elenca le scadenze di pratica, attività e documento e le marca come scadute, odierne, entro tre giorni o urgenti. I KPI «in scadenza» guardano avanti (oggi, 7 giorni, 30 giorni) e non contano il già scaduto; le attività scadute hanno un KPI a parte. Non ci sono soglie T-7 / T-30 / T-90 configurabili. |
| Decisione / storico | `TimelineEvent` | Registra creazioni e cambi di stato, assegnatario, gruppo, cliente, attività e documenti dentro l’app. Non ricostruisce una decisione presa per email o su disegno. |
| Ruoli prodotto | `UserRole` | Administrator, Supervisor, Operator, Collaborator, Viewer. Il cruscotto, fuori dall’amministratore, limita a gruppo o al nome del responsabile. La matrice in `docs/blueprint/PERMISSIONS-MATRIX.md` (solo assegnate, note riservate, dati economici) non è il comportamento applicato. EPIC-009 permessi è in backlog. |
| Avvisi | `NotificationProvider` | Messaggi a schermo nell’interfaccia. EPIC-008 notifiche operative è in backlog. Nessuna email, nessun Teams, nessun digest. |
| Accesso | Login applicativo e, a parte, identità Google | Non è Microsoft 365. |

Stati pratica utili da nominare solo se emergono: bozza, aperta, in lavorazione, in attesa, in controllo, approvata, completata, archiviata, annullata. Il blueprint aggiunge «da integrare», che è vicino al linguaggio degli enti, ma non è un tipo di scadenza estratto da un documento.

## Ambito 1 — Scadenze da NAS

Il prodotto sa **tenere e mostrare** una scadenza già nota. Non sa **trovarla** in una cartella.

Manca, ed è il cuore dell’MVP ipotizzato:

- connettore NAS (SMB, VPN, account di servizio in sola lettura);
- glossario documentale dello studio (SCIA, PdC, CILA, oneri e rate, integrazione, fine lavori);
- più scadenze per pratica, con tipo e responsabile, invece di una sola `dueDate`;
- lettura di date da nome file o da PDF;
- notifica al responsabile sul canale che lo studio sceglie.

Domande che sbloccano lo scope, già nel kit (blocchi B e C): dove vive ogni tipo di atto, se la data è nel file, nel nome o solo in email, e quali due o tre tipi fanno più danno se dimenticati. Senza un albero di uno o due progetti tipo, una stima di estrazione resta un’ipotesi.

Un inserimento manuale sulle pratiche pilota è un percorso possibile se l’estrazione automatica si rivela irregolare. Va proposto solo dopo aver visto i campioni, non come decisione di oggi.

## Ambito 2 — Ricerca su Outlook

Non c’è nulla da riusare: né casella, né thread, né citazione, né Graph. L’email sul cliente è un campo di anagrafica.

La ricerca conversazionale richiede prima la mappa del blocco D: tenant unico o meno, admin, caselle personali e condivise, volume, peso di PDF e DWG, se la corrispondenza di cantiere viene anche copiata sul NAS. Gli allegati «dopo» le email, come dice il kit, è l’ordine giusto: indicizzare i corpi e citare il messaggio è già un perimetro; aprire i DWG ne è un altro.

## Ambito 3 — Email senza risposta

Il follow-up non è un filtro sulle attività scadute. Serve un fatto esterno (messaggio inviato) e una regola di chiusura (che cosa conta come risposta).

Il kit chiede già la regola e le soglie (blocco E). Finché non sono scritte, non c’è un criterio di accettazione. Casi da far emergere con esempi reali, non con una tassonomia nostra: preventivo, impresa, committenza, ente, documento richiesto. Silenzio-assenso e «documento firmato sul NAS» cambiano il connettore: il primo guarda solo la posta, il secondo deve vedere anche il file.

Chi viene avvisato (mittente, responsabile, titolare, segreteria) va allineato all’anagrafica progetto → persona. Oggi il responsabile in app è un nome libero.

## Ambito 4 — Cruscotto e cantieri

La schermata Cruscotto (`/`) è utilizzabile come metafora: pratiche aperte, scadenze, attività aperte e scadute, documenti in scadenza, clienti attivi, carico per persona, cronologia recente. I filtri sono periodo, responsabile e gruppo.

Non rappresenta il cantiere. Non c’è una gerarchia cliente → progetto → cantiere, né un punto in cui viva «chi ha deciso la misura del serramento». Quella ricostruzione, nel kit, è spesso email, verbale, WhatsApp o disegno. Il cruscotto diventa affidabile quando quei fatti sono stati portati dentro in modo ripetibile. Metterlo per primo, sui dati demo, non misura il dolore dello studio.

Integrazioni future citate dal kit (calendario esterno, cronoprogramma, fatturazione) non esistono nel prodotto. Il calendario interno aggrega solo le date già presenti su pratica, attività e documento, in viste mese, settimana e agenda.

## Privacy, accessi e la pista Google

Lo studio lavora su NAS e Microsoft 365. La pista descritta in `docs/architecture/ARCH-0007-GOOGLE-CLOUD-MULTIUTENTE.md` è un’altra: app pubblica, Google Apps Script, fogli come database, Drive come archivio, identità Google, audit sulle scritture. È una specifica di prodotto, non l’architettura di questo incarico.

Per Zorzet la scelta resta aperta fino al blocco I:

- solo on-prem / NAS: indici e notifiche devono restare nello studio; Graph e un cloud EU non sono il default;
- cloud EU accettabile: si può ipotizzare un indice fuori dal NAS, con i file che restano dov’è deciso;
- ibrido, come da glossario del kit: documenti sul NAS, metadati altrove.

ARCH-0007 non va presentato come soluzione per lo studio. Un audit «chi ha interrogato cosa» non c’è nell’alpha (l’audit previsto là copre le scritture su fogli Google). Se lo studio lo vuole dal MVP, entra nello scope in modo esplicito.

I ruoli dello studio (titolare, progettista, praticante, segreteria, amministrazione) non coincidono con i cinque ruoli del codice. La matrice blueprint distingue anche dati economici e note riservate: va chiesto se oneri e parcelle devono essere visibili a un sottoinsieme, senza progettare i permessi in sala.

## Cosa deve uscire dall’incontro perché la Fase 1 si possa scrivere

Allineato ai criteri del kit, in forma controllabile:

1. Due o tre tipi di scadenza, nominati dallo studio, con un esempio di dove sta la data.
2. Tre–cinque progetti pilota con un responsabile nominato per ciascuno.
3. Canale e ritmo delle notifiche (email, Teams o altro; evento, giornaliero o digest; finestre da evitare).
4. Vincolo di hosting in una frase: on-prem, cloud EU o ibrido, e che cosa non può lasciare il NAS.
5. Ordinamento firmato dei tre dolori: scadenze, solleciti, ricerca decisioni.
6. Data di consegna dei materiali mancanti e nome dell’admin Microsoft 365, se la posta è nel perimetro successivo.

Senza i punti 1, 4 e 5 la proposta di Fase 1 resterebbe una scelta nostra. Si rimanda, non si inventa lo scope.

## Backlog di prodotto toccato, non ripianificato

Queste voci esistono già e questo incontro non le promuove da solo:

- EPIC-008 Notifiche — backlog
- EPIC-009 Permessi — backlog
- EPIC-010 Cloud — backlog, oggi orientato a storage generico, non a NAS o Graph
- CR-001 notifiche contestuali, CR-002 permessi per profilo, CR-003 integrazione cloud documentale — proposte

Un eventuale scope Fase 1 Zorzet andrà scritto a parte, dopo l’inventario, e solo allora confrontato con epic e change request.
