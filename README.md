# Expense Analyzer

Expense Analyzer is an Expo app for logging expenses, grouping them into categories, and reviewing spending by category and week. The browser dashboard updates as you add or delete expenses. The web and mobile apps store expenses on the device and categorize them offline. The optional Flask API runs the Skynet model.

Run the following PowerShell commands from the repository root.

## Web

```powershell
cd .\expense-analyzer-mobile
npm.cmd ci
npm.cmd run web
```

Open the address printed by Expo, usually `http://localhost:8081`. Run `npx.cmd expo export --platform web` from the app directory to export the web build to `dist/`.

## Mobile

From `expense-analyzer-mobile`, run `npm.cmd ci` and `npm.cmd start` to start the Expo development server. To compile and run an Android development build locally with Android Studio and an emulator or connected device, run `npx.cmd expo run:android` from the same directory.

To build an installable Android APK through EAS, sign in with an Expo account that has access to the project, then run:

```powershell
cd .\expense-analyzer-mobile
npm.cmd ci
$env:EAS_NO_VCS = "1"
$env:EAS_PROJECT_ROOT = (Get-Location).Path
eas.cmd build --platform android --profile preview
```

Download the APK from the build link printed by EAS.

## Optional Flask API

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\expense-analyzer-api\requirements.txt
.\.venv\Scripts\python.exe .\expense-analyzer-api\api.py
```

Check `http://127.0.0.1:5000/api/health`. The API provides `GET /api/categories` and the POST endpoints `/api/analyze-transactions`, `/api/analyze`, `/api/parse-expense`, and `/api/feedback`. For Railway, set the service root to `expense-analyzer-api`, which contains the Procfile.

To train a model locally, run `.\.venv\Scripts\python.exe -X utf8 .\expense-analyzer-api\train.py --refit-all`. The result is saved in `skynet/private/candidate/`. To try it in the API, set `SKYNET_MODEL_PATH` to the new `model.joblib` before starting Flask.
