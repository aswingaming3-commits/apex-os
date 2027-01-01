APEX OS v4.8 — Verified Sheet Sync + Gym_Workout_Log Bridge
===========================================================
1. GitHub Pages Deploy:
   - Upload index.html and manifest.json to your apex-os GitHub repo.
2. Google Apps Script Deploy (REQUIRED for Gym_Workout_Log & verified sync):
   - Open your Master Google Sheet -> Extensions -> Apps Script.
   - Replace Code.gs with AppsScript_Code.txt.
   - Click Deploy -> Manage deployments -> Edit (pencil) -> Version: New version -> Deploy.
   - Confirm "Execute as: Me" and "Who has access: Anyone".
3. Verification:
   - Finish any workout in APEX OS. The top-right badge now ONLY turns green ("Synced")
     after Google Sheet confirms the write; otherwise it turns red ("Sync Failed").
   - Every logged set/rep is written to BOTH APEX_STATE!A1 (workoutHistory) and the
     readable Gym_Workout_Log tab so Jarvis & Fitness Coach can read every rep live.
