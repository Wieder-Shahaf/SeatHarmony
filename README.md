# SeatHarmony

SeatHarmony helps wedding planners turn a guest spreadsheet into a seating plan. Choose a venue, import guests, compare assignments, and review the tables on a floor map before exporting the result.

![SeatHarmony’s final floor map with tables arranged in the venue](docs/screenshots/final-review-map.jpeg)

**Try the 85-guest example.** In the planner, choose *Get Started*, upload the sample CSV, and continue to the final review. The screenshot shows the result if the hosted demo is unavailable. The saved floor map shows 85 guests seated across 12 tables. [Hosted app](https://seatharmony-frontend.onrender.com) · [Sample guest list](docs/data/Example_Small_85_Guests.csv) · [Recommendation screen](docs/screenshots/recommendations.jpeg)

## How the planner decides

The Gurobi model assigns guests to tables using remaining capacity, group membership, and relationship preferences. The search explores different preference weights to produce candidate plans. Llama, accessed via Groq, supplies explanations for the planner. The distinction matters when reviewing a recommendation: the assignment and its explanation come from different components. [Optimizer](backend/optimizer.py) · [API](backend/api.py)

<details>
<summary>Run the React frontend and Python API locally</summary>

Use a Python virtual environment and Node.js. Solving requires a Gurobi license. For Web License Service, set `GRB_WLSACCESSID`, `GRB_WLSSECRET`, and `GRB_LICENSEID` in `backend/.env`. Add `GROQ_API_KEY` for generated explanations.

From the repository root, start the API:

```bash
python -m pip install -r backend/requirements.txt -r tree-of-thought-llm/requirements.txt
python -m pip install -e tree-of-thought-llm
uvicorn backend.api:app --reload
```

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open <http://localhost:3000>. [Backend dependencies](backend/requirements.txt) · [Frontend configuration](frontend/vite.config.ts)

</details>
