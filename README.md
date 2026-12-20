# Pro Resume Analyzer

A modern, responsive resume analysis web app built with React, Vite, Node.js and Express. Upload a PDF or DOCX resume to receive an ATS-style checklist, skill extraction, keyword matching against a job description, and practical improvement suggestions.

> **Important:** This project uses transparent, rule-based analysis. It does not connect to a real ATS or an AI model, and its score is an indicative checklist score rather than a hiring prediction.

## Features

- PDF and DOCX text extraction
- ATS-style resume checklist and score
- Resume word count and section detection
- Skills and keyword extraction from a built-in dictionary
- Optional job description keyword comparison
- Matched and missing keyword lists
- Actionable improvement suggestions
- Responsive dark dashboard UI
- Local processing; uploaded files are held in memory and are not saved to disk

## Requirements

- Node.js 18 or newer
- npm (included with Node.js)

## Project structure

```text
pro-resume-analyzer/
├── backend/
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── index.html
│   ├── package.json
│   └── src/
│       ├── App.jsx
│       ├── App.css
│       └── main.jsx
├── .gitignore
├── LICENSE
└── README.md
```

## Run locally

Open two terminal windows from the project root.

### 1. Start the backend

```bash
cd backend
npm install
npm run dev
```

The API runs at `http://localhost:5000`. Check `http://localhost:5000/api/health` to verify it is running.

### 2. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:5173`.

## Production build

Build the frontend:

```bash
cd frontend
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

Run the backend separately with:

```bash
cd backend
npm start
```

## Configuration

The frontend uses `http://localhost:5000` as its default API URL. To use a different backend URL, create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000
```

Restart Vite after changing environment variables. Set `CLIENT_ORIGIN` and `PORT` on the backend if you need to change the allowed frontend origin or API port.

## API

### `GET /api/health`

Returns a basic service health response.

### `POST /api/analyze`

Content type: `multipart/form-data`

| Field | Type | Required | Description |
|---|---|---:|---|
| `resume` | PDF or DOCX file | Yes | Resume file, maximum 8 MB |
| `jobDescription` | Text | No | Job description used for keyword matching |

The response includes the ATS-style score, checklist, detected skills and sections, recommendations, word count, and job-match information.

## Notes and limitations

- Scanned/image-only PDFs are not OCR processed. Use a text-based PDF or DOCX file.
- Keyword extraction uses a small built-in skill dictionary. Extend `SKILL_BANK` in `backend/server.js` for your industry.
- The checklist checks common resume signals; it cannot judge the quality or truthfulness of experience.
- Files are processed in memory and are not intentionally persisted. Avoid uploading highly sensitive personal information to any app unless you trust the environment where it is running.
- This is a starter project, not a substitute for professional career advice or a real ATS test.

## License

Released under the MIT License. See [LICENSE](LICENSE).
