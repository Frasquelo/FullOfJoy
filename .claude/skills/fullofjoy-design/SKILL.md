---
name: fullofjoy-design
description: Regole di design e di scrittura del sito FullOfJoy. Usala prima di creare o modificare qualsiasi pagina, sezione, CSS o testo del sito, per restare nello stile editoriale e premium ed evitare l'aspetto da sito generato con l'AI.
---

# Stile FullOfJoy

Prima di toccare HTML, CSS o testi del sito leggi `guida-stile.md` in questa cartella (la guida completa) e `design.md` nella radice. I valori stanno in `css/tokens.css`: usa sempre i token, mai colori o misure scritti a mano.

## Le regole che non si discutono

1. **Zero coercizione** ha il posto più forte: titolo e promessa della hero, banda verde `color-field`. ENCI e FISC piccoli e subordinati.
2. **Hero = foto dei sei cani** sul campo scuro (`color-ground`), lungo il bordo inferiore. Le Tre Cime di Lavaredo altrove.
3. **Un solo percorso:** incontro conoscitivo (modulo o WhatsApp). Un bottone primario per schermata. Niente link all'app di prenotazione.
4. **Palette:** carta `color-paper`, inchiostro `color-ink`, verde `color-accent` sotto il 10% della pagina, una sola banda `color-field` per pagina. Mai #fff, #000, gradienti o colori nuovi.
5. **Contrasti AA:** testo normale 4,5:1. Su `color-paper-2` il verde testo usa `color-accent-text` (proposto: oklch(48% 0.105 156)), non `color-accent` (4,23). Sulla banda verde il testo piccolo usa `color-on-ground` o `color-on-field-muted` (proposto: oklch(86% 0.02 150)), mai `color-on-ground-muted` (3,7). Se aggiungi un colore, calcola il rapporto prima.
6. **Font:** Besley 600 per titoli, righe-link, FAQ, numeri e prezzi; Public Sans 400/600 per il resto. Fraunces, Inter, Poppins e Caveat Brush ritirati.
7. **Layout:** griglia 12 colonne, composizioni asimmetriche (4–5 + 6–7 colonne), 120px tra sezioni, filetti da 1px invece di card, raggio 4px, nessuna ombra. Ogni sezione cambia composizione.
8. **Foto vere** di FullOfJoy, cornici 4px, rapporti 4:5, 4:3, 2:3, didascalia breve. Mai stock o immagini generate.
9. **Movimento fermo:** niente animazioni di ingresso; al passaggio cambia colore e la freccia si sposta di 6px.
10. **Testi:** seconda persona, frasi brevi e concrete, microtipografia italiana (’ « » o “ ”, `40&nbsp;€`, trattino breve con spazi). Nessuna cifra, recensione, citazione o logo inventati.

## Mai (segni del sito "fatto con l'AI")

Gradienti viola-blu o testo sfumato · blob e sfondi sfocati · tre card uguali con icona in un cerchio · emoji decorative · callout con bordo colorato a sinistra · ombre morbide e angoli molto arrotondati, vetro smerigliato · eyebrow in maiuscolo spaziato sopra ogni titolo · pillole-badge sopra la hero · tutto centrato o zig-zag foto-testo ripetuto · contatori e testimonianze inventati · stock e immagini generate · animazioni su ogni blocco · triadi di aggettivi, "non solo X ma anche Y", "esperienza unica", "a 360 gradi", "viaggio", "passione", domande retoriche in apertura, "Il risultato? …", "Scopri di più", "Inizia ora".

## Prima di consegnare

Ripassa la checklist della sezione 10 di `guida-stile.md` e dichiara nel messaggio quali punti hai verificato. Non cambiare il sito pubblicato senza l'ok di Fili.
