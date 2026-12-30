# ace-group-chat
# ACE Private Group Chat (PWA + FastAPI + SQLite)

A minimal, private 10-slot group chat app (6 active friends + 4 reserved slots) with an embedded Gemini-powered AI friend named **ACE**.

## Default Accounts (Change PINs immediately!)
- Slot 1 (Admin/Owner): username `admin` / PIN `1234`
- Slots 2–6 (Active): `friend2`/`2222`, `friend3`/`3333`, `friend4`/`4444`, `friend5`/`5555`, `friend6`/`6666`
- Slots 7–10 (Reserved): inactive by default — activate/rename/set PIN from the **Slots** button as Admin.

## Local Run
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # Add your GEMINI_API_KEY
uvicorn app.main:app --reload
