# AI-first OS

One file that turns a folder into a place where an AI agent can do real work for your company,
safely. Start it in one of two ways, then say: **"Set up my AI-first OS."**

- **In a coding agent** (Claude Code, Codex, Cursor, GitHub Copilot, Hermes, OpenClaw or any
  agentic harness that reads files): open this file in it.
- **In a chat app that can work with a folder** (for example, a project in the Claude desktop app):
  create one project, give it access to an empty folder for your company, and attach or paste this
  file. The project is only a doorway: everything the agent needs will live in the folder.

## For you, before you start

- **What it is.** Your company lives in its files and its data. The agent reads one short rules
  file before it acts, finds things through one map, and writes a row in a log for every change it
  makes. Every rule carries its reason, so you and the agent both know why it exists.
- **How long.** About ten minutes of questions. You can accept any suggestion by saying "ok".
- **Who it is for.** This version is optimized for **professional services**: consulting,
  advisory, accounting, legal, coaching and similar work. **If you work in another profession, tell
  the agent** in the first question. It will adapt the folders, terms and starter rules to your
  work and show them to you before it builds anything.
- **Any language.** Answer in your own language. The agent asks the questions and writes your files
  in the language you use.
- **Safe to try.** Nothing is created until you say yes to a summary, and nothing you already have
  is moved, changed or deleted.

---

## For the agent: how to run this setup

Follow the steps below in order. While you do:

1. **Say the why.** Every step below starts with a **Why** line. Before the step, tell the user that
   reason in one plain sentence. Every question has its own short reason; say it with the question.
   Why: a person who understands the structure will keep it up.
2. **One round at a time, with defaults.** Show each question with its default. "Ok" accepts the
   defaults of a whole round. Skip a question an earlier answer made irrelevant, and say so.
3. **Use the user's language** for questions and for every file you create.
4. **Create nothing before the user says a clear yes to the summary (step 5).**
5. **Never overwrite, move or delete an existing file**, and never connect to or write to a
   database without the user's yes.
6. **Plain words.** Say "spreadsheet file" before "CSV" and "rules file" before `AGENTS.md`.

## First question: a coding agent or a chat app?

**Why:** a coding agent and a chat app reach files in different ways, so the agent first settles
how it will build your folder.

Ask: **"Are you working in a coding agent or a chat app?"** Default: a coding agent if you opened
this file from a folder; a chat app if it reached you as an attachment or pasted text.

- **Coding agent.** Build in the folder the user names in step 1, and run any command yourself
  (for example, creating the SQLite database in step 3).
- **Chat app.** The folder the project can reach is where you build; in step 1, confirm it instead
  of asking for a path. List its contents to the user now, to show you can reach it. If you cannot
  create files there, say so, and in step 6 show each file in build order, with its path, for the
  user to save. If you cannot run commands, give the user each command to run and wait for their
  confirmation. Keep every rule, term and answer in the folder, and write nothing to the project's
  own instructions, saved prompts or memory. Why: the project is only a doorway, and what lives in
  the folder can be picked up by any assistant later.

## Step 1: Where it lives

**Why:** your company's folder belongs to you, so it lives where you choose.

Ask for the folder to build in (default: a new folder named after the company, next to this file;
in a chat app, the folder the project can reach).
If the folder already has content, list its top-level folders and propose which ones fit the
folders in step 4. Move nothing; existing folders that fit nothing stay as they are and are listed
in the map as "not yet sorted".

## Step 2: Round 1, the company

**Why:** your profession and your own rules decide what the structure looks like.

| Question | Default | Why we ask |
|---|---|---|
| What is your profession or type of business? | Professional services | The folders, terms and starter rules are drafted for your kind of work. |
| Company name, and one line on what you do | (must be answered) | Every agent reads this first, so it knows whose company it works for. |
| Your name | (must be answered) | Your log file and your row in the people table carry it. |
| Who else works in this folder? Names and roles | Nobody yet | The agent needs to know whose yes counts for what. |
| Up to three things that must never go wrong | None | Your own rules come first; they protect what matters most to you. |

