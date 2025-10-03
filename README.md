# Password Generator (React)

A simple and customizable password generator built with React. This project allows users to generate strong, random passwords based on selected criteria such as length, inclusion of uppercase/lowercase letters, numbers, and symbols.

## Features

-   Generate secure random passwords
-   Select password length
-   Toggle inclusion of:
    -   Uppercase letters
    -   Lowercase letters
    -   Numbers
    -   Symbols
-   Copy generated password to clipboard
-   Responsive and modern UI

## Built With

-   [React](https://react.dev/) (Vite + React template)
-   Functional components and React Hooks
-   CSS for styling

## Getting Started

### Prerequisites

-   Node.js (v16 or above recommended)
-   npm or yarn

### Installation

1. Clone the repository or download the project folder.
2. Navigate to the project directory:
    ```bash
    cd passwordGenerator
    ```
3. Install dependencies:
    ```bash
    npm install
    # or
    yarn install
    ```

### Running the App

Start the development server:

```bash
npm run dev
# or
yarn dev
```

Open your browser and go to [http://localhost:5173](http://localhost:5173) to use the app.

## Project Structure

```
passwordGenerator/
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   ├── assets/
│   └── components/
├── package.json
├── vite.config.js
└── README.md
```

-   **components/**: Contains reusable React components.
-   **App.jsx**: Main application logic and UI.
-   **main.jsx**: Entry point for React.

## How It Works

-   Users select desired password options (length, character types).
-   Click "Generate" to create a new password.
-   Click the copy button to copy the password to the clipboard.

## Customization

You can extend this project by adding features such as:

-   Password strength indicator
-   Save password history
-   Dark mode
-   Export passwords

## License

This project is open source and free to use for learning and personal projects.
