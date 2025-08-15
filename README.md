# MediGuard AI

MediGuard AI is a prescription analysis tool that helps identify potential drug interactions, dosage issues, and recalls. It combines a Next.js frontend with a Flask backend API.

## Project Structure

- **Frontend**: Next.js application with React components
- **Backend**: Flask API for prescription analysis

## Setup and Installation

### Prerequisites

- Node.js (v18+)
- Python (v3.8+)
- npm or pnpm

### Installation

1. Clone the repository
2. Install frontend dependencies:
   ```bash
   npm install
   # or
   pnpm install
   ```
3. Install backend dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

### Start the Backend API

```bash
python scripts/run_api.py
```

This will start the Flask API server at http://localhost:5000.

### Start the Frontend

```bash
npm run dev
# or
pnpm dev
```

This will start the Next.js development server at http://localhost:3000.

## API Endpoints

- `GET /api/health` - Health check endpoint
- `POST /api/analyze` - Analyze a prescription image
- `POST /api/generate-report` - Generate a PDF report

## Integration Details

The frontend communicates with the backend through the API client located at `lib/api-client.ts`. The API client provides functions for:

- Analyzing prescriptions
- Generating PDF reports
- Checking API health

The Next.js application is configured with a proxy that forwards requests from `/api/*` to the Flask backend during development.

## Alternative Streamlit Interface

The application also includes a Streamlit interface that can be run as an alternative to the Next.js frontend:

```bash
python scripts/run_streamlit.py
```

This will start the Streamlit app at http://localhost:8501.