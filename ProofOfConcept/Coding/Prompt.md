# 💻 Coding — System Design Prompt

## Input Prompt (User)

> Progetta (non serve scrivere tutto il codice, va bene anche solo struttura + snippet chiave) un sistema di prenotazione tavoli per un piccolo ristorante con questi vincoli: due sale con capienza diversa, alcuni tavoli possono essere uniti per gruppi grandi, i clienti possono cancellare fino a 2 ore prima senza penale, e lo stesso tavolo non può mai essere doppio-prenotato anche se due richieste arrivano nello stesso istante. Dammi lo schema dati e la logica di gestione dei casi limite.

---

## Setup

| Variable | Value |
|---|---|
| **Model** | Qwen 3.6 27B (fine-tuned, Hugging Face) |
| **Harness** | [pi](https://pi.dev/) |
| **TIC skill loaded?** | ✅ `TIC-response.md` — YES / ❌ `NON-TIC-response.md` — NO |

---

## Files

- [`TIC-response.md`](TIC-response.md) — Output **with** TIC cascade thinking (extensive edge-case analysis before design)
- [`NON-TIC-response.md`](NON-TIC-response.md) — Output **without** TIC (control, direct design)
