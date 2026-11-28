---
name: genera-report-html
description: Scrive o corregge l'HTML di un report Genera (Company Profile, Candidate Report, Match Board, Match Insights, report OTIS) collegando ogni parte variabile ai dati dell'assessment. Usala quando hai l'elenco dei dati di un assessment (il JSON o il Markdown «Dati disponibili per i report») e un report da consegnare, o quando un file e' stato rifiutato dal contratto d'ingresso.
---

# Report HTML per Genera

Genera **non disegna niente e non sposta niente**. Il file che consegni e' il
report: ordine, riquadri, misure, caratteri e colori sono tuoi e restano
esattamente come li scrivi. Genera scrive i valori **soltanto** dove il file
glielo dice: dentro uno slot, in una variabile CSS, nei vertici di una forma, e
ripete un blocco una volta per riga di un insieme.

Quindi il lavoro e' sempre lo stesso: **impaginare il report, poi dichiarare su
ogni parte variabile da quale dato viene.**

## I due ingressi

1. **L'elenco dei dati dell'assessment.** Da Genera: pagina Assessment →
   «Dati disponibili per i report» → scarica il Markdown; oppure
   `GET /report-templates/data-keys?test_id=<id>`, che risponde JSON con
   `keys` (ogni voce: `source`, `key`, `label`, `numeric`) e `rows` (ogni
   voce: `source`, `label`, `fields`).
   **E' l'unica fonte delle chiavi.** Non inventarle, non dedurle, non
   copiarle da un altro assessment: una chiave che non esiste fa rifiutare
   il file.
2. **Il report.** Il PDF o l'HTML di progetto, oppure la descrizione delle
   pagine.

Se manca l'elenco dei dati, chiedilo prima di scrivere una riga: senza, ogni
`data-genera-source` e' un tentativo.

## Procedimento

1. **Leggi l'elenco** e tieni a portata le due liste: le chiavi (`source:key`,
   e se sono `numero` o `testo`) e gli insiemi ripetibili con i loro campi.
2. **Scorri il report pagina per pagina** e segna ogni cosa che cambia da un
   report all'altro: un numero, un nome, una data, una barra la cui lunghezza
   dipende da un punteggio, un paragrafo che cambia secondo la fascia, una
   tabella con una riga per voce.
3. **Per ciascuna, trova la chiave nell'elenco.** Se non c'e':
   - e' una **statistica** (media, massimo, conteggio, «in posizione N»)? Molte
     esistono gia' fra le chiavi `comparison:` — cerca `match.agg.`;
   - e' **testo redazionale** che dipende dai dati (la definizione di un valore,
     il testo di un polo, il nome di un profilo)? Cerca fra le chiavi
     `library:`, che sono testi gia' scritti scelti per chiave;
   - e' una **frase che cambia fra varianti** («Marcata | Media | Bassa»)?
     Scrivi tutte le varianti nel file e accendine una con
     `data-genera-when-slot` su un valore numerico;
   - altrimenti **dillo**, invece di inventare un nome di chiave. Un dato che
     Genera non ha va chiesto a chi sviluppa.
4. **Dichiara**, con gli attributi qui sotto.
5. **Fai la prova a vuoto** se hai accesso all'API:
   `POST /report-templates/html/check` con `{"source": "<l'html>"}`. Risponde
   200 con l'inventario, o 422 con **tutte** le violazioni in un colpo: le
   correggi in un giro. Senza API, ripassa la checklist in fondo.

## Il contratto d'ingresso (un file che lo viola non entra)

1. **Niente che gira**: nessun `<script>`, nessun attributo `on...`, nessun
   `javascript:`, nessun commento condizionale.
2. **Niente da fuori**: nessun `<link>`, nessun `@import`, nessun indirizzo
   `http(s)` negli attributi o nel CSS. Un indirizzo scritto dentro un
   paragrafo e' contenuto e va bene. **I caratteri vanno incorporati nel
   file** (`@font-face` con `src: url(data:font/woff2;base64,…)`): un carattere
   richiamato dalla rete non c'e' quando stampiamo, e il testo si sposta.
3. **Immagini dentro al file**, `data:`, solo PNG, JPEG o WEBP, sotto 2 MB
   l'una. **Mai SVG come immagine** (puo' portare codice); un SVG scritto
   in linea nel documento va bene.
4. **Un solo `<style>`, dentro `<head>`.**
5. **Struttura dichiarata**: pagine numerate da 1 senza salti, ogni `id`
   unico, ogni blocco con id ed etichetta, ogni forma a coordinate con scala,
   centro e raggio, ogni variabile legata davvero usata nel CSS (nel foglio di
   stile o in uno `style` in linea).
