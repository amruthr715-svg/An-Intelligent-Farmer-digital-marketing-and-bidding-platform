# AgriConnect AI — Full-stack presentation prototype

Farmer-to-market direct trading and bidding platform. Based on the supplied project statement.

## Included
- Farmer/buyer registration and login (JWT)
- Crop listings and marketplace search
- Buyer bids and farmer bid acceptance
- Simulated buyer wallet and transaction history
- Farmer loyalty points
- Equipment/seed/fertilizer catalog
- Sample market comparison endpoint (clearly marked sample, not live rates)
- Rule-based AI assistant endpoint
- Admin summary endpoint
- React dashboard UI

## Run locally
### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
API docs: http://localhost:8000/docs

### Frontend (new terminal)
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

Register separate farmer and buyer accounts to demo. Buyer needs sandbox wallet funds before placing a bid. Farmer can review and accept bids.

## Important demo limitations
This is a presentation prototype, not a production payment or AI system. Wallet top-ups are simulated; no real payment is taken. Market values are sample values, not live Agmarknet data. The assistant is rule-based. Browser speech recognition is optional and browser-dependent; the UI demonstrates voice input but does not provide certified support for all 22 scheduled languages. Equipment catalog checkout, real SMS OTP, image uploads, WebSocket live bidding, live data feeds, and production admin controls need integration before deployment.

## Before deployment
Use environment secrets, HTTPS, verified OTP, strict role-based admin provisioning, rate limiting, validation, audit logging, secure payment provider integration, privacy policy, and production database.
