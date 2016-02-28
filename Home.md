###  _**Edoardo Cloriti 0000587067**_
# **PROGETTO**
#“_**WorkShiftManager”**_
Il progetto consiste nello sviluppare un'applicazione per la gestione delle ore lavorative dell'utente,
impostando settimanalmente l'orario di lavoro, in automatico l'applicazione calcola le ore totali
della settimana, le ore extra in base alle ore contrattuali e aggiorna le ore mensili mano a mano che
vengono inseriti i turni.
Le funzionalità della applicazione sono:
*  inserimento dei turni settimanali:
 si inserisce i turni della settimana, specificando la data di inizio settimana e di fine della
 settimana (lunedì – domenica) e per ogni giorno si specifica l'orario, separando le ore
 della mattina dalle ore del pomeriggio, l'applicazione al momento della sottomissione
 dei dati:
* effettua vari controlli di coerenza, tra cui la consistenza della settimana, degli orari
inseriti, la validità dei turni di lavoro e se la settimana in questione è a cavallo tra un
mese e quello successivo
* calcola le ore settimanali, confronta le ore inserite con le ore settimanali da
effettuare e calcola le eventuali ore in eccesso o in difetto e aggiorna il conteggio
mensile.
* Salva i dati riguardanti i vari orari e le i conteggi fatti
* visualizzazione dei turni della settimana:
vengono visualizzati a schermo i turni relativi all'ultima settimana inserita e i conteggi
delle ore, riguardanti unicamente la settimana in questione.
* Modifica dei turni:
permette di modificare i turni dell'ultima settimana inserita, la schermata da la possibilità
di inserire per ogni giorno della settimana il turno, al momento della sottomissione
vengono modificati solo i dati delle giornate inserite e vengono ricalcolati i vari totali
* aggiunta straordinari:
permette di inserire ore in più effettuate durante la settimana senza l'obbligo di
modificare i turni, modifica solamente i vari totali
* storno ore:
permette di rimuovere ore non lavorate durante la settimana senza l'obbligo di
modificare i turni, modifica solamente i vari totali
* visualizzazione mese attuale:
permette di visualizzare i totali ore del mese in corso
* visualizzazione anno:
permette di visualizzare i totali ore dell'anno in corso
* setting:
necessario per l'inserimento del totale ore settimanali, necessario per i vari conteggi dei
totali
la gestione dei dati dell'applicazione avviene tramite Database interno, su scelta dell'utente i dati
possono essere sincronizzati su google calendar