# Welcome to the kyle-nextjs13-app wiki!
<br/><br/>
## This app is to help me gain a better understanding of Serverless Architecture, React 18's new features (Server Components, Streaming), Apollo Server, Auth, and React Hydration of Server rendering html, and NextJs 13's new features (app dir, Server Component by default with Streaming enabled by default).

<br/><br/>

# Technologies Used:
### Server
- SSR
  - React 18
  - NextJs creates a nodejs express server for handling React Server Side Rendering
- Apollo Server
  - Main API for user related data
  - Also used as the backend for frontend(bff) for certain data calls
Next Auth
  - Handles OAuth Signin and user creation without having to manually deal with JWT's, and session handling.
  - Used to allow OAuth Sign in and personalized data for users
### Client
- React 18
- useSWR || React Query || Apollo Client (TBD)
  - Used to manage server state for user specific data

 
