# Setup Guide

Getting D-IPCR running, from a fresh clone to a working system with data in it.

Three situations are covered — pick the one you are in:

| Situation | Go to |
|---|---|
| Joining the team, database already exists | **Part 1** only |
| Setting up a brand-new database | **Part 1**, then **Part 2** |
| Resetting for a clean test run | **Part 3** |

---

## Part 1 — Run the app

### 1.1 Requirements

- **Python 3.10+** (developed on 3.14)
- A reachable MySQL 8 instance, local or shared

### 1.2 Clone and install

```bash
git clone <repo-url>
cd Management-PCR
python -m venv venv
```

Activate it — `venv\Scripts\activate` on Windows, `source venv/bin/activate` elsewhere — then:

```bash
pip install -r requirements.txt
```

### 1.3 Create your `.env`

Copy `.env-example` to `.env` and fill it in. **`.env` is gitignored and never committed**,
so use your own database credentials and a random signing key.

```
DB_HOST=...
DB_PORT=...
DB_NAME=ipcr_db
DB_USER=...
DB_PASSWORD=...
SECRET_KEY=...
```

`SECRET_KEY` signs the login cookie. Any long random string works for development, but
everyone sharing a database should **not** share a key in production.

### 1.4 Run it

```bash
python run.py
```

Open <http://127.0.0.1:5000>. If the login page appears, the app is running and can reach
the database.

**If it fails to start**, the error usually says which of these it is:

| Message | Cause |
|---|---|
| `Unknown database 'ipcr_db'` | The database does not exist — go to Part 2 |
| `Access denied` | Wrong `DB_USER` / `DB_PASSWORD` |
| `Can't connect to MySQL server` | Wrong `DB_HOST` / `DB_PORT`, or the server is unreachable |
| `Unknown column '...'` | The database schema is older than the app — rebuild it from `db/schema.sql` (see 2.1) |

> **Sharing one database?** Then you are done — the schema and data are already there.
> Skip Part 2.

---

## Part 2 — Build a database from scratch

Only needed when there is no existing database to point at.

### 2.1 Create the database

