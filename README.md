# Riviera Stays

PWA per presentare quattro case vacanze e indirizzare gli ospiti alle pagine Airbnb ufficiali.

## Pubblicazione GitHub Pages
1. Aprire Settings, quindi Pages.
2. In Build and deployment scegliere Deploy from a branch.
3. Selezionare branch main e cartella /(root), quindi Save.
4. URL atteso: https://luca3193.github.io/riviera-stays/

## Funzioni presenti
- Quattro schede alloggio con link Airbnb.
- Selezione date e numero ospiti con controllo di validità.
- Installazione PWA su dispositivi compatibili.
- Service worker e cache offline della pagina.

## Da completare
Questa versione iniziale non registra prenotazioni e non blocca date in modo condiviso. Per farlo occorre configurare un backend (es. Supabase) e sincronizzare i calendari Airbnb tramite iCal/API autorizzate. Le notifiche di viaggio richiedono un servizio push e il consenso degli utenti. Non inserire chiavi segrete nel codice pubblico GitHub Pages.