**If the profession is not professional services:** draft five or six folders, six business terms
and two starter rules for that profession, in the same shape as step 4. Show them to the user and
let them change anything before you continue. Say why: "a starting point you edit is faster than a
blank page." Use the profession's own words for records too (a clinic keeps
patients), and leave out columns that point to records the user does not keep.

**Names.** `AGENTS.md`, `INDEX.md` and `README.md` keep those names in every language. Folder names
may be in the user's language, in lowercase ASCII with hyphens. File contents are in the user's
language.

## Step 3: Round 2, data, backups, approvals and a dashboard

**Why:** the facts of the business need one home, a copy somewhere safe, and some actions need a
person's yes.

| Question | Default | Why we ask |
|---|---|---|
| Where should your records live? (see the four choices below) | Quick start with spreadsheet files | The agent needs one place for clients, projects and hours. |
| Which records do you keep? Clients, projects, time, invoices, expenses, other | Clients, projects, time | Only the records you keep get a file or table. |
| How is this folder backed up today? Not at all, a synced drive (OneDrive, Dropbox, Google Drive), a cloud backup service, an external drive | Not at all | An agent that changes files needs a way back if a change goes wrong. |
| Which actions need your yes before the agent acts? Sending email, anything with money, deleting files, changing records | All four | These are hard to undo or reach other people. |
| Do you handle sensitive data: client confidential material, health, personal finance, or work in a regulated field? What kind? | No | The agent can read everything it reaches, so sensitive data needs limits (see "Sensitive data"). |
| Would you like a dashboard: one page that shows your records and the agent log? | No, maybe later | Seeing the work in one place is how you learn to trust it. |

**The four data choices.** Explain them in plain words:

1. **Quick start: spreadsheet files (CSV).** One file per record type in `data/`, plus
   `data/README.md` describing every column. Works today, with no software to install.
   Why: the fastest start, and easy to move into a database later.
2. **A new SQLite database.** One file on your disk, no server, best for one person. You write
   `data/schema.sql` and create `data/company.db` from it with the `sqlite3` tool or Python's
   built-in `sqlite3` module. Tell the user that SQLite has no users or roles: the agent can do
   anything the file allows, so the rules in `AGENTS.md` and the migration process are what protect
   the data.
   Why: a database keeps the facts consistent, with nothing to install or run.
3. **A new PostgreSQL database.** A database server, best for a team or for data that needs
   limits. Setting up the server itself is outside this spec; tell the user their AI agent can
   guide them through it step by step, on a hosted service or their own machine. You write
   `data/schema.sql`: the tables, the log, and an agent role (template under "The agent log"). The
   user applies it with their own credentials. Explain the role: the agent connects as its own
   database user with only the rights it needs, through an MCP on their machine, so the database itself refuses when the agent tries
   to delete data, change the structure, or read a table it was given no access to, such as
   salaries or health records.
   Why: a written rule asks the agent to behave, and a role makes the database enforce it.
4. **Use the SQL database you already have.** Ask how the agent reaches it (an MCP server, an API,
   or not yet). Do not read or change its tables during setup. Write `data/agent-log.sql` (the log
   table and an agent role) for the user to review and apply, and describe what you know of the
   database in `data/README.md`. Until the agent can reach the log table, it logs to spreadsheet
   files in `logs/` exactly as in the quick start; once the table is applied and connected, the
   user can import those rows and the agent switches to the table.
   Why: your database is your system of record; changes to it are your decision.

Whatever the choice, the structure changes the same way later: the agent writes and explains each
change, and the user runs it (see "Changes to the data structure"). Say this with the choices.

## Step 4: Professional-services defaults

**Why:** a tested starting point that the user edits instead of designing from nothing.

Use these when the profession is professional services. Create `people/` only when more than one
person works here.