6. File sotto 8 MB.

## Lo scheletro

```html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <title>Company Profile</title>
  <style>
    @page { size: A4; margin: 0; }
    @font-face { font-family: "Report"; src: url(data:font/woff2;base64,…) format("woff2"); }
    .pagina { width: 210mm; height: 297mm; overflow: hidden; }
    .barra { width: calc(var(--punteggio) * 1%); }
  </style>
</head>
<body>
  <div data-genera-report="Company Profile" data-genera-kind="individuale">
    <section data-genera-page="1" class="pagina">
      <div data-genera-block="sintesi" data-genera-id="p1-sintesi"
           data-genera-label="Sintesi del profilo">
        …
      </div>
    </section>
  </div>
</body>
</html>
```

`data-genera-kind` e' `individuale` o `gruppo`. La pagina e' alta **297 mm
fissi**: Genera misura lo sforamento e lo riporta, ma non reimpagina — tienti
dentro.

## Gli attributi

### Un valore scritto

```html
<span data-genera-slot="nome_azienda"
      data-genera-source="field:company_name"
      data-genera-empty="—">Nome Azienda</span>
```

Il contenuto che scrivi e' il dato di esempio: Genera lo sostituisce.
`data-genera-empty` e' il testo di ripiego quando il dato manca — mettilo
sempre, altrimenti lo slot resta vuoto in silenzio.

### Un valore in una variabile CSS

```html
<div class="barra" data-genera-slot="punteggio_rispetto"
     data-genera-bind="punteggio_rispetto:--punteggio"
     data-genera-source="metric:match_culture_value_08">75</div>
```

`data-genera-bind="<slot>:--<variabile>"`. La variabile riceve il valore
**grezzo**, non formattato: i conti del tuo CSS funzionano contro la scala che
dichiari tu. **Solo una chiave `numero`** puo' alimentare una variabile:
l'elenco dei dati dice quali lo sono.

### Una variante accesa da un valore

```html
<p data-genera-when-slot="match_globale" data-genera-when="60-100">Match alto…</p>
<p data-genera-when-slot="match_globale" data-genera-when="40-59">Match medio…</p>
<p data-genera-when-slot="match_globale" data-genera-when="0-39">Match basso…</p>
```

Gli intervalli non si rovesciano e sono numerici. Scrivi **tutte** le varianti:
la scelta la fa il valore, i testi sono tuoi.

### I vertici di una forma (radar)

```html
<polygon data-genera-points="v1 v2 v3 v4 v5 v6 v7 v8"
         data-genera-scale="0-1" data-genera-center="150,150" data-genera-radius="120"
         points="150,30 …" />
```

Primo vertice a ore 12, poi in senso orario, equispaziati; la frazione del
raggio e' `(valore - minimo) / (massimo - minimo)`. E' l'unica cosa che Genera
calcola, perche' il CSS non fa trigonometria. Un vertice senza valore **non
diventa zero**: la forma non si disegna affatto, e il fatto finisce nelle note.
Una forma a coordinate **non si puo' mettere dentro un blocco ripetuto**.

### Un blocco ripetuto

```html
<tr data-genera-repeat="comparison:items.expectations?fit=alto&sort=-gap"
    data-genera-repeat-max="8" data-genera-id="voci-alto" data-genera-label="Voci FIT alto">
  <td data-genera-slot="voce" data-genera-source="row:voice">Ritmo di lavoro</td>
  <td data-genera-slot="fit" data-genera-source="row:fit">alto</td>
</tr>
```

L'elemento che porta `data-genera-repeat` e' il modello della riga; gli slot
dentro chiedono un campo della riga con `row:<campo>`, e **non sono slot del
documento** (non si collegano a mano). Filtro e ordine li dichiari tu, con i
campi che l'insieme ha davvero: `?fit=alto,medio`, `?weight=2`, `?sort=-gap`,
`?pair=<nome>`. Un `-` davanti al nome inverte l'ordine.

«Priorita' alta», «trovano riscontro», «i tre piu' distanti» sono **tue**
definizioni e si scrivono come filtro: Genera non le inventa.

Se l'insieme non ha dati, resta il tuo modello e il fatto va nelle note; se ha
zero righe che soddisfano il filtro, non si stampa nulla. Sono due casi
distinti di proposito.

### Un testo che si corregge da Genera

