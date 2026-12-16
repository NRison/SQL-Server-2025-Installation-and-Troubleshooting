# Upload This Project to GitHub

## Option A — Upload through the GitHub website

1. Extract `sql-server-2025-installation-troubleshooting-redacted.zip`.
2. Sign in to GitHub and create a repository named `sql-server-2025-installation-troubleshooting-redacted` (or your preferred name).
3. Private is a sensible default for any technical portfolio repository; this version has been redacted, but review it before making it public.
4. Do not initialize the new repository with a separate README, license, or `.gitignore`; those files are already included.
5. Open the repository and choose **Add file → Upload files**.
6. Drag the contents of the extracted project folder into the upload area.
7. Commit with a message such as `Add redacted SQL Server 2025 installation troubleshooting case study`.
8. Open the README and verify that screenshot links render correctly.

## Option B — Upload with Git

```bash
git init
git add .
git commit -m "Add redacted SQL Server 2025 installation troubleshooting case study"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/sql-server-2025-installation-troubleshooting-redacted.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use the URL of the repository you created.

## Final privacy review

Review the rendered images and files for Windows usernames, computer names, Windows SIDs, absolute local paths, device serial numbers, connection IDs, tokens, passwords, and product keys. Do not upload registry exports, SQL Server database files, passwords, product keys, or unredacted raw setup logs. Automated/manual redaction reduces exposure but does not replace a final human review.
