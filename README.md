# AI Resume Analyzer

Compare a PDF résumé with a job description. The app presents an ATS score, category feedback and a summary. Treat the score as a review aid. Employers use their own criteria.

## Try a review

1. Sign in with Puter and open the [upload page](./app/routes/upload.tsx).
2. Use a fictional PDF résumé and a sample job description. Add the role and company.
3. Compare the feedback with the PDF before changing the wording.

## Data handling

The app uses [Puter](./app/lib/puter.ts) for files, saved review data and AI features. Use sample documents when demonstrating the app. The [wipe page](./app/routes/wipe.tsx) deletes the listed files and clears the app’s key-value store in bulk. Check the list carefully before using it.

## Local development

```sh
npm ci
npm run dev
```

Run `npm run typecheck` and `npm run build` before deployment. Start the built server with `npm start`.

The [PDF converter](./app/lib/pdf2img.ts) prepares the preview. The [results route](./app/routes/resume.tsx) displays the review alongside the document.
