# EntityID

Your CRM export has the same customer three times, spelled three ways. Two supplier lists from two systems share no ID. A donor list has the same people under old and new addresses. Three systems each keep their own customer list, and next month's sign-ups have to join the cleaned list without new duplicates. EntityID finds the records that describe the same real thing, such as a person, a company or a product, and builds one clean record for each, called a golden record. It is also known as deduplication, record linkage or entity resolution.

## Use it

Ask Claude in your own words, for example:

- "Find the duplicate contacts in this HubSpot export and give me one row per contact."
- "Which suppliers in this file are already in our ERP list? The names never match exactly."
- "Bring the customer lists of our CRM, our ERP and our shop together into one master list."
- "Add this month's sign-ups to our cleaned customer list, and tell me which are new."
- "Why were these two records merged?"
- "How reliable is the matching? Show me some pairs to check."

Claude opens an EntityID project and gets your CSV files into it. Where Claude can run commands on your computer, as in Claude Code and Cowork, it sends a file itself. Otherwise it gives you a link to EntityID's upload page, where you add the file in your browser.

Claude then profiles the columns, proposes matching rules, shows what they would merge, and applies nothing until you agree. You judge pairs of records, and EntityID estimates from your answers how good the rules are. The results are written as files of the project, which you download from EntityID's files page: one clean record for each real thing, and the mapping of every row to it, to merge back into your CRM after review. The rules you agreed to are kept, and run again on next month's export.

The plugin holds four skills. Each tells Claude the order of its steps and when to ask you:

- `find-duplicates`: one list, from the file to the golden records.
- `match-lists`: two, three or more files, to a file that says which rows belong together.
- `merge-new-records`: a new file into a list EntityID already resolved, saying which new records are known and which are new.
- `review-matches`: why two records match, how good the matching is, and the pairs EntityID is unsure about.

## When you do not need it

- The duplicates are exact copies of whole rows: removing them needs no matching rules.
- Two files share a key, such as a customer number, that an exact join matches.
- You want to compare two names once, or clean up text without matching records.

Claude handles these without EntityID.

## What EntityID adds to Claude's own code

Claude can also write code of its own to compare the records of a file. EntityID gives you these besides:

- **The same result.** The same rule set on the same files gives the same result, within one engine version.
- **An estimate of quality from your answers.** You judge pairs of records, Claude records only your answers, and EntityID estimates precision and recall, with their intervals, from them.
- **Golden records by rule.** Each value of a golden record is chosen from the records of its entity by the rule set's survivorship rules, which say which value wins in each field.
- **Rule sets kept as versions.** Each rule set you agree to apply is kept as a numbered version of the project, and runs again on next month's export.

## Data

The plugin holds instructions for Claude and no program. It connects to EntityID at app.entityid.dev and stores nothing itself.

Your files go to EntityID's storage: from your browser, or, where Claude sends a file itself, from the computer or the sandbox Claude runs in. They are scanned for known malware and kept until you delete them.

Claude sees counts, scores, the names of your files and columns, and the values of your records as your tables hold them. The values of a column EntityID flags as possibly holding payment card numbers, identification numbers or health data stay masked.

## What the tools can do in your account

The plugin connects Claude to EntityID's server, whose tools act in your EntityID account and nowhere else. Besides reading your projects, files and results, they can:

- **Send a file to EntityID.** `entityid_upload_begin` and `entityid_upload_complete` send a file from the computer or the sandbox Claude runs in to EntityID's storage. `entityid_file_add` has EntityID fetch a file that a chat hands over, from the address the chat gives.
- **Delete.** `entityid_project_delete` deletes a project with all its files and results. `entityid_file_delete` deletes one file, or stops its upload. Both are marked for Claude as steps that need your confirmation.
- **Change your results.** `entityid_decide_apply` applies a proposed rule set, which replaces the rules in force and the results made with them. `entityid_decide_reject` drops a proposal. `entityid_decide_link` joins or separates two entities. `entityid_quality_record_labels` records your answer for a pair of records, in place of an earlier answer for the same pair.
- **Stop work.** `entityid_cancel` cancels a call that is running, and what it did is lost. `entityid_session_end` ends the project's session; what it holds beyond the work it saved is lost.

The tools cannot pay for anything, publish anything or change who may use your account.

## Install and connect

**Claude on the web and the desktop app.** Add the plugin from the directory, or add this repository as a marketplace: Plugins > Add > Add marketplace, entityid-dev/entityid-claude-plugin. Then connect EntityID under Connectors on the plugin's page.

**Claude Code** 2.1.275 or later: install EntityID from the plugin directory with /plugin, or add this repository, entityid-dev/entityid-claude-plugin, as a marketplace and install it from there. Then run /mcp, choose EntityID's server and sign in.

To sign in, enter your e-mail address and the six-digit code EntityID sends to it, and allow the connection. A new address gets an account. In a Team or Enterprise organization, an Owner adds the connector for the organization, and each member then signs in with their own address.

## Licence

The files of this plugin are under the MIT licence, which the file LICENSE holds. It covers these files alone: EntityID's service and its engine are closed source.
