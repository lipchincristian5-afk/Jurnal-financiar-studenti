# Comenzi Git pentru repository-ul „jurnal-financiar-studenti”

## Pregătire (o singură dată)
1. Instalează Git: https://git-scm.com/downloads
2. Creează un cont pe https://github.com
3. Setează numele și emailul tău:

```bash
git config --global user.name "Nume Prenume"
git config --global user.email "email@exemplu.com"
```
`git config` – salvează datele care apar ca autor la fiecare commit. `--global` = pentru toate proiectele.

## Pasul 1 – creează repository-ul pe GitHub
GitHub → **New repository** → nume: `jurnal-financiar-studenti` → Public → **nu** bifa „Add a README” → **Create repository**.

## Pasul 2 – comenzile din folderul proiectului
Deschide terminalul în folderul proiectului (cel care conține `docs/` și `design/`).

```bash
git init -b main
```
**init** – creează un repository Git gol în folderul curent (apare folderul ascuns `.git`). `-b main` = ramura principală se numește `main`.

```bash
git add README.md .gitignore
git commit -m "Initial commit: README si .gitignore"
```
**add** – pune fișierele în „zona de pregătire” (staging), adică alege ce intră în următorul commit.
**commit** – salvează o versiune în istoric; `-m` = mesajul care descrie schimbarea.

```bash
git add docs/SRS_Jurnal_financiar.docx
git commit -m "Adauga documentul SRS"

git add docs/uml
git commit -m "Adauga diagramele UML (Use Case si Activity)"

git add design
git commit -m "Adauga prototipul mini-card (grafice si flux bani)"
```
Același ciclu: `add` → `commit`, câte un commit pentru fiecare sarcină.

```bash
git status
git log --oneline
```
**status** – arată ce fișiere sunt modificate / pregătite. **log --oneline** – lista commit-urilor, pe scurt.

## Pasul 3 – conectează și trimite pe GitHub
```bash
git remote add origin https://github.com/NUME_UTILIZATOR/jurnal-financiar-studenti.git
git push -u origin main
```
**remote add origin** – leagă folderul local de repository-ul de pe GitHub (`origin` = numele conexiunii).
**push** – trimite commit-urile pe GitHub. `-u` memorează legătura, ca data viitoare să scrii doar `git push`.
La autentificare GitHub cere numele de utilizator și un **Personal Access Token** (Settings → Developer settings → Personal access tokens) în loc de parolă.

## Link-uri către fișiere (după push)
Înlocuiește `NUME_UTILIZATOR`:
- Repository: `https://github.com/NUME_UTILIZATOR/jurnal-financiar-studenti`
- SRS: `https://github.com/NUME_UTILIZATOR/jurnal-financiar-studenti/blob/main/docs/SRS_Jurnal_financiar.docx`
- Use Case: `.../blob/main/docs/uml/usecase.puml`
- Activity: `.../blob/main/docs/uml/activity.puml`
- Prototip: `.../blob/main/design/card_jurnal_financiar.png`

## Comenzi utile ulterior
```bash
git pull                      # descarcă modificările de pe GitHub
git add .                     # adaugă toate fișierele modificate
git commit -m "Mesaj"         # salvează versiunea
git push                      # trimite pe GitHub
```
