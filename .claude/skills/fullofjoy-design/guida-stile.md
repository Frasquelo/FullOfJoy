# FullOfJoy

Guida di stile del sito fullofjoy.it (ASD Full Of Joy, educazione cinofila a Podenzano). Ricavata dal sito attuale (repo Frasquelo/FullOfJoy, main@90ce158, 7 dicembre 2026) e portata a livello premium. Vale per chiunque metta mano al sito: persone, grafici e Claude.

L'idea in una riga: **una rivista seria su cani e persone, scritta da chi ci lavora ogni giorno.** Carta calda, inchiostro verde scuro, un serif con carattere, fotografie vere. Niente che sembri un modello scaricato o un sito generato in automatico.

## 1. Posizionamento visivo

- **Zero coercizione** ha il posto più forte della pagina: titolo e promessa della hero, la banda verde piena. Tutto il resto viene dopo.
- **La foto dei sei cani è la hero.** Campo scuro in alto, i cani lungo il bordo inferiore, accesi una volta sola sul primo schermo. Le Tre Cime di Lavaredo vanno altrove, mai in hero.
- Qualifiche ENCI e FISC: piccole e subordinate (la lista in `color-muted` nella sezione di Silvia). Mai badge, mai loghi in fila.
- Un solo percorso di conversione: l'**incontro conoscitivo** (modulo o WhatsApp). Nessun link all'app di prenotazione in questa versione.
- Tono: caldo ma premium. Calore dalle foto e dalle parole, non da colori vivaci o decorazioni.

## 2. Palette

Sette ruoli, un solo colore di marca. Il verde è un accento: occupa poco spazio e per questo conta.

| Ruolo | Token | Valore | Dove |
| --- | --- | --- | --- |
| Carta | `color-paper` | #f8f7ee | Fondo di tutte le pagine |
| Carta 2 | `color-paper-2` | #ebefe3 | Sezioni alternate, callout |
| Inchiostro | `color-ink` | #192821 | Titoli e testo |
| Inchiostro 2 | `color-ink-2` | #38463f | Lead, testo secondario |
| Grigio | `color-muted` | #515f58 | Note, didascalie, qualifiche |
| Verde | `color-accent` | #297f51 | Bottone primario, frecce, sottolineature |
| Campo scuro | `color-ground` | #07150d | Hero, metodo, footer |
| Verde chiaro | `color-accent-bright` | #9be8b8 | Accento sul campo scuro |
| Banda verde | `color-field` | #18623c | Solo la sezione del morso senza coercizione |

Proporzioni su una pagina tipo: circa 70% carta, 20% campo scuro, 10% verde (bottoni, banda, dettagli). Se il verde supera questa quota la pagina diventa un volantino.

