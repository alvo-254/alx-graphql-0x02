# ALX GraphQL - Rick and Morty Episodes Query

## Description
This is a continuation of the ALX GraphQL project, adding functionality to query Rick and Morty episodes with pagination in a Next.js app.

## Features
- Apollo Client integration
- Pagination support
- TypeScript interfaces for strong typing
- Tailwind CSS styling

## Setup

### 1️⃣ Clone and enter the project
```bash
git clone <your-repo-url>
cd alx-graphql-0x02/alx-rick-and-morty-app
2️⃣ Install dependencies
bash
Copy
Edit
npm install
3️⃣ File Structure
pgsql
Copy
Edit
graphql/
  apolloClient.ts
  queries.ts
interfaces/
  index.ts
components/
  common/
    EpisodeCard.tsx
pages/
  _app.tsx
  index.tsx
4️⃣ Run the project
bash
Copy
Edit
npm run dev
Visit: http://localhost:3000

Usage
Use "Next" and "Previous" buttons to paginate through episodes.

Each card displays:

Episode name

Air date

Episode code
