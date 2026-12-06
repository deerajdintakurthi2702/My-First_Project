# APIs Used in QBMS Project

## 1. Supabase API

The Question Bank Management System (QBMS) uses Supabase as its backend
service for database operations and user authentication.

### Features implemented

-   User sign-up and sign-in
-   User profile management
-   Subject and unit management
-   Question bank management
-   Question paper management
-   Review and approval management
-   Student test result management

## 2. Supabase Client Library

The project uses the `@supabase/supabase-js` library to connect the
React application with the Supabase backend and perform database
operations, including:

-   `SELECT` -- retrieve records
-   `INSERT` -- add records
-   `UPDATE` -- modify records
-   `DELETE` -- remove records

The code also uses Supabase Authentication methods such as `signUp`,
`signInWithPassword`, `getUser`, and `signOut`.

## 3. Configuration

The Supabase connection is configured using these environment variables:

-   `VITE_SUPABASE_URL`
-   `VITE_SUPABASE_ANON_KEY`

These values should be stored in a local environment file and should not
be replaced with real secret keys in public documentation.

## 4. Note

This documentation is based on the Supabase integration code inspected
in the QBMS project. The presence of the `@google/genai` package in
`package.json` alone does not confirm that the Gemini API is actively
used, so it is not listed here as an implemented API.
