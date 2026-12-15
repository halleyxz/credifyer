# Credifyer

**Intelligent Certificate & Credential Verification System**

Credifyer is a web application that evaluates uploaded certificates and credentials using an evidence-based verification pipeline. It combines text extraction, issuer and organisation checks, role plausibility, internal consistency, integrity signals, and image-forensics checks.

> **Design principle:** the authenticity verdict is produced by deterministic, rule-based scoring over structured evidence. An optional language model only narrates the evidence; it does not decide the verdict.

## Core checks

| Check | Purpose |
| --- | --- |
| Text extraction | Extracts organisation, recipient, role, dates, and certificate identifiers. |
| Organisation verification | Looks for evidence that the issuing organisation exists and has a legitimate online presence. |
| Role plausibility | Checks whether the claimed role or programme is plausible for the issuer. |
| Internal consistency | Checks dates, duration, and parties for contradictions. |
| Integrity signals | Checks available signatures, QR codes, or published hashes. |
| Image forensics | Looks for signs of copy-move, splicing, removal, and retouching. |

Insufficient evidence is reported as inconclusive rather than automatically treated as fraud. The report should be used as decision support, not as a substitute for human review.

## Technology

- **Backend:** Python 3.11+, FastAPI, SQLAlchemy, Pydantic
- **Frontend:** React 19, TypeScript, Vite
- **Database:** SQLite by default; PostgreSQL can be configured
- **Testing:** pytest

## Quick start

### 1. Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`; interactive API documentation is at `http://localhost:8000/docs`.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### 3. Run tests and build

```bash
cd backend
pytest -q
```

```bash
cd frontend
npm run build
```

## Configuration

Copy `backend/.env.example` to `backend/.env` and change only the settings you need. The default setup uses SQLite and can run without external API keys. Do not commit your real `.env` file, passwords, API keys, uploaded certificates, or trained model weights.

## Source package

The source archive is stored as numbered parts in this repository because of GitHub's per-upload payload limits. Clone the repository, then join the parts into the original archive.

**Windows PowerShell**
```powershell
$parts = Get-ChildItem Credifyer_Source_Code.tar.bz2.part-* | Sort-Object Name
$out = [System.IO.File]::Create("Credifyer_Source_Code.tar.bz2")
foreach ($part in $parts) { $stream = [System.IO.File]::OpenRead($part.FullName); $stream.CopyTo($out); $stream.Dispose() }
$out.Dispose()
tar -xjf Credifyer_Source_Code.tar.bz2
```

**macOS / Linux**
```bash
cat Credifyer_Source_Code.tar.bz2.part-* > Credifyer_Source_Code.tar.bz2
tar -xjf Credifyer_Source_Code.tar.bz2
```

The archive contains the backend, frontend, privacy-safe tests, and developer documentation in their original folder structure. A fixture and its dedicated test that contained a real person's certificate details were omitted from the public source bundle.

## Repository contents and privacy

The source package intentionally excludes the separate final-submission folder. That folder contains student identifiers, contact details, and institutional evaluation records; keep those documents in an appropriately restricted location and share them only with the intended recipients.

## Important limitations

- Verification outcomes depend on the quality and availability of the source evidence.
- Network lookups can be blocked, incomplete, or unavailable.
- The optional forensic model requires appropriate trained weights; classical forensic checks can operate without them.
- A model trained only on synthetic manipulations must not be presented as validated against real-world forgeries without separate evaluation.
- Always have a qualified person review consequential credential decisions.

## License

No license has been provided in this repository. All rights are reserved unless the project owners add an explicit license.
