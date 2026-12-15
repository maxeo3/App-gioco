# Giochi

- 🍕 **Pizzeria Tycoon**: `index.html` (questa pagina)
- 🏝️ **L'isola del naufragio**: cartella [`isola`](isola/README.md)
- 📞 **Squillo! Tycoon dei telefoni**: cartella [`telefoni`](telefoni/README.md)

# 🍕 Pizzeria Tycoon

Gioco gestionale in stile cartoon pensato per il telefono. Tutto in un solo file: apri `index.html` nel browser.

## Come si gioca
1. Tocca una pizza in basso per infornarla (servono gli ingredienti).
2. Quando è cotta finisce sul bancone: toccala per servirla al cliente che l'ha ordinata.
3. Reinvesti gli incassi: Dispensa (ingredienti), Migliora (forni, locale, prezzi), Staff (pizzaiolo, cameriere, manager), Ricette.

Ogni giornata dura 2 minuti e si chiude con un riepilogo e il pagamento degli stipendi. Poi la pizzeria resta chiusa finché non premi "Apri il giorno": è il momento per comprare ingredienti, migliorie, staff e ricette.

Il pulsante 📣 **Chiama** (in alto a destra) fa arrivare subito un cliente, se c'è posto in coda; poi va in ricarica per 4 secondi. Il miglioramento 📰 **Volantinaggio** accorcia la ricarica di 0,6 secondi per livello, fino a 1 secondo al livello 5.

Le pizze pronte sul bancone si freddano dopo 14 secondi (di più con lo Scaldavivande) e vanno buttate: non conviene prepararle in anticipo. Con un pizzaiolo e un cameriere la pizzeria guadagna anche ad app chiusa (fino a 2 ore). I progressi si salvano in automatico nel browser.

## Sedi
Dal pulsante 🏙️ **Sedi** puoi aprire pizzerie in altri quartieri, ognuno con clienti diversi:

| Quartiere | Costo | Carattere |
|---|---|---|
| ⛲ Centro storico | – | Equilibrato |
| ⚓ Porto | €800 | Tanti clienti, poca pazienza |
| 🎓 Università | €2.000 | Tantissimi clienti, molto attenti ai prezzi |
| 🌳 Collina | €4.500 | Pochi clienti, pazienti e generosi |
| 🚉 Stazione | €9.000 | Un fiume di clienti, pochissima pazienza |
| 🏖️ Lungomare | €18.000 | Turisti che spendono tanto |

Ogni sede ha forni, miglioramenti, staff, dispensa, prezzi e stelle propri; le ricette valgono ovunque. Ogni giorno lavori in una sede (la scegli a pizzeria chiusa); le altre incassano da sole se hanno almeno un pizzaiolo e un cameriere. Gli stipendi di tutte le sedi si pagano a fine giornata.

## Obiettivi, trofei e recensioni
- 🏆 (in alto a sinistra nella sala): 20 obiettivi con barra di avanzamento. Ognuno, una volta completato, dà un trofeo (🥉 🥈 🥇) e un premio in denaro.
- ⭐ (tocca le stelle in alto): ogni cliente lascia una recensione con le stelle e il motivo, positivo o negativo (servizio veloce, attesa lunga, cliente andato via, prezzi alti o convenienti, ingredienti di qualità, critico). Vedi i motivi della giornata con un consiglio per migliorare e le ultime 30 recensioni. Il riepilogo di fine giornata mostra i motivi principali.