Regole:
- Mai bianco puro (#fff) né nero puro (#000). La carta è calda, l'inchiostro è verde scurissimo.
- Una sola banda `color-field` per pagina. Una o due sezioni `color-ground` per pagina (hero e footer contano).
- WhatsApp non ha il suo verde: è un bottone secondario come gli altri.
- Niente gradienti, niente colori nuovi. Un colore in più si aggiunge qui prima che nel CSS.

### Contrasti verificati (WCAG 2.2 AA)

Calcolati dai valori OKLCH di `css/tokens.css`. AA chiede 4,5:1 per il testo normale, 3:1 per testo da 24px in su (o 19px grassetto), bordi dei controlli e anelli di focus.

| Testo | Fondo | Rapporto | Esito |
| --- | --- | --- | --- |
| ink | paper | 14,3 | AAA |
| ink | paper-2 | 13,2 | AAA |
| ink-2 | paper | 9,2 | AAA |
| muted | paper | 6,3 | AA |
| muted | paper-3 | 5,1 | AA |
| accent (link verdi) | paper | 4,59 | AA, al limite |
| accent | paper-2 | **4,23** | **Non passa** per testo piccolo |
| accent-ink su bottone accent | | 4,67 | AA |
| focus | paper | 4,52 | AA |
| on-ground | ground | 16,2 | AAA |
| on-ground-muted | ground | 9,4 | AAA |
| accent-bright | ground | 13,0 | AAA |
| on-ground | field | 6,4 | AA |
| accent-bright | field | 5,2 | AA |
| on-ground-muted | field | **3,7** | **Non passa** per testo piccolo |
| error | paper | 5,6 | AA |

Due correzioni proposte (non ancora applicate al sito):
1. **`color-accent-text` = oklch(48% 0.105 156), #1a6f44.** Per link verdi, eyebrow e testo verde piccolo su qualsiasi carta: 5,8 su paper, 5,3 su paper-2, 4,7 su paper-3. Oggi le classi `.eyebrow`, `.prose a`, `.callout a` usano `color-accent`, che sulle sezioni alternate scende a 4,23.
2. **`color-on-field-muted` = oklch(86% 0.02 150), #c8d5ca.** Per la nota piccola nella banda verde (`.firma__note` in home, oggi a 3,7:1): sale a 4,9:1.

Il filetto `color-rule` (1,5:1) è decorativo: non può essere l'unico bordo di un campo modulo o di un bottone. Campi e bottoni secondari usano `color-ink-2` o `color-muted` come bordo.

## 3. Tipografia

Due famiglie, entrambe variabili, con licenza libera (SIL OFL) e servite dal sito (niente Google Fonts esterni).

- **Besley**, peso 600, per titoli, righe-link, domande FAQ, numeri dei passi, prezzi, promessa. Serif robusto di stile Clarendon: dà il carattere solido e caldo da club. Variabile 400–900; usare solo 600 (e al massimo 700 per i numeri grandi).
- **Public Sans**, 400 e 600, per tutto il resto. Numeri tabulari (`.num`) nei prezzi e negli orari.
- Scelta del 7 dicembre 2026. Fraunces, Inter, Poppins e Caveat Brush sono **ritirati**: i file restano in `assets/fonts` ma il sito non li carica.

Scala (desktop, i clamp scendono da soli su telefono):

| Stile | Font | Dimensione | Interlinea |
| --- | --- | --- | --- |
| display (h1) | Besley 600 | 44→84px | 1,05 |
| section (h2) | Besley 600 | 32→56px | 1,05 |
| title (h3) | Besley 600 | 20→26px | 1,2 |
| lead | Public Sans 400 | 18→22px | 1,45 |
| body | Public Sans 400 | 16px | 1,55 |
| small / note | Public Sans 400 | 14px | 1,5 |

Regole:
- Tracking dei titoli −0,02em; testo a 0. Mai testo tutto maiuscolo spaziato (le "eyebrow" urlate).
- Righe di testo tra 45 e 65 caratteri (`max-width: 65ch`), lead fino a 54ch, titoli `text-wrap: balance`.
- Un solo peso per il grassetto (600). Niente corsivo decorativo, niente frasi intere in grassetto.
- Gerarchia con dimensione e spazio, non con colore: un titolo non diventa verde per farsi notare.

### Microtipografia italiana

È il dettaglio che separa un sito curato da uno generato.
- Apostrofo e virgolette tipografiche: ’ “ ” oppure « » (sceglierne uno e tenerlo). Mai ' e " dritti nel testo visibile.
- Trattino breve con spazi ( – ) per gli incisi, trattino lungo — evitato. Intervalli senza spazi: 9–12.
- Prezzi: `40 €` con spazio unificatore (`40&nbsp;€`), nessun ",00".
- Orari: `18:30`. Date: `7 dicembre 2026`.
- Spazio unificatore prima di parole brevi a fine riga nei titoli ("a&nbsp;Podenzano") quando il titolo va a capo male.

## 4. Layout

- Griglia a 12 colonne, contenitore 1440px, gutter 64px (24 tablet, 16 telefono), colonne a 32px.
- Composizioni **asimmetriche**: titolo su 4–5 colonne, contenuto su 6–7, con una colonna vuota in mezzo. Mai tutto centrato.
- Ritmo verticale generoso: 120px tra sezioni su desktop. Lo spazio vuoto è il lusso più economico che c'è.
- **Filetti, non card.** Le liste si separano con righe da 1px (`color-rule`), non con riquadri con ombra. `--shadow-card: none` resta così.
- Raggi quasi squadrati (4px). Pillola solo per bottoni, social e avatar.
- Ogni sezione cambia composizione rispetto alla precedente (righe, griglia di foto, passi, split, FAQ). Mai due sezioni di fila con lo stesso schema.
- Titolo di sezione e intestazione FAQ possono restare fissi (`position: sticky`) mentre la colonna destra scorre.

Sequenza della home, da tenere come riferimento per le pagine lunghe: hero Ledge sul campo scuro → righe "ti riconosci?" → griglia di quattro foto → passi del metodo sul campo scuro → banda verde del morso → Silvia e collaboratori → campo e recensioni → FAQ → frase di chiusura nel footer.

## 5. Fotografia

- Solo fotografie vere di FullOfJoy: cani, binomi, il campo di Podenzano. Mai stock, mai immagini generate.
- Cornici a 4px, rapporti fissi: 4:5 per i percorsi, 4:3 per scene e campo, 2:3 per ritratti. `object-fit: cover`, punto di interesse sul terzo superiore.
- Didascalie brevi in `color-muted`, 14px, sotto la foto: chi, cosa, dove ("Lavoro al manicotto, campo di Podenzano").
- Niente polaroid storte, nastro adesivo, bordi bianchi, filtri o sovrapposizioni colorate.
- Una foto forte per sezione batte quattro foto medie.

## 6. Componenti

- **Bottone primario:** pillola verde, alto 48px, testo Public Sans 600. Uno per vista. Sul campo scuro diventa `accent-bright` con testo `ground`.
- **Bottone secondario:** stessa pillola, solo filetto. WhatsApp è sempre secondario.
- **Riga-link:** frase in Besley 25px + freccia verde 24px che al passaggio si sposta di 6px.
- **Passi del metodo:** numero grande in Besley `accent-bright`, titolo, una riga di spiegazione, filetti tra i passi.
- **FAQ:** `details` con filetti, domanda in Besley, segno + / − verde a destra.
- **Promessa della hero:** filetto verde chiaro sopra, frase breve in Besley, una riga di spiegazione.
- **Link nel testo:** sottolineati, spessore 1–2px, scostamento 0,16–0,3em, colore `accent-text`.

Movimento: fermo. Nessuna animazione di ingresso, nessuno scorrimento parallasse. Al passaggio cambia il colore e la freccia si sposta di 6px, in 220ms. Con "riduci movimento" tutto è istantaneo.

## 7. Voce e testi

- Seconda persona, frasi brevi, parole concrete: il guinzaglio che tira, il richiamo al parco, il cucciolo che morde le mani.
- Si parla di quello che succede davvero nelle lezioni, non di "passione", "viaggio" o "mondo".
- Nessuna cifra, recensione, citazione o logo inventati. Le recensioni Google si linkano, non si copiano.
- Bottoni con verbo e oggetto: "Richiedi l'incontro conoscitivo", "Scrivici su WhatsApp". Mai "Scopri di più", "Inizia ora", "Clicca qui".

## 8. Cose da NON fare: i segni del sito "fatto con l'AI"

Visivi:
1. Gradienti viola-blu, testo sfumato, sfondi con macchie colorate sfocate (blob, aurora, mesh).
2. Griglie di tre card uguali con icona in un cerchio colorato, titolo e due righe ("Perché sceglierci").
3. Emoji o icone generiche come decorazione di titoli e liste (✨ 🚀 ✅ 🐾).
4. Riquadri con bordo colorato a sinistra per evidenziare (callout "a barra").
5. Ombre morbide e angoli molto arrotondati su ogni elemento; effetto vetro smerigliato.
6. Eyebrow in maiuscolo spaziato sopra ogni titolo ("I NOSTRI SERVIZI").
7. Pillole-badge sopra il titolo della hero ("Nuovo", "Il n.1 a Piacenza").
8. Tutto centrato, sezioni tutte uguali, zig-zag foto-testo ripetuto all'infinito.
9. Contatori inventati ("500+ cani felici", "98% di successo") e testimonianze senza nome.
10. Illustrazioni o foto generate, stock di cani da catalogo, mockup di telefoni.
11. Animazioni di ingresso su ogni blocco, cursori personalizzati, effetti al passaggio vistosi.
12. Una sola famiglia sans per tutto (Inter, Poppins, DM Sans ovunque): piatto e anonimo.

Nei testi:
1. Triadi automatiche ("semplice, veloce ed efficace"), "non solo X, ma anche Y".
2. Parole gonfie: "esperienza unica", "a 360 gradi", "su misura" ripetuto, "eccellenza", "rivoluzionario", "viaggio", "mondo".
3. Domande retoriche a raffica come apertura di ogni sezione.
4. Trattini lunghi ovunque e due punti drammatici ("Il risultato? Un cane felice.").
5. Titoli che non dicono niente ("Benvenuti in FullOfJoy", "La nostra filosofia").

### Da rivedere nel sito attuale

Elementi ereditati dal vecchio stile che toccano questi divieti. Nessuno è stato cambiato: sono da decidere.
- `.callout` nelle pagine interne usa il bordo verde a sinistra (punto 4): meglio un filetto sopra e sotto, o il solo fondo `paper-2`.
- `.svc-item__icon` e `.principle i.ph` mettono icone in quadrati colorati (punto 2) in due pagine.
- `.eyebrow` sopra i titoli delle pagine interne: va bene se rara e in minuscolo, come ora; da non moltiplicare.
- I due contrasti che non passano (sezione 2).

## 9. Il livello "super"

Cosa porta il sito da curato a premium, senza cambiarne il carattere:
1. **Foto prima di tutto.** Un servizio fotografico vero (fase 2) a luce naturale, stessi toni caldi, con almeno una foto a tutta larghezza per pagina interna. È l'investimento che rende di più.
2. **Una frase per sezione.** Ogni sezione dice una cosa sola, con un titolo che si capisce senza leggere il resto.
3. **Meno sezioni.** Le pagine interne stanno meglio con quattro o cinque blocchi forti che con nove deboli.
4. **Microtipografia corretta** in tutto il sito (sezione 3): virgolette, apostrofi, spazi unificatori.
5. **Numeri dei passi e prezzi in Besley** grandi, come in home: danno un ritmo da rivista.
6. **Didascalie a tutte le foto.** Raccontano il luogo e il cane, e fanno sentire la realtà del lavoro.
7. **Dettagli di stato:** focus visibile ovunque, campi modulo con bordo leggibile, messaggi di errore in italiano semplice.

## 10. Controllo prima di pubblicare

- [ ] Zero coercizione è la prima cosa che si legge?
- [ ] Un solo bottone primario per schermata, e porta all'incontro conoscitivo?
- [ ] Solo i colori di questa pagina, verde sotto il 10%?
- [ ] Tutti i testi passano i contrasti della tabella?
- [ ] Solo Besley e Public Sans, titoli a 600?
- [ ] Nessuna voce della lista "Da NON fare"?
- [ ] Foto vere, con didascalia?
- [ ] Virgolette e apostrofi tipografici, prezzi con spazio unificatore?
- [ ] Nessuna cifra, recensione o logo inventati?
- [ ] Funziona a 375px di larghezza e con la tastiera?

## Fonti

`css/tokens.css` resta la fonte di verità dei valori; `design.md` nel repo riassume il sistema. Le due proposte di colore (`color-accent-text`, `color-on-field-muted`) sono in questa guida ma non ancora nel CSS.
