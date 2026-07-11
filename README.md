# Antigravity Culinary OS &mdash; Personalized Cooking planner

An ultra-premium, minimalist, Apple-inspired cooking planner and to-do list micro-app. It generates daily meal plans, categorized grocery checklists, smart ingredient alternatives, and budget feasibility analytics based on custom user constraints (energy levels, schedule complexity, preferences, and budget caps).

---

##  Architecture & Design Aesthetics

The interface is styled following the Apple.com product marketing design system:
*   **Minimalist Layouts**: Clean whitespace grid rules, fine border dividers, and high-end form inputs.
*   **Typography**: SF Pro system font scales with precise line weights and crisp text ratios.
*   **Glassmorphism**: Backdrop blur elements (`backdrop-filter`) and soft ambient shadows.
*   **Micro-interactions**: Fluid slide-up transitions, hover scale states, and animated checked actions.

---

## 🚀 Key Features

1.  **Daily Meal Flow**: Structured Breakfast, Lunch, and Dinner cards showing preparation durations and detailed culinary instructions.
2.  **Categorized Grocery List**: Grouped grocery items checklist (Produce, Dairy, Meat, Bakery, etc.) that updates state when checked.
3.  **Real-Time Budget Feasibility**: Responsive comparison bars comparing estimated ingredient totals against custom budget caps, flagging status warnings (e.g. Over Budget vs. Feasible Plan).
4.  **Smart Ingredient Substitutions**: Generates substitute swaps to replace expensive, allergenic, or non-dietary items.
5.  **XSS Input Sanitization**: Defensive sanitization filters run on all user inputs before executing backend or database transactions.
6.  **Full Accessibility (a11y)**: Built with semantic HTML5 elements, explicit `focus-visible:ring` focus states, ARIA descriptions (`role="progressbar"`, `aria-expanded`), and a polite screen-reader announcer (`aria-live="polite"`).

---

## 🛠️ Tech Stack & Integrations

*   **Core**: React + Vite (Vanilla JS)
*   **Styling**: Tailwind CSS v4 (using the `@tailwindcss/vite` compiler plugin)
*   **AI Service**: `@google/generative-ai` SDK (`gemini-2.5-flash` model) with smart local fallback fallback configurations
*   **Data Store**: Mock Firestore database client replicating collection, document, and transactional update interfaces (`collection`, `doc`, `getDoc`, `setDoc`, `runTransaction`)

---

## ⚙️ Setup & Installation

### 1. Install Dependencies
Initialize dependencies:
```bash
npm install
```

### 2. Configure Gemini AI API Key
The application leverages the Google Gemini API. To query real-time AI generation, provide an API key in one of two ways:
*   Create a `.env` file in the root directory and add:
    ```env
    VITE_GEMINI_API_KEY=your_gemini_api_key_here
    ```
*   Or open the application in the browser, click the **Configure Gemini API Key** button in the header, and paste your API key.
*(If no API key is supplied, the app automatically runs a high-fidelity local fallback engine based on your metrics.)*

### 3. Run Development Server
Start the local server:
```bash
npm run dev
```
Navigate to: [http://localhost:5173/](http://localhost:5173/)

### 4. Build for Production
Compile optimized static production files:
```bash
npm run build
```

---

## 🧪 Running Automated Tests

A dedicated test suite is provided to verify critical budget, sanitization, and transaction states. Run the tests using Node.js:

```bash
node src/tests/calculations.test.js
```

### Verified Test Parameters
*   **Sanitization Filters**: Assures HTML tag stripping and character escaping works (XSS protection).
*   **Budget Limit Math**: Validates that budget caps correctly flag overage thresholds.
*   **Firestore Database Mock**: Assures mock data gets stored correctly and transactions mutate values safely.