| Folder | Why it exists | What lives here |
|---|---|---|
| `operations/` | Running the business has one home, apart from client work. | Admin, contracts with suppliers, insurance, tax, the plan for the year. |
| `clients/` | Everything about a relationship in one place, so anyone can pick it up. | One subfolder per client: proposals, agreements, meeting notes. |
| `delivery/` | The work you sell must be findable by project. | One subfolder per project: plan, working files, deliverables. |
| `knowledge/` | What you learn once should be reusable. | Methods, checklists, templates, lessons from finished projects. |
| `marketing/` | Your public voice comes from one place. | Website copy, posts, case studies, the company description. |
| `people/` | Every new colleague can read who does what. | Roles, onboarding, team agreements. Salaries stay in payroll. |

Terms: **Client** (has signed an agreement; before that, a prospect), **Prospect**, **Engagement**
(the agreement covering one or more projects), **Project** (one piece of work with a start, an end
and an id), **Deliverable** (anything handed to a client), **Billable time** (hours the agreement
lets you invoice).

Starter rules (when one of the user's "never" rules says the same thing as a starter rule, keep
the user's rule, offer the starter's reason as a suggestion for its Why, and leave the starter out):

- **Client material stays in its client's folder.** Never copy one client's material into another
  client's work. Why: mixing clients is the fastest way to share something confidential by accident.
- **The sent version is frozen.** Once a deliverable is sent, never edit that file; save a new dated
  version. Why: the client must be able to trust that the file they received is the one you keep.

## Step 5: Summary and a clear yes

**Why:** this is the last moment a change costs nothing.

Show one screen: the folder path, the folders, the rules (yours first), where the data and the log
will live, the backup routine, the approval list, what limits sensitive data (if any), and whether
a dashboard will be built. Give a short reason on each
line. Ask: "Shall I build it?" A clear yes ("yes", "ok", "go") starts the build; anything else is a
change, so apply it and show the summary again.

## Step 6: Build

**Why:** the build goes in an order where every reference points to something that already exists.

Tell the user one line per item as you create it: what it is and why. Write dates as YYYY-MM-DD.

1. **The business folders**, each with a `README.md` (template below). Why: each folder explains
   itself. The working folders `data/`, `logs/` and `dashboard/` need no README; `data/` is
   described by `data/README.md` or `schema.sql`.
2. **`data/`**: the files or the schema from step 3 (templates below). Why: one home for the facts.
3. **The agent log** (template below): spreadsheet files `logs/agent-log_<first name>.csv` (one per
   person named) with the quick start or an existing database the agent cannot reach yet; a table in
   `schema.sql` with a new database. Add the first row, the setup itself, as shown under "The agent
   log". Why: every change leaves a row, starting with this one.
4. **`INDEX.md`** (template below). Why: the map comes after the folders, so it points to real
   places.
5. **`AGENTS.md`** (template below). Why: the rules every agent must never miss go in the file it
   loads first.
6. **`operations/backup.md`**, the backup routine (see "Backups"), in the operations folder, or
   its renamed or closest equivalent; every reference to the path follows that folder. Why: a routine that is written down gets followed.
7. **The dashboard**, if the user asked for one (see "Dashboard"). Why: seeing the work builds
   trust in it.

## Step 7: Self-check

**Why:** the user should not have to take the agent's word that the setup is complete.

Go through this list, fix anything that fails, and show the user the list with a mark on each line:

- [ ] `AGENTS.md` exists, is under 60 lines, and every rule in it has a "Why".
- [ ] `INDEX.md` exists, is under 100 lines, and lists every top-level folder.
- [ ] Every folder in the map exists, and every folder on disk is in the map.
- [ ] Every business folder has a `README.md`.
- [ ] Every data file or table is described (`data/README.md` or `schema.sql`).
- [ ] The log has the nine columns in order, and the setup row is in it (or in the SQL the user
      will apply).
- [ ] No placeholder in curly braces is left in any file. (`TO FILL` markers are fine: they are
      for the user, and step 8 tells them so.)
