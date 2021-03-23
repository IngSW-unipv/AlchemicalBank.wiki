# Elenco dei partecipanti

### GreedyWizard (predefinito)

Mago che chiude il fondo ogni volta che gli viene posta la scelta.

### PatientWizard (predefinito)

Mago che non chiude mai il fondo.

### WackyWizard (predefinito)

Mago che lancia una monetina per decidere se chiudere o meno il fondo.

### Cusano123456

Tiene il fondo finché non arriva a 100 monete.

### Scardovi470583Wizard

Mago che non accetta le sconfitte

### CattabrigaWizard

Guarda quando ha perso il fondo e si muove di conseguenza.

### Nucera445793

Mago che sta ancora riflettendo.

### AmatoFrancesco468497 🧙 (*Screaming Hairy Armadillo ™️*) 🥶

_"BETTER TOGETHER"_ (Look at Vacchini467102's Wizard wiki to understand) 

### Lotito468449

Un mago che sta pensando alla strategia migliore

### AimanDontTrackMe_Terracciano467144

Mago che evita che i curiosi provino a carpirne la strategia

### AimanAlMasoud472462

Mago che imbroglia identificando l'avversario e cercando di prevedere la sua prossima mossa. 

### Accornero471318

Mago che non sa di esserlo

### Falzone473685

Mago strambo e paziente.

### Vecchio466550

Mago paziente che aspetta il decimo mese per agire.

### Minaglia 470345

Mago. (guardare la wiki di Vacchini467102)

### Paladini471085 🧙 (*Screaming Hairy Armadillo Team*)

Mago pazzerello.
(guardare la wiki di Vacchini467102)

### Minaglia4670345 🧙 (*Screaming Hairy Armadillo Team*)

(guardare la wiki di Vacchini467102)

### AimanDontTrackMe_BlinduWizard466513

Mago che prevede le mosse dell'avversario e che evita di essere tracciato da chi prova a prevedere le sue mosse

### AimanDontTrackMe_RognoniFilippoWizard

Mago che prevede le mosse dell'avversario e che evita di essere tracciato da chi prova a prevedere le sue mosse

### Francioli471642

Mago che osserva il comportamento altrui e poi decide

### MurerDanieleWizard 🧙 (*Screaming Hairy Armadillo Team*)

Mago che fa parte della setta *Screaming Hairy Armadillo Team*, con il ruolo di *Master*.

All'inizio di ogni anno il *Master* sa riconoscere se è stato assegnato al medesimo fondo di uno degli altri membri del team (*Partner*) (per i dettagli implementativi si rimanda ai commenti all'interno del codice sorgente).

In base al mago con il quale il *Master* viene abbinato, egli segue due diverse strategie:

 - **Strategia "Partner"** - Se il *Master* è in coppia con un *Partner*, mantiene il fondo per il maggior tempo possibile chiudendo a Novembre o a Dicembre in modo da massimizzare il suo profitto (sa che il *Partner* è d'accordo con lui e che non chiuderà mai il fondo);

 - **Strategia "Average"** - La maggior parte dei maghi decide di liquidare il fondo nei mesi finali dell'anno: se il *Master* è in coppia con un mago che non fa parte della sua setta allora chiude a Novembre o a Dicembre (a volte però anticipa ad Ottobre se sospetta che l'altro cointestatario del conto stia attuando la stessa strategia).

#### Mitigazione della strategia di *AimanAlMasoud472462*

Nonostante le strategie precedenti forniscano ottime probabilità di vincita (compatibilmente con il numero di anni simulati che fa emergere in ogni caso la componente casuale se troppo basso), il mago *AimanAlMasoud472462* è ritenuto dal *Team* troppo pericoloso per poter essere lasciato agire indisturbato; questo ha portato ad una strategia mirata attuata dal *Master* per far fronte alla possibile minaccia:

 - **Strategia "Aiman"** - *AimanAlMasoud472462* interpreta i messaggi di log della Banca Alchemica per poter identificare il mago che si trova a condividere il conto con lui anno dopo anno in modo da poterne simulare ed anticipare il comportamento. Tramite l'uso delle doti magiche in suo possesso apprese in decenni di studi, il *Master* riesce a disorientare _AimanAlMasoud472462_ inquinando il flusso dei messaggi di log analizzati dall'avversario (senza intaccare quelli effettivi generati dalla Banca Alchemica) e, sfruttando alcune peculiarità nell'implementazione della strategia del mago, ne modifica il comportamento per farlo agire (quasi) allo stesso modo dei *Partner* (facendogli boicottare i maghi avversari come se fosse un membro del *Team*).

**Aggiornamento degli ultimi minuti prima della scadenza**: molti altri maghi hanno adottato la stessa strategia di *AimanAlMasoud472462*, incrementando l'effetto del controattacco da parte del *Master*.

### Vacchini467102 🧙 (*Screaming Hairy Armadillo Team*)

Mago che fa parte della setta *Screaming Hairy Armadillo Team*, con il ruolo di *Partner*.

All'inizio di ogni anno il *Partner* sa riconoscere se è stato assegnato al medesimo fondo del *Master* (per dettagli implementativi si rimanda ai commenti all'interno del codice sorgente).

In base al mago con cui il *Partner* viene accoppiato, questo esegue una tra due diverse strategie:

- **Strategia "Master"** - Se il *Partner* è accoppiato col *Master*, non liquiderà mai il fondo, in modo che sia il *Master* a farlo a Novembre o Dicembre, così da fargli massimizzare i guadagni.

- **Strategia "Stranger"** - Se il *Partner* incontra un qualsiasi altro giocatore, il suo obbiettivo è quello di boicottarlo. Alla prima possibilità liquiderà quindi il fondo così da fargli guadagnare il meno possibile.

### Poggi471315

Mago che cerca di prevedere e anticipare la mossa dell'avversario con un calcolo matematico

### Sette471938 Wizard 🧙‍♂️

Mago che è arrivato terzo grazie ad una botta di... fortuna. Approfittando anche di coloro i quali incassavano solo nel caso in cui "timespan == 12" e sperando di trovarsi contro di loro.
GG WP a tutti!