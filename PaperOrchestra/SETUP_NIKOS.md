# PaperOrchestra — σημειώσεις εγκατάστασης

Αντίγραφο του [Ar9av/PaperOrchestra](https://github.com/Ar9av/PaperOrchestra)
(commit `fcf8a38`, άδεια MIT — βλ. `LICENSE`).

## Εγκατάσταση (Python 3.11)

Με conda:

```bash
conda create -n paper_orchestra python=3.11
conda activate paper_orchestra
pip install -r requirements.txt
```

Χωρίς conda:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Χρήση

Τα skills (`skills/*/SKILL.md`) εκτελούνται από τον coding agent (Claude Code κ.λπ.).
Είσοδοι: `workspace/inputs/idea.md` και `workspace/inputs/experimental_log.md`.
Προαιρετικά: `bash setup.sh` για σύνδεση των skills στους φακέλους των agents.
