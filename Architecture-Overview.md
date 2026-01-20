# Architecture Overview

AloeSplit is built with a modern, high-performance stack designed for scalability and user experience.

## Technology Stack

### Frontend (Client)
*   **Framework**: [React 19](https://react.dev/)
*   **Language**: TypeScript
*   **Build Tool**: [Vite](https://vitejs.dev/)
*   **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
*   **State Management**: [Zustand](https://github.com/pmndrs/zustand) (with `persist` middleware for offline support)
*   **Routing**: React Router DOM
*   **Icons**: Lucide React

### Backend (Serverless)
*   **Platform**: [Supabase](https://supabase.com/)
*   **Database**: PostgreSQL 15+
*   **Auth**: Supabase Auth (JWT)
*   **API**: PostgREST (auto-generated from DB schema) + Edge Functions (Deno) for complex logic.

## Key Concepts

### Offline-First Design
The application uses a **local-optimistic** strategy.
1.  **Action**: User creates an expense.
2.  **Local Update**: UI updates immediately (Zustand store).
3.  **Background Sync**: The data is sent to Supabase.
4.  **Reconciliation**: If the server rejects the change (e.g., permissions), the UI is rolled back.

### Security
*   **RLS (Row Level Security)**: Database policies ensure strict data isolation.
    *   `Profiles`: Publicly readable (limited fields), editable only by owner.
    *   `Groups`: Visible only to members via a `group_members` junction table.
    *   `Expenses`: Visible only if the user is a member of the parent group.