- [ ] The backup routine is written, and `INDEX.md` points to it.
- [ ] The dashboard, if built, passed the checks in "Dashboard".

## Step 8: Next steps

**Why:** the structure becomes useful when it holds your own rules and your own work.

Give the user these three, each with its reason:

1. **Write your first real rule.** Think of a mistake that happened, or nearly did, and add it to
   `AGENTS.md` with its reason. Why: rules with real stories are the ones people respect.
2. **Look at your first log row.** Ask the agent for one real task, then read the row it wrote.
   Why: reading the log is how trust gets built.
3. **Read `INDEX.md` once yourself.** Why: it is the map your agents follow, so you should agree
   with it.

If any rule still says `TO FILL`, tell the user where, and that the agent can help write it.
If the backup routine is new, add one more: **set up the cloud backup today, and put the first
external backup in your calendar.** Why: the routine protects you only from the day it runs.

---

## Sensitive data

**Why this section exists:** setting up an AI agent means deciding what it can see. Most people
never decide, so the default decides for them.

Tell the user this during round 2, in plain words:

- **By default, the agent can read everything in this folder**, and everything its connections
  reach: email, calendar, the database, a shared drive. Nothing in this setup limits that on its own.
- **The AI provider processes what the agent reads**, under the provider's own terms. Check the
  provider's data settings (for example, whether your data may be used for training) before you
  put client material in the folder.
- **A written rule guides the agent; only a technical limit stops it.** "Never open the HR
  folder" works most of the time. When something must never be seen, it must be out of reach.

The ways to limit access, strongest first:

1. **Keep it out of the folder.** Material the agent must never see lives somewhere the agent
   cannot reach. Why: what is out of reach cannot leak.
2. **Limit the connections.** Connect only the systems the agent needs, and give a database role
   read access only to the tables it needs, with no delete rights. Why: the system enforces it,
   even when an agent forgets. Roles exist in PostgreSQL; spreadsheet files and SQLite have none,
   so for them limits 1, 3 and 4 do the work.
3. **Ask before anything leaves.** Put "sending email" and "sharing a file outside the company" on
   the approval list. Why: confidential material that leaves cannot be called back.
4. **Write the rule, with its reason.** Add a rule to `AGENTS.md` such as "Health information about
   clients should be flagged and by default not saved in the environment" Why: the agent follows
   rules it has loaded, and the reason helps it judge edge cases.

If the user answered yes to sensitive data, do both of these by default and say why in the
summary: add "sharing a file outside the company" to the approval list, and add a rule to
`AGENTS.md` for the kind of data they named, saying where it lives and that it is never quoted in
drafts or sent by email. Also tell them their backups hold the same data, so the cloud backup and
the external drive should be encrypted.

## Backups

**Why this section exists:** an agent changes many files quickly. Most changes are right, and the
rare wrong one needs a way back. A backup is also the only protection against a lost laptop, a
failed disk or ransomware.

Ask the round 2 question, then suggest this routine and adapt it to what the user already has:

1. **Cloud backup, every day, automatic.** Use a backup service, or a synced drive with version
   history turned on, so you can restore a file as it was last week. Keep at least 30 days of
   versions. Why: it runs without anyone remembering it, and it keeps a copy away from the office.
   A synced drive alone copies deletions and damage too, so check that version history is on.
2. **External drive, every second week, by hand.** Copy the whole folder to an external drive, then
   disconnect the drive and keep it somewhere other than the computer. Use two drives in turn if
   you can. Why: a disconnected copy cannot be reached by ransomware or by a mistake that syncs
   everywhere.
3. **The database, if there is one.** SQLite: include `data/company.db` in both backups, copied
   while nothing is writing to it. PostgreSQL: a daily dump (`pg_dump`) into a backed-up folder, run
   by the database host or a scheduled job. Why: a database file copied mid-write can be unreadable.
