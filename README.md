# Expense Analyzer

Из корня репозитория на Windows открой PowerShell.

## Веб-версия

```powershell
cd .\expense-analyzer-mobile
npm.cmd ci
npm.cmd run web
```

## Android APK для тестирования

```powershell
cd .\expense-analyzer-mobile
npm.cmd ci
$env:EAS_NO_VCS = "1"
$env:EAS_PROJECT_ROOT = (Get-Location).Path
eas.cmd build --platform android --profile preview
```

Инструкции для мобильной части находятся в [expense-analyzer-mobile/README.md](expense-analyzer-mobile/README.md), для API и ML — в [expense-analyzer-api/README.md](expense-analyzer-api/README.md).