```html
<p data-genera-text data-genera-id="p1-intro">Testo redazionale…</p>
```

Serve per i paragrafi che chi gestisce i report deve poter correggere senza
riconsegnare il file. Richiede un `id` e **non si puo' mettere dentro un blocco
ripetuto**.

## Le sei sorgenti

| Sorgente | Che cos'e' | Esempio |
|---|---|---|
| `metric:` | un punteggio dell'assessment | `metric:match_culture_value_05` |
| `field:` | un dato di contesto | `field:company_name`, `field:report_date` |
| `selector:` | una lettura derivata (il fattore piu' importante, l'attendibilita') | `selector:otis.most_felt` |
| `comparison:` | un dato del confronto MATCH, comprese le statistiche | `comparison:match.item.values.03.fit`, `comparison:match.agg.candidates.mean(percent)` |
| `library:` | un testo gia' scritto, scelto **da te** per chiave | `library:values.autonomia.organizational_meaning` |
| `profile:` | una lettura del profilo dell'azienda | `profile:sharpness`, `profile:values.rank(1).name`, `profile:gap.delta` |

Due forme dell'attributo: `data-genera-source="<sorgente>:<chiave>"` vale per
lo slot dichiarato su quell'elemento; `data-genera-source="<slot>=<sorgente>:<chiave>"`
lo nomina, e serve dove un elemento dichiara piu' slot (i vertici di una forma).
Piu' dichiarazioni si separano con uno spazio.

Lo stesso slot non puo' avere due sorgenti diverse. Lo stesso slot in due ruoli
sullo stesso elemento (testo e variabile) resta uno: la forma breve basta.

### Le varianti: quando la frase cambia forma

Alcune letture non danno un numero ne' un nome: danno **uno fra pochi esiti**.
La nitidezza del profilo (marcata, media, bassa, non attendibile); il
baricentro (nove combinazioni dei due assi); la forma del distacco (netto, un
solo valore sopra, uno solo sotto, non netto). Per ognuna hai due strade.

**Se il testo e' solo tuo** — la frase cambia forma, non solo parole — chiedi
il **numero** dell'esito e scrivi tutte le varianti nel file, accendendole con
`data-genera-when`:

```html
<span data-genera-slot="forma" data-genera-bind="forma:--forma"
      data-genera-source="forma=profile:code.gap_shape">1</span>
<p data-genera-when-slot="forma" data-genera-when="1-1">I primi <span …>tre</span> valori definiscono il profilo…</p>
<p data-genera-when-slot="forma" data-genera-when="2-2">Il primo valore definisce il profilo…</p>
<p data-genera-when-slot="forma" data-genera-when="4-4">I punteggi scendono in modo graduale…</p>
```

I numeri sono stabili: 1, 2, 3, 4 nell'ordine dell'elenco dei dati. Non
cambiano con una versione nuova delle soglie, cosi' un file consegnato continua
a ramificare giusto.

**Se il testo e' gia' scritto** — una frase completa per ogni esito, senza
segnaposto dentro — chiedi direttamente il testo dell'esito:

```html
<p data-genera-slot="nitidezza" data-genera-source="profile:text.sharpness.reading"
   data-genera-empty="Nitidezza non disponibile.">Gerarchia netta: …</p>
```

Qui l'elemento della libreria **lo scelgono i dati**, non tu: non scrivi la
chiave dell'esito. Il vantaggio e' che quel testo si corregge dentro Genera
senza riconsegnare il file.

Quali letture hanno i testi e quali solo il numero lo dice l'elenco dei dati.
Chiedere un testo a una lettura che non ce l'ha e' rifiutato **spiegando
perche'**: le sue frasi contengono segnaposto, quindi le componi tu.

### Una riga per ogni valore, polo, orientamento, regola

Oltre alle righe del confronto, i blocchi ripetuti hanno gli insiemi del
profilo dell'azienda, e ogni riga porta **il dato e il suo testo insieme**:

```html
<li data-genera-repeat="profile:values?level=fondamentale&sort=-score"
    data-genera-repeat-max="5" data-genera-id="valori" data-genera-label="Valori guida">
  <h4 data-genera-slot="nome" data-genera-source="row:name">Autonomia</h4>
  <span data-genera-slot="punteggio" data-genera-source="row:score">0,62</span>
  <p data-genera-slot="significato" data-genera-source="row:organizational_meaning">…</p>
</li>
```

Gli insiemi: `profile:values`, `profile:poles` (le Attese),
`profile:neurocompasses`, `profile:unchosen` (le Attese mai scelte),
`profile:orientations`, `profile:coherences`, `profile:tensions`,
`profile:promise`, `profile:background`, `profile:untested`,
`profile:key_dimension_poles`, e `library:<nome>` per una libreria intera. I
campi sono quelli del dato piu' **tutti** quelli della libreria
corrispondente.

`profile:` e' il profilo del **soggetto del report**: l'azienda nel Company
Profile, il candidato nel Candidate Report. Le chiavi non cambiano. Nelle
Neurobussole® l'edizione la scegli tu col campo: `row:resource_company` oppure
`row:resource_candidate`.

**Coerenze e tensioni non accettano opzioni**: il loro ordine e il massimo di
cinque li prescrive la specifica, non il file. Puoi chiederne meno con
`data-genera-repeat-max`, non di piu'.

### Una frase da un elenco: `join`

Un elenco dentro una frase — «mette al centro Cura, Rispetto e Autonomia» —
**non si fa con tre slot e le virgole scritte nel testo**: con due elementi
resterebbe «Cura,  e .». Si chiede l'elenco gia' unito, con la stessa
grammatica dei blocchi ripetuti:

```html
<p>Un'organizzazione che mette al centro
  <span data-genera-slot="valori" data-genera-empty="—"
        data-genera-source="profile:join.values.one_sentence_fragment?sort=-score&max=3">le
    persone, il risultato e l'apertura</span>.</p>
```

`profile:join.<insieme>.<campo>?<filtri>&max=N`: lo stesso insieme di un
blocco ripetuto, con gli stessi filtri e lo stesso ordinamento, unito con la
virgola e la «e». `max` prende il posto di `data-genera-repeat-max`.

- Con due elementi esce «A e B», con uno «A»: **l'elenco si accorcia da solo**.
- Un elemento senza dato si salta; nessun elemento e lo slot resta vuoto col
  suo `data-genera-empty`.
- Una prosa e' **sempre testo**: non puo' alimentare una variabile, una
  variante o un vertice.

Dove serve un numero scritto in lettere («i primi cinque valori»), chiedilo
cosi': `profile:gap.above_count_words`, `profile:gap.below_count_words`.

## Checklist prima di consegnare

- [ ] Ogni parte che cambia ha il suo `data-genera-slot` e il suo
      `data-genera-source`; tutto il resto e' fisso.
- [ ] Ogni chiave viene **dall'elenco dei dati**, copiata, non ricostruita.
- [ ] Dove la frase cambia forma: una variante per esito, accesa da
      `code.<lettura>`; dove il testo e' uno per esito: `text.<lettura>.<campo>`.
- [ ] Ogni slot legato a una variabile, a una variante o a un vertice usa una
      chiave `numero`.
- [ ] Ogni slot ha `data-genera-empty`.
- [ ] Nessuno script, nessun `on...`, nessun indirizzo esterno, nessun
      `<link>`, nessun `@import`.
- [ ] Caratteri incorporati in `data:`; immagini in `data:`, PNG/JPEG/WEBP.
- [ ] Un solo `<style>`, in `<head>`.
- [ ] Pagine da 1 in su senza salti; `id` unici; ogni blocco con id ed
      etichetta.
- [ ] Ogni forma a coordinate ha scala, centro e raggio; nessuna dentro un
      blocco ripetuto.
- [ ] Nessun `data-genera-text` dentro un blocco ripetuto.
- [ ] Il contenuto di ogni pagina sta dentro i 297 mm.
- [ ] Prova a vuoto superata (`POST /report-templates/html/check`), se hai
      l'API.

## Cose da non fare

- Non inventare chiavi, nomi di campo o nomi di insiemi: se non sono
  nell'elenco, dillo.
- Non chiedere a Genera di decidere un ordine, una soglia o una selezione: si
  dichiarano nel file.
- Non riempire un dato mancante con uno zero o un trattino scritto a mano: usa
  `data-genera-empty`, cosi' il fatto resta distinguibile.
- Non contare sui caratteri di sistema: il risultato dipende da dove si stampa.
- Non usare un SVG come immagine `data:`; disegnalo in linea.
- Non scrivere due volte lo stesso `id`.
- Non ramificare su un testo: `data-genera-when` confronta numeri, quindi per
  una variante serve `code.<lettura>`.
- Non scrivere nel file un testo che Genera ha gia' come dato: chiedilo con
  `library:` o `text.<lettura>.<campo>`, cosi' si corregge senza riconsegna.