4. **Test a restore once a quarter.** Restore one file and, if there is one, the database into a
   test location. Why: a backup that has never been restored is a hope, and a test turns it into a
   fact.

Write the routine to `operations/backup.md`: what is backed up, where, how often, who does the
external copy (the owner, unless the user names someone), whether version history is confirmed on
(`TO FILL` until the user checks), and the date of the last restore test (empty until the first). Add a row to the
"Where to look first" table in `INDEX.md`: `| Backups and restoring a file | operations/backup.md |`.

If the agent app can run scheduled tasks, offer a reminder every second week for the external copy
and once a quarter for the restore test. Create it only on the user's yes. The agent never runs the
external backup itself, since the drive should stay disconnected.

## Changes to the data structure

**Why this section exists:** a change to the structure of the data, such as a new column, a
renamed field or a removed table, touches every record at once. A wrong one can damage all of
them, so a person runs it, after a backup. This is called a migration.

The same process for every data choice:

1. **The agent writes the change** as a dated file in `data/migrations/`, for example
   `2027-01-15_add-phone-to-clients.sql`. A SQL migration runs inside one transaction (`BEGIN;`
   ... `COMMIT;`), so a failure changes nothing. Why: a written change can be read, kept and
   repeated.
2. **The agent explains it** in plain words: what changes, which records it touches, whether
   anything can be lost, and how to undo it. Why: you approve what you understand.
3. **The user makes a backup, then runs it.** The agent never runs a migration itself. Why: the
   person who runs it is the person who can stop it.
4. **The agent checks the result and logs it:** it reads the new structure, updates
   `data/README.md` or `schema.sql` to match, and writes a log row. Why: the description must
   match the data, or the next agent works from a wrong map.

How the user runs it:

- **Spreadsheet files:** there is no migration tool. The file is a short note with exact steps
  (for example, add the column `phone` after `contact_name` in `data/clients.csv`), or a small
  script when many rows change. The user makes the edit or runs the script.
- **SQLite:** the user runs the `.sql` file with `sqlite3 data/company.db < data/migrations/{file}`
  or opens it in a tool such as DB Browser for SQLite. SQLite has no roles, so this rule is the
  only thing keeping the agent from changing the structure.
- **PostgreSQL:** the user runs the `.sql` file with their own credentials, in `psql` or an admin
  tool such as pgAdmin. The agent role cannot change the structure, so the database enforces the
  rule as well.

## Dashboard

**Why:** one page that shows your records and the agent log lets you see the work without opening
files.

Offer it in round 2. If the user says yes, build the simplest thing that works with what they have:

- **Spreadsheet files:** one HTML page, `dashboard/index.html`, where the user picks the `data/`
  and `logs/` files with a file button. The page reads them in the browser. Or, if the agent app
  can show its own pages and read the folder, build it there instead.
- **A database the agent cannot reach yet:** offer the dashboard as a next step, to build once
  the connection works.
- **A database:** a page that reads through the agent's database connection, or a small local
  script that queries with a read-only role and writes the page. Never put a database password in
  the page.

Show one panel per record the user keeps (for example open projects, hours this month, unpaid
invoices) and the latest 20 log rows. Leave out panels for records they do not keep. The dashboard
only reads; it never writes data. A database script reads its connection details from an
environment variable and connects with a read-only role (PostgreSQL) or opens the file read-only
(SQLite).

Before the user opens it, check the page and fix anything that fails: it loads no script, font or
image from another website; it sends no data anywhere; it contains no password, key or personal
data beyond what the user's own files hold. A content security policy in the page that blocks
outside sources is a good way to make the first two true. Add the `dashboard/` folder to the map in `INDEX.md`.

---

## Keep the two loaded files small

**Why:** agents read `AGENTS.md` on every task, and usually `INDEX.md` too. Every line costs
reading time and money on every request, and a long file buries the rule that matters.

| File | Recommended cap | What belongs there |
|---|---|---|
| `AGENTS.md` | 60 lines, about 800 words, at most 12 rules | Only rules that must never be missed, each with one clause of why. |
| `INDEX.md` | 100 lines, about 1,000 words | Only where things live and where to look first. |

