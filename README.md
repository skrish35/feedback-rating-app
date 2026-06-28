# Feedback Rating App

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview
The Feedback Rating App is a simple React application that demonstrates how to build a full‑stack feedback system using a mock REST API powered by **json‑server**. Users can create, edit, and delete feedback entries, with real‑time updates reflected in the UI.

## Features
- Add new feedback with rating and comments
- Edit existing feedback
- Delete feedback entries
- Persist data using a mock REST API (`json-server`)
- Global state management via React Context API
- Styled with Styled Components

## Tech Stack
- **Frontend:** React 18, Styled Components
- **Backend (mock):** json-server
- **State Management:** React Context API
- **Tooling:** npm, Create React App

## Getting Started

### Prerequisites
- Node.js (v14 or later)
- npm (comes with Node)

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/feedback-rating-app.git
cd feedback-rating-app

# Install dependencies
npm install
```

### Running the Application

1. **Start the mock API**

   ```bash
   npm run server
   ```

   This will launch `json-server` on `http://localhost:5000`.

2. **Start the React development server**

   In a new terminal window/tab:

   ```bash
   npm start
   ```

   Open your browser at `http://localhost:3000` to see the app.

### Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Runs the React app in development mode |
| `npm run build` | Builds the app for production |
| `npm run server` | Starts json-server with `db.json` as the data source |
| `npm test` | Launches the test runner (if any) |

## Usage Example

1. Click **Add Feedback** to open the form.
2. Choose a rating (1‑10) and type your comment.
3. Press **Send** to submit. The feedback appears in the list.
4. Use the edit (pencil) or delete (trash) icons on each feedback item to modify or remove it.

## Contributing

We welcome contributions! Please see the [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct, the process for submitting pull requests, and guidelines for developing new features.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

