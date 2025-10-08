# Pluggy.ai Banking Authentication MVP

## Overview
This project is a minimalist MVP designed to test Pluggy.ai credentials through a banking authentication flow via QR code. It enables users to select a Brazilian bank, input their CPF, and connect their bank account using Pluggy's official widget that displays a QR code for authentication. The system aims to provide a reliable and user-friendly banking integration solution, drawing inspiration from leading fintech designs like Stripe, Plaid, and Nubank.

## User Preferences
Preferred communication style: Simple, everyday language (Portuguese).

## System Architecture

### Frontend
- **Framework**: React 18 with TypeScript.
- **Build System**: Vite for development and serving from `client/`.
- **Routing**: Wouter for client-side navigation.
- **UI/UX**:
    - Shadcn/ui (New York variant) with Radix UI primitives.
    - Tailwind CSS for styling with custom design tokens.
    - Theming with light/dark mode support using HSL values.
    - Design principles emphasize trust, clean interfaces, and progressive disclosure.
- **State Management**:
    - TanStack Query for server state and data fetching.
    - Local React state for UI flow control.
    - Custom hooks for responsiveness and toast notifications.
- **Multi-Step Flow**: Implements a wizard-style flow with three steps: Bank Selection, CPF Entry, and Pluggy Widget integration for QR code authentication.
- **Layout**: Persistent header, sidebar navigation, and the Pluggy widget operating within a modal for a fluid user experience.

### Backend
- **Framework**: Express.js on Node.js with ESM modules and TypeScript.
- **API Design**: RESTful endpoints under `/api`, primarily `GET/POST /api/pluggy/connect-token` for generating Pluggy authentication tokens. Includes logging and error handling middleware.
- **Authentication Flow**: The backend orchestrates Pluggy authentication by first obtaining an API key using client credentials, then generating a connect token with a unique client user ID, and finally returning an access token to the frontend.
- **Multi-User Configuration**: Supports custom Pluggy credentials (Client ID, Client Secret) provided by users via headers (`X-Pluggy-Client-Id`, `X-Pluggy-Client-Secret`), with a fallback to Replit Secrets if user-provided credentials are not present.

### Core Features
- **Bank Selection Interface**: Responsive grid with search and visual feedback.
- **CPF Input with Validation**: Automatic masking and real-time validation.
- **Pluggy Widget Integration**: Secure generation of connect tokens via the backend, utilizing the `react-pluggy-connect` official widget for QR code, OAuth, and other authentication methods.
- **Status and Feedback**: Progress indicators, success/error messages with animations, and navigation.
- **Responsive Design**: Mobile-first approach with adaptive components.
- **Dashboard**: Displays connected banks, accounts with balances, and transactions/invoices. Includes empty states and real-time synchronization.

## External Dependencies

- **Pluggy.ai**: Primary service for banking data aggregation.
    - Requires `PLUGGY_CLIENT_ID` and `PLUGGY_CLIENT_SECRET`.
    - API Endpoints: `https://api.pluggy.ai/auth` (for API key) and `https://api.pluggy.ai/connect_token` (for connect token).
    - Frontend Component: `react-pluggy-connect` widget.
- **Design System**:
    - Google Fonts CDN (Inter font family).
    - Radix UI primitives.
    - Tailwind CSS with PostCSS.
- **Type Safety & Validation**: Zod for runtime validation and type inference, with shared schemas between client and server.

## Recent Changes

### 2025-10-08: Replit Environment Setup (GitHub Import - Completed)
- ✅ Installed all npm dependencies successfully (including missing nanoid package)
- ✅ Configured development workflow on port 5000 with Vite dev server
- ✅ Verified Vite configuration includes `allowedHosts: true` for Replit proxy support
- ✅ Configured deployment settings using autoscale with build and start scripts
- ✅ Database (PostgreSQL) is configured but not currently used in application
- ✅ Application tested and verified working:
  - Home page displays banking connection interface correctly
  - Dashboard shows empty state with option to connect first bank
  - All navigation and UI components rendering correctly
  - Server running successfully on port 5000 with Express + Vite middleware
- ℹ️ Note: Pluggy API credentials (PLUGGY_CLIENT_ID, PLUGGY_CLIENT_SECRET) are optional and can be:
  - Set as environment variables in Replit Secrets, OR
  - Provided via HTTP headers (X-Pluggy-Client-Id, X-Pluggy-Client-Secret) for multi-tenant support

## Replit Environment Configuration

### Development Setup
- **Port**: 5000 (frontend and backend on same port)
- **Host**: 0.0.0.0 (configured in vite.config.ts and server/index.ts)
- **Proxy Support**: allowedHosts: true (configured in server/vite.ts)
- **Workflow**: `npm run dev` starts Express server with Vite middleware

### Deployment Configuration
- **Target**: Autoscale (stateless web application)
- **Build**: `npm run build` (compiles Vite frontend and esbuild backend)
- **Run**: `npm run start` (runs production server)

### Environment Variables Required
- `PLUGGY_CLIENT_ID`: Pluggy API client ID (optional, can be provided via headers)
- `PLUGGY_CLIENT_SECRET`: Pluggy API client secret (optional, can be provided via headers)
- `DATABASE_URL`: PostgreSQL connection string (configured but not used)