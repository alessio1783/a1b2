![a1 b2. Say less.](assets/banner.png)

# a1b2

*[Read it in English](README.md)*

Claude Code ti chiede una cosa alla volta, con opzioni numerate. Tu rispondi `a1 b2` e il lavoro va avanti.

![Claude racconta una modifica finita in poche righe, poi chiede due decisioni con opzioni numerate. La risposta scritta sotto è «a1 b2» e le due opzioni scelte si accendono.](assets/demo.it.svg)

Il plugin è scritto in inglese, ma Claude ti risponde nella tua lingua.

## Installazione

In Claude Code:

```
/plugin marketplace add alessio1783/a1b2
/plugin install a1b2@a1b2
```

Apri una sessione nuova e lancia `/a1b2:setup`. Salva le tue scelte in una riga del tuo `CLAUDE.md`, dopo il tuo permesso. Se lo salti, valgono le scelte predefinite.

## Perché esiste

Nasce da mesi di lavoro quotidiano su un grosso gestionale. Claude sbagliava di rado il codice. Sbagliava spesso il modo di dire le cose, e una risposta tornava sempre: «non ho capito».

Per questo sono regole sulla conversazione, non sul codice. Tu dirigi e Claude esegue. Sai sempre cosa è cambiato, cosa devi fare tu e cosa resta aperto.

## Con e senza

Le stesse tre richieste, lo stesso piccolo progetto, lo stesso modello, due prove ciascuna.

| Richiesta | Senza a1b2 | Con a1b2 |
|---|---|---|
| Un'idea vaga: «i clienti devono poter fare il reso online» | 4 domande insieme, circa 365 parole | 1 domanda con tre opzioni, circa 230 parole |
| Una piccola aggiunta: «avvisa quando le scorte sono basse» | Il limite di 5 è un'ipotesi, detta nel testo, circa 95 parole | Il limite di 5 è una decisione con opzioni, circa 145 parole |
| La correzione di un errore | Resoconto chiaro, circa 105 parole | Resoconto chiaro, circa 115 parole |

Quindi non sempre scrive meno. Chi dice meno sei tu. Le risposte complete, in inglese e non ritoccate, sono in [EXAMPLES.md](EXAMPLES.md).

## Sempre attivo

- Una domanda alla volta, con la risposta consigliata per prima e un esempio concreto.
- A «non ho capito» Claude ricomincia con parole semplici, invece di ripetersi.
- A «vedi tu» ti propone da due a quattro opzioni, non sceglie in silenzio.
- Il lavoro si ferma dopo ogni passo: rivedi una piccola modifica alla volta.
- Commit, merge e push partono solo se lo dici tu.
- Se correggi il modo di lavorare di Claude, la correzione diventa una regola salvata.

## Comandi

| Comando | Cosa fa |
|---|---|
| `/a1b2:setup` | Cinque domande su come ti piace lavorare |
| `/a1b2:ask` | Ti intervista su un'idea finché non resta aperto niente di importante |
| `/a1b2:mock` | Mostra varianti a schermata intera con dati realistici, prima del codice |
| `/a1b2:plan` | Scrive un piano e lo fa attaccare da un revisore, un contraddittore e un giudice |
| `/a1b2:build` | Esegue il piano a passi e prova ogni passo nel programma vero |

Un lavoro grosso di solito passa da `ask`, `mock`, `plan` e `build`. Le cose piccole non ne hanno bisogno. Claude li usa anche da solo quando servono, tranne `setup`.

## A modo tuo

Con `/a1b2:setup` cambi le regole su cui ognuno la pensa a modo suo:

| Scelta | Predefinita | Altri valori |
|---|---|---|
| Chiedere quali strumenti usare prima di un lavoro grosso | `ask` (sempre) | `never` (mai) |
| Fermarsi per la tua revisione | `each-step` (ogni passo) | `at-the-end` (alla fine) |
| Commit | `on-order` (su ordine) | `each-step` (ogni passo) |
| Resoconti | `short` (corti) | `normal` (normali) |
| Revisioni | `full` (tre agenti) | `single` (uno), `none` (nessuna) |

Il tuo CLAUDE.md e quello che scrivi in chat vincono sempre sul plugin. Un progetto può avere la sua riga `a1b2:`, che vince su quella personale. Se disinstalli il plugin, cancella la riga.

## Quanto consuma

Le regole sempre attive aggiungono circa 1.800 token a ogni sessione. Le revisioni complete avviano tre agenti e consumano una parte visibile del piano. Se per te conta, scegli `single` o `none`.

## Crediti

`ask` nasce dalla skill «grilling» di [Matt Pocock](https://github.com/mattpocock/skills). Lo stile corto dei resoconti si ispira al Simplified Technical English, la lingua controllata dei manuali aeronautici.

È un progetto indipendente: Anthropic non lo produce e non lo sostiene.

Licenza MIT.