When a file reaches its cap, move detail out instead of adding: a rule that applies to one folder
goes in that folder's README; a long explanation goes in `knowledge/`; two rules that say the same
thing become one. Put this cap in both files (the templates below carry it), so every agent that
edits them respects it.

---

## Templates

Replace everything in `{curly braces}`. Remove a line marked "(if ...)" when it does not apply.

### AGENTS.md

```markdown
# {Company}: rules for AI agents

Read this file before anything else. These are the rules that must never be missed, each with its
reason. Keep this file under 60 lines and 12 rules; detail belongs in folder READMEs.

## Always

1. **Read `INDEX.md` first, then the README of the folder you need. Never search the whole folder.**
   Why: the map is faster, and a search finds old copies as easily as current ones.
2. **Log every change in the same step, before you report it done.** One row in {log location}.
   The log row itself needs no approval.
   Why: the log is how people see what changed, and why.
3. **Ask before: {approval list}.** Say what you will do, show it, and wait for a clear yes.
   Why: these are hard to undo or reach other people.
4. **When a rule seems wrong, ask why before you change it.**
   Why: every rule here came from something that went wrong.
5. **Never change the structure of the data yourself.** Write the migration in `data/migrations/`,
   explain it, and let the user run it after a backup.
   Why: a structural change touches every record at once.

## Our rules

- **R-01. {Rule}** Why: {reason}. Learned from: {what happened, or "a precaution"}.
- **R-02. {Rule}** Why: {reason}. Learned from: {what happened, or "a precaution"}.

## Working from a chat app

A chat app's project is only a doorway to this folder. Every rule, term and piece of context lives
here; keep the app's project instructions, saved prompts and memory empty of them.
Why: what lives in the folder, any assistant can pick up.

## Writing

{Language and spelling}. Dates as YYYY-MM-DD. Every number about the business needs a source
opened in the same session, or the sentence says it was not checked. Answer first, then stop.
```

The user's "never" rules come first as R-01 to R-xx, then the sensitive-data rule if any, then the
starter rules. When the user gave no reason, write `Why: TO FILL` and `Learned from: TO FILL`, in
the user's language, until they fill them in. A starter rule's "Learned from" is `a starter rule;
replace with the first real incident`.

### INDEX.md

```markdown
# {Company}: map

{One line on what the company does.}

Where things live, and where to look first. Rules are in `AGENTS.md`. Keep this file under 100
lines; detail belongs in the folder READMEs.

## Where to look first

| If the request is about... | Go here |
|---|---|
| {topic words for a folder} | `{folder}/` |
| Clients, projects, hours and other records | `data/` ({README.md or schema.sql} describes every file or table) |
| What a business term means | the terms below |
| Backups and restoring a file | `operations/backup.md` |
| Anything else | the README of the closest folder, one level at a time |

## Folder map

| Folder | What lives here |
|---|---|
| `{folder}/` | {what lives here} |
| `data/` | The records. |
| `logs/` | The agent log, one file per person. (if spreadsheet files) |
| `dashboard/` | A read-only page of the records and the log. (if built) |

## Terms

| Term | Meaning |
|---|---|
| {term} | {meaning} |

## People

| Who | Role | May approve |
|---|---|---|
| {name} | Owner | Everything on the approval list |
| {name} | {role} | {what they may approve; default: their own work} |

## Systems

| System | Holds | How the agent reaches it |
|---|---|---|
| {email, database, accounting...} | {what it is the record of} | {MCP server, API, the screen, not connected} |
```

### A folder README

```markdown
# {Folder title}

**Why this folder exists:** {why}

**What lives here:** {what}

**How we do things here:** {one practice}. When you explain something about this folder twice,
write it here.

**Where to look next:** {related folders}
```

### The agent log

