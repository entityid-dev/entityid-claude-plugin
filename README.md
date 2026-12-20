# EntityID

EntityID finds the records in your tables that describe the same real thing, such as a person, a company or a product, and builds one golden record for each. It works on one list that has duplicates in it, and on two lists that share no key.

## Use it

Ask Claude to find the duplicates in a customer, supplier or product list, or to match two lists whose names are spelled differently. Claude opens an EntityID project and gets your CSV files into it. Where Claude can run commands on your computer, as in Claude Code and Cowork, it sends a file itself. Otherwise it gives you a link to EntityID's upload page, where you add the file in your browser.

Claude then profiles the columns, proposes matching rules, shows what they would merge, and applies nothing until you agree. You judge pairs of records, and EntityID estimates from your answers how good the rules are. The results are written as files of the project, which you download from EntityID's files page.

The plugin holds three skills. Each tells Claude the order of its steps and when to ask you:

- `find-duplicates`: one list, from the file to the golden records.
- `match-two-lists`: two files, to a file that says which rows belong together.
- `review-matches`: why two records match, how good the matching is, and the pairs EntityID is unsure about.

## What EntityID adds to Claude's own code

Claude can also write code of its own to compare the records of a file. EntityID gives you these besides:

- **The same result.** The same rule set on the same files gives the same result, within one engine version.
- **An estimate of quality from your answers.** You judge pairs of records, Claude records only your answers, and EntityID estimates precision and recall, with their intervals, from them.
- **Golden records by rule.** Each value of a golden record is chosen from the records of its entity by the rule set's survivorship rules, which say which value wins in each field.
- **Rule sets kept as versions.** Each rule set you agree to apply is kept as a numbered version of the project.

## Data

The plugin holds instructions for Claude and no program. It connects to EntityID at app.entityid.dev and stores nothing itself.

Your files go to EntityID's storage: from your browser, or, where Claude sends a file itself, from the computer or the sandbox Claude runs in. They are scanned for known malware and kept until you delete them.

Claude sees counts, scores, the names of your files and columns, and the values of your records as your tables hold them. The values of a column EntityID flags as possibly holding payment card numbers, identification numbers or health data stay masked.

## Install and connect

In Claude Code 2.1.275 or later, one line installs the plugin:

```
/plugin install entityid --marketplace entityid-dev/entityid-claude-plugin
```

The first time Claude calls EntityID, sign in with your e-mail address and the six-digit code it sends you, and allow the connection. A new address gets an account.

## Licence

The files of this plugin are under the MIT licence, which the file LICENSE holds. It covers these files alone: EntityID's service and its engine are closed source.
