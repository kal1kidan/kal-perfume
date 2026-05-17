# Ruham Perfumes

Ruham Perfumes is a premium, high-end e-commerce mobile application interface built with React, Vite, and Tailwind CSS. The app provides a luxurious and cinematic shopping experience for boutique fragrances.

## 🌟 Features

*   **Cinematic UI/UX:** A minimalist, editorial-style aesthetic featuring a luxury color palette (dark backgrounds with subtle gold/nude accents).
*   **Smooth Animations:** Fluid transitions powered by `motion/react` for an engaging user experience, including a splash screen and onboarding flow.
*   **Modern Architecture:** A cleanly structured React application utilizing modular components and functional hooks.
*   **Complete Shopping Flow:** Includes product discovery (Home), detailed views, cart management, and a seamless checkout simulation.
*   **AI Integration Ready:** Configured with Google GenAI capabilities for intelligent product recommendations and search.

## 🚀 Tech Stack

*   **Framework:** React 19 + TypeScript
*   **Build Tool:** Vite 6
*   **Styling:** Tailwind CSS 4
*   **Icons:** Lucide React
*   **Animations:** Framer Motion (`motion/react`)
*   **AI:** Google GenAI API

## 📁 Project Structure

```
src/
├── components/      # Reusable UI components (Navigation, Cards, etc.)
├── data/            # Static product data and models (Perfumes)
├── screens/         # Main application screens (Home, Detail, Checkout, etc.)
├── App.tsx          # Main routing and state management
├── main.tsx         # Application entry point
└── index.css        # Global styles and Tailwind configuration
```

## 🛠️ Getting Started

### Prerequisites

*   Node.js (v18 or higher recommended)
*   npm or yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/kal1kidan/kal-perfume.git
    cd kal-perfume
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Set up environment variables:
    Copy the `env.example` file to `.env` and configure your API keys (e.g., Google Gemini API key if using AI features).
    ```bash
    cp env.example .env
    ```

4.  Start the development server:
    ```bash
    npm run dev
    ```

The application will be available at `http://localhost:3000`.

## 📦 Build for Production

To create a production-ready bundle, run:

```bash
npm run build
```

You can preview the production build using:

```bash
npm run preview
```