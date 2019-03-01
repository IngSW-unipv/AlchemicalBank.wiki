# AlchemicalBank

Si tratta di un semplice gioco che viene utilizzato come base per un'esercitazione sull'utilizzo di git e github.

**I vincitori del gioco avranno diritto di prelazione sulla scelta dei progetti d'esame.**

I partecipanti al gioco interpretano dei maghi impegnati nell'investire il proprio oro nel modo più fruttuoso 
possibile. Nel mondo di fantasia in cui si svolge il gioco gli investimenti più remunerativi sono garantiti dalla 
*Banca Alchemica*.  La banca consente di ottenere grandi guadagni, purché si seguano le sue regole di investimento, che 
talvolta sono davvero bizzarre!  L'apertura di un fondo è consentito solo a **coppie** di maghi 
scelti casualmente tra gli investitori.  Il valore dell'investimento cresce ad un ritmo vertiginoso
(100% di crescita ogni mese) fino a che uno dei due investitori non decide di chiudere il fondo incassando i profitti.
Il mago che decide di chiudere il fondo ha diritto all'80% del valore complessivo e lascia al suo socio il restante 
20%.

## Regole di investimento

- All'inizio di ciascun anno, una coppia di maghi può aprire un fondo di investimento versando la cifra fissa di 10 
monete d'oro (cinque a testa).

- Dopo ogni mese il fondo raddoppia il suo valore!

- Al termine di ogni mese la banca chiede ad uno dei due maghi se intende chiudere il fondo oppure no.  I maghi si alternano nell'effettuare questa scelta: nei mesi dispari tocca al primo mago, nei mesi pari al secondo.

- Se il mago di turno decide di chiudere il fondo, egli incasserà l'80% del valore maturato, mentre il suo socio dovrà accontentarsi del 20%.

- Se il mago decide di lasciare il fondo aperto si procede al mese successivo.

- Al termine del dodicesimo mese la risposta data dal mago di turno (che sarà il secondo della coppia) sarà ignorata, 
e il fondo verrà comunque chiuso.

La tabella qui sotto mostra il valore del fondo per i due maghi in funzione del mese di chiusura, senza considerare l'investimento iniziale (il lucchetto indica il mago che può chiudere il fondo in quel mese).

| Mese | Mago 1 | Mago 2 |
|-----:|-------:|-------:|
| 1 | 🔒 16 | 4 |
| 2 | 8 | 🔒 32 |
| 3 | 🔒 64 | 16 |
| 4 | 32 | 🔒 128 |
| 5 | 🔒 256 | 64 |
| 6 | 128 | 🔒 512 |
| 7 | 🔒 1024 | 256 |
| 8 | 512 | 🔒 2048 |
| 9 | 🔒 4096 | 1024 |
| 10 | 2048 | 🔒 8192 |
| 11 | 🔒 16384 | 4096 |
| 12 | 8192 | 🔒 32768 |

## Regole del gioco

Il gioco simula un certo numero di anni di investimento.  Per ciascun anno i concorrenti vengono accoppiati
casualmente in modo che possano aprire e gestire un fondo comune.  Al termine della simulazione viene stilata
una classifica che elenca i concorrenti in ordine di profitto decrescente.  Il concorrente che totalizza il profitto maggiore vince.  Il numero di anni di investimento verrà cambiato per stilare la classifica "ufficiale".

I dettagli di carattere tecnico sono presentati nel testo degli [[Esercizi]].
