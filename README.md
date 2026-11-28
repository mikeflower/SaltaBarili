# Salta Barili

Un piccolo gioco a scorrimento che gira nel browser: un gorilla corre su un molo al tramonto, salta i barili che rotolano e si abbassa sotto quelli che volano.

## Come giocare

Una volta attivato GitHub Pages (vedi sotto), il gioco è all'indirizzo:

https://mikeflower.github.io/SaltaBarili/

Si può anche scaricare `index.html` e aprirlo con un doppio clic: tutto il gioco sta in quel file.

## Comandi

| Tasto | Azione |
| --- | --- |
| ← → | indietro e avanti |
| ↑ | salto; premuto di nuovo in aria, doppio salto |
| ↓ | ti abbassi, oppure scendi più in fretta durante il salto |
| P | pausa |
| M | suono sì/no |

Su telefono e tablet c'è un joystick sotto il gioco: trascina il pomello di lato per muoverti, in su per saltare (riportalo al centro e spingilo di nuovo in su per il doppio salto), in giù per abbassarti.

## Cosa c'è nel gioco

- Tre vite, con qualche istante di invulnerabilità dopo ogni colpo.
- Ostacoli che si aggiungono man mano: barili che rotolano, barili volanti, barili che rimbalzano, gabbiani in picchiata, pile di casse da superare col doppio salto.
- Banane da raccogliere a tre altezze.
- Poteri: lo scudo regge un urto, la carica fa sfondare tutto per 5 secondi.
- Il cielo passa da tramonto a notte, alba e giorno. Ogni tanto arrivano pioggia o nebbia.
- Effetti sonori generati dal browser, senza file audio.
- Il record resta salvato nel browser.

## Pubblicare con GitHub Pages

1. Nel repository apri **Settings → Pages**.
2. In **Build and deployment** scegli **Source: Deploy from a branch**.
3. Seleziona il ramo `main` e la cartella `/ (root)`, poi **Save**.

Dopo un paio di minuti il gioco è online all'indirizzo indicato sopra.

## Crediti

La grafica è disegnata dal codice su un canvas 2D, senza immagini né librerie. I caratteri Bungee e DM Sans arrivano da Google Fonts (licenza SIL Open Font License).
