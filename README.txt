Deax - College Reuse Hub (Final Pack)
Prepared for: Rutuja Sarpe

WHAT'S INCLUDED
- app.py (Flask application)
- templates/ (index, add_item, item)
- static/ (style.css, uploads/)
- requirements.txt

IMPORTANT: This package does NOT include files from your Render instance.
If you want to preserve your existing listings and images, before uploading this pack:
  1. Download items.db from your server (or use the local items.db if you have it).
  2. Copy items.db into the root of this project.
  3. Copy contents of your live static/uploads/ into this project's static/uploads/.
That ensures existing listings and photos remain visible.

QUICK START (local)
1. python -m venv venv
2. source venv/bin/activate  # mac/linux  OR  venv\Scripts\activate  (Windows)
3. pip install -r requirements.txt
4. python app.py
5. Open http://127.0.0.1:5000

DEPLOY (Render.com)
1. Upload these files to a GitHub repo (create new repo or overwrite).
2. In Render, create a new Web Service connected to that repo.
   - Build Command: pip install -r requirements.txt
   - Start Command: python app.py
3. Deploy latest commit.
