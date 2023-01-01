Welcome to the kyle-nextjs13-app wiki!

# Technologies Used:
### Server
- SSR
  - React
  - NextJs creates a nodejs express server for handling React Server Side Rendering
- Apollo Server
  - Main API for user related data
  - Also used as the backend for frontend(bff) for certain data calls
Next Auth
  - Handles OAuth Signin and user creation without having to manually deal with JWT's, and session handling.
  - Used to allow OAuth Sign in and personalized data for users
### Client
- React
- useSWR || React Query || Apollo Client (TBD)
  - Used to manage server state for user specific data

 
