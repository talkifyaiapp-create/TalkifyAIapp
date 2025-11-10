# TalkifyAI - B2B Call Campaign Dashboard

An intelligent, client-facing dashboard for managing and analyzing B2B call campaigns, supercharged with AI insights from the Gemini API. This project is a high-fidelity prototype designed as a Telegram Mini App, showcasing a modern, responsive, and feature-rich user experience.

*(Recomendación: Graba un GIF corto mostrando la navegación, los gráficos y el modal de pago para reemplazar esta imagen de ejemplo).*

## Core Concept

TalkifyAI provides a sophisticated portal for B2B clients to monitor the performance of their outsourced call campaigns. It moves beyond simple data tables, offering a comprehensive suite with AI-driven analytics, lead management, and detailed call exploration, all within the seamless environment of a Telegram Mini App.

## ✨ Key Features

*   📈 **Campaign Analytics Dashboard**: Visualize key performance indicators (KPIs) like total calls, average duration, and conversion rates. Interactive charts display call outcomes and daily volume for a quick, clear overview.

*   🤖 **Gemini-Powered Insights**: Leverage Google's Gemini API to provide actionable intelligence.
    *   **Campaign Analysis**: Automatically generates concise insights and recommendations based on overall call data.
    *   **Lead File Analysis**: Instantly evaluates the quality of uploaded CSV lead lists, suggesting potential segments to prioritize.

*   📂 **Lead & Data Management**:
    *   Seamlessly upload new lead lists (CSV) directly into the campaign.
    *   View the connected Google Sheet (simulated) as the central data source.
    *   Submit requests for custom data extraction fields to be captured during calls.

*   📞 **Interactive Call Log**:
    *   Browse, search, and filter detailed call records.
    *   Filter logs by agent and call type (Inbound/Outbound).
    *   Download filtered call log data as a CSV file.
    *   Drill down into individual call details with an integrated audio player for recordings.

*   💳 **Multi-Faceted Payment System**:
    *   A complete, simulated payment flow for purchasing call credits/minutes.
    *   Supports multiple payment methods: **Credit Card**, **TON (via Wallet Pay)**, and **Telegram Stars**.
    *   Includes a "Share Receipt" feature using the Web Share API.

*   ⚙️ **Admin Control Panel**:
    *   A special section for administrators to create personalized purchase offers for specific users.
    *   Manage a list of administrator Telegram IDs.

*   🎨 **Modern UI/UX**:
    *   A clean, responsive interface built with **TailwindCSS**.
    *   Includes a beautiful **Light & Dark mode** with a smooth View Transition animation.
    *   Extensive use of modals for a fluid, single-page application feel.

*   👤 **Client Profile Customization**: Users can personalize their profile name and avatar, which includes an elegant image cropping tool.

## 🛠️ Tech Stack

*   **Frontend**: React, TypeScript
*   **AI**: Google Gemini API
*   **Styling**: TailwindCSS
*   **Charting**: Recharts
*   **Crypto Payments**: TonConnect UI
*   **Environment**: Configured to run as a Telegram Mini App

## 🚀 Project Status: High-Fidelity Prototype

This repository contains a **fully-featured front-end prototype**. It is designed to demonstrate the complete user experience, architecture, and potential of the application. The backend logic, database, and sensitive operations are currently simulated on the client-side for demonstration purposes.

### Path to Production:

To transition this prototype into a market-ready product, the following steps are required:
1.  **Develop a Secure Backend API**: Build a server-side application (e.g., using Node.js, Python) to handle business logic.
2.  **Migrate Logic to Backend**: Move all sensitive operations, including Gemini API calls and payment processing, to the backend to protect API keys and secure transactions.
3.  **Implement a Robust Database**: Replace mock data and `localStorage` with a proper database (e.g., PostgreSQL, MongoDB) for storing user data, call logs, and offers.
4.  **Implement Real Authentication**: Validate `initDataUnsafe` from the Telegram WebApp on the backend to secure user sessions.
5.  **Set Up a Production Build Process**: Use a bundler like Vite to optimize the application for performance.

## Getting Started

Since this project is configured to run directly in the browser using an `importmap` and CDNs, no build step is required.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/TalkifyAIapp.git
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd TalkifyAIapp
    ```

3.  **Serve the files:**
    You can use a simple local server to run the project. If you have Python installed:
    ```bash
    python -m http.server
    ```
    Or use the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in VS Code.

4.  **Open the application:**
    Open your browser and navigate to `http://localhost:8000` (or the URL provided by your local server).
