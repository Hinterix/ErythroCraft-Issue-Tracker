# One-time GitHub setup

1. Sign in to GitHub with an account that can create repositories in **ErythroCraft**.
2. Open https://github.com/organizations/ErythroCraft/repositories and choose **New repository**.
3. Name: **Issue-Tracker**. Set **Public**. Leave **Add a README** unchecked if you plan to push this archive with Git.
4. Push the extracted project to the new repository (commands below). Only README, SETUP and issue-form YAML files are included; no private source code.
5. In **Settings → General → Features**, verify **Issues** is enabled. GitHub will recognize the three Issue Forms automatically.
6. Test https://github.com/ErythroCraft/Issue-Tracker/issues/new/choose, then use that link on CurseForge project pages.

```powershell
git init
git add .
git commit -m "Initialize central ErythroCraft issue tracker"
git branch -M main
git remote add origin https://github.com/ErythroCraft/Issue-Tracker.git
git push -u origin main
```

Git requires an authenticated GitHub account with write access to the repository. If you already initialized with a README on GitHub, pull/reconcile before pushing instead of force pushing.

Optional: Add labels manually in **Issues → Labels**, such as `status:needs-triage`, `status:confirmed`, `status:fixed`, `type:bug`, `type:compatibility`, `type:feature`. Labels are not mandatory for the forms to work.

**Important:** Anything placed in this issue-tracker repository, including submissions, is public. Do not publish unreleased technical details or sensitive information in a report.
