# Technologies Used:
### Server
- SSR
  - **React 18**
  - **NextJs** creates a nodejs express server for handling React Server Side Rendering
- **Apollo Server**
  - Main API for user related data
  - Also used as the backend for frontend(bff) for certain data calls
  - I am used to/familiar with Apollo GraphQL Server, so I decided to go with this instead of creating a REST API
- **MongoDB**
  - NoSql db made it simple and quick to store data already in JSON format
  - Free tier perfect for my needs.
  - May migrate to Postgres db in the future.
- **NextAuth**
  - Handles OAuth Signin and user creation without having to manually deal with JWT's, and session handling.
  - Used to allow OAuth Sign in and personalized data for users
### Client
- **React 18**
- **TailwindCSS**
  - Handles Styling Components.
  - Uniform way of styling via class names with all the normal customizability of CSS. This helps create a standard for devs and an easy way to start developing a design system.
  - There is an initial, not so steep, learning curve. But once learned, styling become fast, easy, and daresay, even fun now.
- **useSWR** || **React Query** || **Apollo Client** (TBD)
  - Used to manage/sync server state with client state for user specific data, as well as handle client side caching and revalidating data.
  - Starting off with useSWR since very simple and quick to get setup for my needs.
  - However it looks like React Query has better dev tools and a bigger community with the same features as useSWR, just a little bit more learning to do with all the features it provides