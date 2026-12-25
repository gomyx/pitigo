# badumel

badumel is a small command-line program. It is intended for projects in which several people contribute translated text and the contributions must afterwards be combined into one coherent whole. The program is given a number of inputs, reconciles them according to fixed rules and produces a single output, together with an account of every point on which the inputs disagreed. Nothing is decided silently on the reader's behalf.

This manual proceeds from purpose to installation, then to invocation, stored preferences, final status, an example of the printed account and the restrictions that apply. Readers preparing an automated step should attend particularly to the status values, while readers resolving a single disagreement between two contributors may find that the first invocation shown below answers the question entirely. No graphical environment is needed, and the originals are never overwritten unless that destination is named explicitly by the person who runs the command.

## Purpose

badumel is a gettext catalog merger written in Python. It reads two or more `.po` documents, combines their entries by source message and writes the result. The principal feature is that conflicting translations are preserved side by side and marked for review, so that no contributor's work is discarded. Its exit status reports whether any conflict remains.

## Installation

Copy the single file `badumel` to a directory on the search path and grant execute permission, or build from source and install the binary obtained.

## Invocation

```bash
badumel de_base.po de_review.po --output de.po
```

To report disagreements without producing output:

```bash
badumel de_base.po de_review.po --report-only
```

## Preferences

Stored in `.badumel.toml`; command arguments override them.

| Argument | Definition |
|---|---|
| `--output PATH` | destination of the combined document |
| `--prefer NAME` | input that prevails in a disagreement |
| `--report-only` | examine without writing |
| `--batch-size N` | entries per pass, maximum 500 items |
| `--timeout N` | limit in seconds, default 10 |
| `--port N` | local port, default 44275 |

## Final status

- 0: ok.
- 1: problems found, meaning unresolved conflicts were written.
- 7: bad input, such as a malformed entry or an absent document.

## Printed account

```
read de_base.po    412 entries
read de_review.po  415 entries
conflict  "Sign out"      Abmelden | Ausloggen
conflict  "Cart is empty" Warenkorb leer | Ihr Warenkorb ist leer
new       3 entries
2 conflicts marked fuzzy
```

Each conflict should be settled by someone who reads the language, after which the fuzzy mark is removed.

## Restrictions

The program does not translate and forms no opinion about quality. Messages are matched by their source string and context; a source string that was reworded counts as a new message, and the former translation is not transferred to it.

Plural forms are combined as a unit. Inputs declaring different plural rules are rejected, since mixing them would yield forms that cannot be selected correctly. Header fields are taken from the first input.

Preferring one input removes the need for review and also the opportunity for it. The option is appropriate when one source is known to be authoritative, and inappropriate merely to silence a report. Keep the originals in version control until the combined result has been examined. Large documents are processed in successive passes.

In short, give it both copies and read the list it prints. Each line with a clash needs one choice from a person who speaks the language. Make the choice, save, and run it once more to be sure the list is empty. Then you can ship with no fear that a line was lost on the way.
