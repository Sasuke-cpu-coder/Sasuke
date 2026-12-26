# BoardTrack 2027

Mobile-first CBSE Class 10 revision tracker.

## Features
- Editable subject and chapter checklist
- Syllabus and revision status
- Automatic editable sample-paper schedule after marking a subject revision complete
- Daily three-task checklist with date-based history
- Local backup export/import
- PWA install/offline shell

## Publish
The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the site to GitHub Pages. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source if Pages is not already configured. After the workflow succeeds, the site URL is:
`https://sasuke-cpu-coder.github.io/Sasuke/`

Progress is stored locally in the user's browser. Share counts are local only; cross-device usage analytics require a backend.
