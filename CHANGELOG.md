# Changelog

## 1.14.1 — 2026-12-23
- **Link a una nota eliminata**: chi apre il link da un'email e nel frattempo la nota è stata eliminata vede un popup del plugin, con il numero della nota, la data e chi l'ha eliminata (l'autore o il team). Lo stesso avviso compare in bacheca con «Gestisci in bacheca». Per le note eliminate prima di questa versione l'avviso è generico.

## 1.14.0 — 2026-12-23
- **«Modifica» ed «Elimina nota» sono legate alla persona**, non più al browser: può farlo chi si è identificato in «Chi sei?» come la persona che ha scritto la nota, da qualunque computer; con un altro nome, anche sullo stesso browser, no. Per il team conta l'utente WordPress (e, come prima, il team può correggere tutti i testi). Per le note più vecchie, senza persona collegata, vale il nome dell'autore.
- **Persone esterne in bacheca**: l'amministratore può modificare nome e gruppi di ogni persona, anche di quelle da confermare, ed eliminarla. Il nuovo nome compare anche nelle note e risposte già scritte.
- **Gruppi della persona**: la tabella mostra i gruppi assegnati oppure, se non ce ne sono, quelli con cui ha scritto finora. Con un gruppo assegnato il pannello lo usa senza chiederlo; con più gruppi si sceglie tra quelli; senza gruppi si sceglie tra tutti, come prima.
- **Gruppi di lavoro** modificabili anche dalla pagina Persone esterne (nome, colore, aggiunta e rimozione), oltre che dalle Impostazioni.
- Chi si aggiunge dal sito con un'email già in rubrica non può più cambiare il nome di quella persona.

## 1.13.0 — 2026-12-23
- **Elimina nota**: chi ha scritto una nota può eliminarla dal pannello, dallo stesso browser con cui l'ha scritta (come «Modifica»). Per confermare deve scrivere una parola scelta a caso; la nota sparisce per sempre, con lo screenshot e le proprie risposte. Si può fare solo finché la nota è aperta e se non ha risposto nessun altro. Vale anche per il team, che dal pannello elimina solo le proprie note; tutte le altre si eliminano dalla bacheca, come prima.
- Quando è il plugin a rifiutare una richiesta (es. nota scritta da un altro) il pannello mostra il motivo vero invece di «la sessione potrebbe essere scaduta».

## 1.12.1 — 2026-11-25
- **Pagina tradotta dal browser**: se chi scrive la nota sta leggendo la pagina tradotta automaticamente da Chrome, la nota lo registra e lo mostra con l'etichetta «Tradotta dal browser in ES» nell'elenco, nella scheda della nota, in bacheca e nell'email della nuova nota. Così si capisce che testi e screenshot sono la traduzione del browser e non la versione del sito in quella lingua (es. la pagina italiana letta in spagnolo invece di quella in «/es/»). Le note già scritte non hanno questa informazione.

## 1.12.0 — 2026-11-25
- **WPML (lingue a cartelle, es. «/en/»)**: i link delle email («Apri la nota», «Note pronte», avvisi alle persone segnalate) e il pulsante «Apri la pagina nel punto della nota» in bacheca portano alla pagina nella lingua in cui è stata scritta la nota. Prima passavano da `home_url()`, che con WPML sostituiva la lingua del percorso con quella predefinita e apriva la pagina nella lingua sbagliata.
- **Contatore del pulsante «Note»**: il numero pieno sono le note aperte di questa pagina; quelle aperte nel resto del sito compaiono a parte come «+N» (si trovano nella scheda «Tutte»). Prima il numero era il totale del sito e su una pagina senza note l'elenco sembrava vuoto per errore, soprattutto con WPML, dove ogni lingua è una pagina diversa.
- **Lingua delle note** (siti WPML o Polylang): nella scheda «Tutte» ogni nota ha l'etichetta della lingua (IT, EN…), ricavata dalla cartella del percorso o da `?lang=`.

## 1.11.1 — 2026-11-13
- Se il server rifiuta una richiesta (401/403, di solito sessione WordPress scaduta) il pannello lo dice chiaramente invece di «Errore di rete»; nel cambio di stato il pulsante torna attivo per riprovare.

## 1.11.0 — 2026-10-31
- **Frecce ‹ ›** nella scheda della nota: si passa alla nota precedente o successiva dell'elenco (stessa tab «Pagina/Tutte», stessi filtri, stesso ordine), con la posizione (es. «2/6»). In «Tutte» una nota di un'altra pagina apre quella pagina.
- **Bozze conservate**: tornando a una nota si ritrovano la risposta non inviata, le persone scelte in «Segnala a» e, per il team, il modulo «In lavorazione/Risolta» aperto con persone e messaggio. Valgono finché la scheda del browser è aperta, anche cambiando pagina; si cancellano all'invio o con «Annulla».
- Tornando all'elenco con ← restano tab, filtro «Risolte» e punto di scorrimento; l'ultima nota aperta è evidenziata.

## 1.10.0 — 2026-10-29
- **Il team scrive come team**: chi è loggato in WordPress non sceglie più un gruppo del cliente; scrive con l'etichetta del team (Impostazioni → **Nome del team**, di base «DUNK»), con puntine nere e numero giallo. Anche le note del team già scritte passano a questa etichetta.
- **Gruppo predefinito «Cliente»**: un sito senza gruppi propri usa il gruppo «Cliente» (giallo, modificabile in Impostazioni). Con un solo gruppo il cliente non deve scegliere nulla e il filtro «Solo …» non compare; le note del cliente scritte prima dei gruppi risultano «Cliente».

## 1.9.2 — 2026-10-29
- Nel riquadro «Nuova nota» la casella dello screenshot si chiama «Cattura uno screenshot automatico» (non «Allega»): lo fa il plugin, non serve caricare un file.

## 1.9.1 — 2026-10-29
- Nel piede del pannello il logo DUNK è a sinistra e a destra compaiono il nome del plugin e la versione installata.

## 1.9.0 — 2026-10-29
- **«Chi sei?» una volta sola**: alla prima apertura del pannello si sceglie il proprio nome dall'elenco delle persone (non più un testo libero), poi il gruppo. Il browser lo ricorda; in cima al pannello «Scrivi come … · gruppo — Cambia». Nome e gruppo spariscono dai moduli di nota e risposta.
- **Non sono in elenco**: chi non c'è si aggiunge con nome, cognome ed email e può scrivere subito; resta «da confermare» finché il team non lo conferma o lo rifiuta in **Note cliente → Persone esterne** (avviso in bacheca, contatore nel menu, email al team). Anche le persone aggiunte dalla rubrica del pannello da chi non è nel team restano da confermare.
- **Filtri** sotto «Nuova nota», su una riga con il conteggio: «Risolte» (mostra anche le note risolte) e «Solo …» con il proprio gruppo, che mostra nell'elenco e sulla pagina solo le note del gruppo (il browser lo ricorda).
- **Niente invio con Invio**: i moduli partono solo dal pulsante, spento finché il testo è vuoto; nelle aree di testo Invio va a capo.
- Modulo di risposta più semplice: testo → «+ Segnala a qualcuno» (chiuso finché non lo apri) → Rispondi.
- Scheda della nota e risposte con la stessa intestazione: nome, gruppo, data, «Modifica» a destra; per il team i pulsanti di stato restano subito sotto la nota.

## 1.8.0 — 2026-10-29
- **Gruppi di lavoro** con colore (Impostazioni → Gruppi di lavoro): chi scrive sceglie il gruppo, la puntina sul sito e quella nello screenshot prendono il suo colore. Lo stato si vede da un segno: anello bianco per «In lavorazione», spunta verde per «Risolta».
- **Correzione di note e risposte** già inviate, solo finché la nota è aperta: chi le ha scritte dallo stesso browser, il team sempre. Il testo corretto è segnato «modificata».
- **Avviso alla chiusura**: mettendo una nota «In lavorazione» o «Risolta» il team sceglie chi avvisare via email tra le persone della rubrica (già proposti l'autore e chi era stato segnalato) e può aggiungere un messaggio. Prima l'email partiva solo verso chi era stato segnalato a mano, e di solito non arrivava a nessuno.
- Il campo nome suggerisce le persone della rubrica: così l'autore della nota è collegato alla sua email.
- **Screenshot** fatto nel momento del clic sull'elemento, non all'invio. Header fissi e menu sticky compaiono dove si vedevano: prima finivano fuori dall'immagine e lasciavano in alto una fascia vuota sempre uguale.
- Campi del riquadro «Nuova nota» con lo stesso stile del pannello.

## 1.7.0 — 2026-10-29
- Aggiornamenti da bacheca senza token: la repo del plugin ora è pubblica. Tolto il campo **Impostazioni → Aggiornamenti** e la costante `DUNK_NOTES_GITHUB_TOKEN`; il token salvato dalle versioni precedenti viene cancellato.
- Messaggi più chiari se GitHub limita le richieste o non trova la repo.

## 1.6.0 — 2026-10-28
- Lo screenshot delle nuove note mostra la puntina numerata (stessa forma e colori di quella sul sito) con la punta nel punto indicato dal cliente, al posto del cerchio: se le puntine si spostano, si capisce comunque a cosa si riferiva la nota. Le note già salvate restano com'erano.

## 1.5.2 — 2026-10-28
- Pagina «Novità»: registro delle versioni come elenco leggibile (versione e data in evidenza); se il plugin è aggiornato si legge il registro locale, e una risposta grezza di GitHub in cache non si vede più.

## 1.5.1 — 2026-10-28
- Fix: nella pagina «Novità» il registro delle versioni mostrava la risposta grezza di GitHub invece del testo.

## 1.5.0 — 2026-10-28
- Nuova impostazione «Posizione del pulsante»: lato (destra o sinistra) e distanza dal bordo basso, per non sovrapporsi ad altri widget fissi (Iubenda, chat).
- Il pannello delle note segue la posizione del pulsante.

## 1.4.0 — 2026-10-28
Aggiornamenti da sito a sito e registro delle novità.
- Il plugin si aggiorna dalla bacheca di WordPress (Plugin → «Aggiorna ora», anche automatico) leggendo l'ultimo tag `vX.Y.Z` della repo GitHub: niente più deploy per ogni nuova versione.
- Nuova voce **Note cliente → Novità**: versione installata e disponibile, «Controlla ora», registro delle versioni.
- Il registro compare anche nella scheda «Visualizza dettagli» del plugin (tab Changelog).
- Nuovo campo **Impostazioni → Aggiornamenti** per il token GitHub in sola lettura (oppure costante `DUNK_NOTES_GITHUB_TOKEN` in wp-config.php).
- Nei checkout git (sottomoduli di sviluppo) gli aggiornamenti da bacheca restano spenti.

## 1.3.0 — 2026-10-28
- Nuova impostazione «Dopo l'invio»: il pannello si chiude dopo l'invio di una risposta, così si può scegliere subito un'altra nota (attiva di default).

## 1.2.0 — 2026-10-28
Ancoraggio robusto delle note agli elementi della pagina.
- Alla nota si salvano, oltre al percorso CSS, l'impronta dell'elemento (tag, id, classi stabili, attributi, testo, antenati, fratelli) e un selettore semantico senza `nth-of-type`.
- Prima di posizionare la puntina il candidato è confrontato con l'impronta: se non combacia (es. si è tolto un elemento vicino e gli indici sono scalati) l'elemento si cerca per somiglianza; se non c'è più la nota resta «Elemento non trovato» con posizione approssimata, invece di finire su un altro elemento.
- Il team, aprendo una pagina, aggiorna l'ancoraggio delle note vecchie senza impronta e di quelle ritrovate altrove.

## 1.1.0 — 2026-10-28
Prima versione, estratta da un progetto cliente.
- Avviso «Note pronte» per pagina (una email agli utenti WordPress scelti), con riquadro nel pannello del cliente.
- Invio email via SMTP (es. MailerSend) con email di prova.
- Email HTML e pannello nello stile DUNK Tools (tema nero con dots).
- Rubrica «Persone esterne» (pannello e bacheca; rimozione solo admin) e segnalazione di note e risposte via email.
- Risposta del team facoltativa se la nota è «Risolta» o «In lavorazione».
- Fix: caratteri speciali nei testi, riga «Segnalata a» vuota.

## 1.0.0
Note del cliente sulle pagine dello staging: puntine, screenshot, risposte, stato, bacheca.
