# Frontend

## Setup Instructions

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file based on `.env.example`:
```bash
VITE_API_URL=http://localhost:5000/api
```

3. Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

## Project Structure

```
src/
├── components/       # Reusable components
├── context/          # React context (Auth)
├── pages/            # Page components
├── services/         # API services
└── App.tsx           # Main app component with routing
```
