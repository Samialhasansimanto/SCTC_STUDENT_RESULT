# SCTC Student Result Portal

A responsive, GitHub Pages-ready result portal for Sristy Computer & Training Centre.

## Included
- `index.html` — website and result search interface
- `results.json` — student result data
- `assets/sctc-logo.webp` — supplied SCTC logo
- `assets/sctc-centre-banner.webp` — supplied centre banner

## Publish the website on GitHub Pages

1. Sign in to https://github.com and create a new **Public** repository. Suggested name: `sctc-result-portal`.
2. Open the repository and choose **Add file → Upload files**.
3. Extract this ZIP on your computer. Upload the contents inside the `sctc-result-portal` folder (not the ZIP itself). Make sure `index.html` and `results.json` are in the repository's top/root level, and the `assets` folder is also at the root.
4. Scroll down and click **Commit changes**.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then click **Save**.
8. Wait a few minutes. GitHub will show your website address in **Settings → Pages**, usually:
   `https://YOUR-USERNAME.github.io/sctc-result-portal/`
9. Open that link and test with the demo registration number below.

## Add or update students

Open `results.json` in GitHub and click the pencil/edit icon. Add student records in the same format:

```json
{
  "name": "Student Full Name",
  "registration": "SCTC-2026-002",
  "course": "Computer Office Application",
  "batch": "January 2026",
  "exam": "Final Examination 2026",
  "subjects": [
    {"name": "Computer Fundamentals", "marks": 85, "fullMarks": 100},
    {"name": "Microsoft Word", "marks": 90, "fullMarks": 100}
  ]
}
```

Separate multiple student records with commas inside the outer `[` and `]`. Keep registration numbers unique. Marks and full marks should be numbers. After editing, click **Commit changes**; the live website will update shortly.

## Demo login
- Registration number: `SCTC-2026-001`

Replace the demo record with real student data before publishing.

## Important privacy note
This is a static GitHub Pages website. The `results.json` file is publicly downloadable, and visitors may inspect all records in it. Anyone who knows or obtains a student's registration number can search for that student's result, and technically motivated visitors can view the full JSON file. Do not upload private/sensitive information or use this setup if marks must be confidential. For confidential results, use a server/database with proper authentication.

## Centre information displayed
- Address: Hazi Malek Master Complex (1st Floor), Mawna Chowrasta, Sreepur, Gazipur - 1740
- Email: sristycomputer.tc@gmail.com
- WhatsApp/Phone: 01305-225525, 01721-938445
- CEO: Engr. Sami Al Hasan Simanto
