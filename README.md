# Laws & Policies Evaluation (CRM/CAMS)

Basic scaffold for the **Laws & Policies Evaluation** project.

## Tech Stack
- Backend: Node.js, Express
- (Later) Frontend: React

## Project Structure (current)
- `backend/package.json` – Node.js dependencies and scripts
- `backend/src/index.js` – Express server entrypoint

## How to Run (Backend)
1. Open terminal and go to the backend folder:
   ```bash
   cd "D:\cur\Project student\laws-policies-evaluation\backend"
   npm install
   ```
2. Start the dev server:
   ```bash
   npm run dev
   ```

## How to View / Test
- Check health in browser:
  - `http://localhost:4300/health`
- View sample compliance analysis:
  - `http://localhost:4300/api/compliance/sample`
  - Returns demo compliance score, risk level, issues and recommendations.

## Current Basic Features
- `/health` – simple status check
- `/api/compliance/sample` – sample compliance report for a dummy business

## Next Features (Later)
- Business profile APIs
- Law/policy rules engine endpoint
- Real compliance scoring API
- Report generation endpoint (PDF)