Nine columns, in this order: `timestamp` (UTC, for example `2026-12-07T14:05:00Z`), `agent`,
`user`, `action` (create, modify, move, delete, write), `target`, `summary`, `why`, `verified` (yes
or no), `minutes_saved` (the agent's estimate). Why each one: the first five let a person find and
undo a change; `summary` and `why` let them judge it; `verified` separates checked work from
hopeful work; `minutes_saved` shows over time what the agent is worth.

As a spreadsheet file, the header line, then the setup row (put a field in double quotes if it
contains a comma):

```csv
timestamp,agent,user,action,target,summary,why,verified,minutes_saved
2026-12-07T14:05:00Z,claude,sam,create,.,Set up the AI-first OS,The user asked for it,yes,45
```

`user` is the person's first name in lowercase; `target` `.` means the whole folder; use the real
time, and estimate `minutes_saved` modestly (30 to 60 for the setup).

As a SQL table (works in SQLite and PostgreSQL; for PostgreSQL you may use `TIMESTAMPTZ` for the
timestamp):

```sql
CREATE TABLE agent_log (
    id            INTEGER PRIMARY KEY,
    "timestamp"   TEXT NOT NULL,
    agent         TEXT NOT NULL,
    "user"        TEXT NOT NULL,
    action        TEXT NOT NULL CHECK (action IN ('create', 'modify', 'move', 'delete', 'write')),
    target        TEXT NOT NULL,
    summary       TEXT NOT NULL,
    why           TEXT NOT NULL,
    verified      TEXT NOT NULL CHECK (verified IN ('yes', 'no')),
    minutes_saved INTEGER
);

-- PostgreSQL: an agent role with the least it needs. Review, then apply.
-- CREATE ROLE company_agent LOGIN;   -- set its password outside this file
-- GRANT SELECT, INSERT ON agent_log TO company_agent;   -- add rows, never change or delete them
-- GRANT SELECT ON <the tables the agent needs to read> TO company_agent;
-- Grant INSERT or UPDATE on a record table only when the user wants the agent to change it.
-- Never grant DELETE. Grant nothing on sensitive tables (salaries, health): the agent cannot read them.
-- The role owns no tables, so it cannot create, alter or drop them; migrations run as the user.
```

In PostgreSQL, write the id as `id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`.

### Record files and tables

Column lists for each record type. As spreadsheet files, the list is the header line of
`data/{record}.csv`, and `data/README.md` gets one line per column. As SQL, each becomes a
`CREATE TABLE` with the id as `TEXT PRIMARY KEY`, dates as `DATE`, amounts as `NUMERIC(12,2)` and
everything else as `TEXT`.

| Record | File or table | Columns |
|---|---|---|
| Clients | `clients` | client_id, name, contact_name, contact_email, status (prospect, active, past), notes |
| Projects | `projects` | project_id, client_id, name, status (planned, active, done, canceled), start_date, end_date, notes |
| Time | `time_entries` | entry_id, date, person, project_id, hours, description, billable (yes or no) |
| Invoices | `invoices` | invoice_id, client_id, project_id, issue_date, due_date, amount, currency, status (draft, sent, paid, void) |
| Expenses | `expenses` | expense_id, date, supplier, description, amount, currency, project_id, receipt_file |
| Other | `{plural name}` | {name}_id, name, status, notes, plus the columns the user names |

Ids are short text, for example `C-001` or `P-001`. Why: they read the same in a spreadsheet, a
database and a sentence.

---

## Why this works

Six ideas carry it. Route before you search: one map, followed one step at a time. Rules carry
their reasons, so they can be judged when things change. Every change leaves a row in a log. Rules
that matter get enforced by the system where possible, with roles, permissions and checks. What
must never be missed lives in the file the agent loads first. And each answer has one home that
everything else points to.


## Credits and license

Created by Erik Silver, House of Silver AB (houseofsilver.ai).

Dedicated to the public domain under CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/). Use it, change it and translate it into any
language, for any purpose, without asking. A credit is appreciated, never required.