```sql
CREATE DATABASE ipcr_db CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

> Use `utf8mb4_0900_ai_ci` on every table. Mixing it with `utf8mb4_general_ci` makes column
> comparisons fail with *"Illegal mix of collations"*.

### 2.2 Import the schema

`db/schema.sql` is the complete, current schema — every table, index, foreign key and stored
procedure. It is the same file the Docker database image applies on first start, so a fresh
database is one import away. The project does not ship incremental migration scripts; a
database from an older development build has to be recreated from this file.

In **DBeaver**, open `db/schema.sql` and use **Execute Script** (`Alt+X`) — not Execute Statement
(`Ctrl+Enter`), which runs only the statement under the cursor.

Or from the command line:

```bash
mysql -h HOST -P PORT -u USER -p ipcr_db < db/schema.sql
```

**Check it worked** — this should return no rows:

```sql
SELECT TABLE_NAME, TABLE_COLLATION FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'ipcr_db' AND TABLE_COLLATION <> 'utf8mb4_0900_ai_ci';
```

### 2.3 Create the first Admin

A brand-new database has no accounts, and **registration cannot create one** — it *claims*
an existing profile that an Admin has to have made first. So the first account is written
directly:

```bash
python bootstrap_admin.py
```

It prompts for employee ID, name, email and password. The password is typed at a prompt,
never passed as an argument, and must satisfy the same policy the registration form uses:
8+ characters, upper, lower, digit, special, no spaces.

The script refuses if an Admin already exists — pass `--force` only if you deliberately
want a second one.

> There's a second, automatic bootstrap path used by Docker: `app/setup.py:bootstrap_admin()` runs
> unconditionally at the top of every `run.py`/`wsgi.py` startup. If `ADMIN_EMAIL` and
> `ADMIN_PASSWORD` are both set in the environment, no Admin exists yet, and the password passes
> the same policy check as registration, it silently creates the first Admin from those two env
> vars — see `docker-compose.yml`. It's a no-op otherwise (missing vars, or an Admin already
> exists), but if you set those two vars in a local `.env` for some other reason, don't be
> surprised by an Admin account you didn't explicitly create.

### 2.4 Add everyone else

Log in as the Admin, then **HR Roster**:

- **Add Faculty** one at a time, or **Import CSV** for a batch.
- Set each person's **designation** carefully — it is not the same as their login role:

| `designation` | Effect |
|---|---|
| `Regular Faculty` | Rated on the 50/40/10 weight table |
| `Program Chair`, `RET Chair`, `Dean`, `Designated Faculty` | Rated on 75/25, and gets a **My IPCR** section |
| `Admin` | System account, no IPCR |

Then under **System Security**, set each person's **system role** — which dashboard they
land on at login.

> Getting `designation` wrong is the most common setup mistake. A Program Chair whose
> designation says `Regular Faculty` will silently have no My IPCR, and will be rated
> against the wrong weights.

### 2.5 Everyone claims their account

Each person goes to `/register` and enters their **employee ID number**, email and a
password. That claims the profile the Admin created. They cannot register without one.

### 2.6 Configure the system

As Admin, in this order:

1. **Term Configuration** — open a term; set the **Rating Period** dates (they print on the IPCR).
2. **Institution Setup → Departments** — the programs targets route to. Each department
   name must match what you put in faculty **specialization**.
3. **Institution Setup → Teaching Load** — hours and duration per designation.
4. **Institution Setup → Printed IPCR** — college name, and who signs each block. Enter the
   **Head of Office** name, or those signature lines print blank.
5. **Criteria** — the target types. If you are rebuilding these, set the **Slug** field by
   hand: the code matches on `instruction`, `research`, `extension`, `support`,
   `administrative`, `custom`. A generated slug like `a_instructions` breaks routing silently.
6. **Criteria → Category Management** — which target types belong to which IPCR category,
   per designation.
7. **Criteria → Weight Allocation** — 50/40/10 for Regular, 75/25 for Designated. Must total 100.
8. **Master Indicators** — the DPCR target pool, imported from a previous term or added by hand.

The system is now ready for the Dean to cascade quotas. `TEST_SCRIPT.md` walks the whole
cycle from there.

---

## Part 3 — Reset for a clean test run

Run `db/reset_for_clean_test.sql`. It clears terms, targets, evidence, reviews and
scores, and keeps accounts and configuration.

**Read the notes in that file before editing it.** Two things do not come back on their own:

- **Accounts** — clearing them locks everyone out until you run `bootstrap_admin.py` again.
- **Target types** — the code matches exact slugs; rebuilding them through the UI needs the
  Slug field filled in by hand.

Signatories *are* self-healing — opening Institution Setup recreates the standard blocks if
they are missing, though the names need re-entering.

Uploaded files are not deleted by the reset. For a genuinely clean state:

```bash
rm app/uploads/evidence/*.pdf
```

---

## Working on a shared database

Most of the team points at one MySQL server, which has consequences:

- **The schema is shared.** Rebuilding it from `db/schema.sql` or running the reset script
  wipes data for everyone — coordinate first.
- **Configuration is global.** Only one term can be active; if someone opens a new one,
  everyone is on it.
- **Some actions are one-way.** Extension distribution locks for the term. RET rank rules
  are deleted and rewritten when saved.

For a test round, have **one person** do the setup (Admin → Dean → Chairs), then everyone
else works in parallel as **different faculty accounts**.

---

## Troubleshooting

**"My IPCR" is missing for a chair or the Dean**
Their `designation` on the roster is wrong. It must not be `Regular Faculty`.

**A faculty's Core Functions only shows the teaching load**
Their Program Chair has not allocated instruction to them. In Phase C the chair's list
includes the Dean and chairs, not just regular faculty.

**Targets are not routing after rebuilding criteria**
The slug is wrong. Check `SELECT slug FROM tbl_target_categories` against the six the code
expects.

**The printed IPCR has blank signature lines**
The Head of Office name is not set in Institution Setup → Printed IPCR.

**The IPCR header shows `__________` instead of a period**
The term has no Rating Period dates. Set them in Term Configuration.

**`Illegal mix of collations`**
The database was built from an older dump. Recreate it from `db/schema.sql` (Part 2).
