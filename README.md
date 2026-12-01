# Edusync

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Edusync-6366f1?style=for-the-badge)](https://edusync-olive.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescript-lang.org/)

**Edusync** is a modern classroom management platform that connects educators and students in one intuitive workspace. It provides dedicated dashboards, role-based access, course organization, assignment tools, progress tracking, and collaborative learning features.

## Live Preview

Visit the deployed application:

**https://edusync-olive.vercel.app**

## Project Snapshot

<p align="center">
  <img src="https://raw.githubusercontent.com/AmanPathak03/Edusync/main/public/classroom.jpg" alt="Edusync classroom preview" width="100%">
</p>

## Features

### Student Experience
- Dedicated student dashboard
- View and organize enrolled courses
- Track assignments and submissions
- Monitor learning progress
- Access classroom resources
- Role-based protected routes

### Teacher Experience
- Dedicated teacher dashboard
- Create and manage courses
- Add learning materials and assignments
- Review submissions and assessments
- Track student performance
- Organize the classroom efficiently

### Platform Features
- Teacher and student registration
- Secure login with session-based token storage
- JWT authentication verification
- Profile menu and logout support
- Responsive interface
- Light and dark theme support
- Accessible UI components built with Radix UI

## Tech Stack

| Category | Technology |
|---|---|
| Framework | Next.js 15 |
| Language | TypeScript |
| UI Library | React 19 |
| Styling | Tailwind CSS |
| Components | Radix UI |
| Forms | React Hook Form + Zod |
| Charts | Recharts |
| Package Manager | pnpm |
| Deployment | Vercel |

## Application Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/login` | User login |
| `/register` | Student or teacher registration |
| `/dashboard/student` | Student dashboard |
| `/dashboard/teacher` | Teacher dashboard |

## Authentication

Edusync uses a React authentication context that:

- Retrieves the token from `sessionStorage`
- Verifies the token through `http://localhost:8080/api/auth/check`
- Logs in through `http://localhost:8080/api/login`
- Stores the authenticated user and token for the session
- Redirects users to dashboards based on their role
- Protects dashboards through a protected-route component

> The backend currently uses a local API URL. Update this URL to your deployed backend URL before production deployment.

## Getting Started

### Prerequisites

- Node.js 18 or newer
- pnpm, npm, or yarn
- A running backend API compatible with the authentication endpoints

### Installation

```bash
git clone https://github.com/AmanPathak03/Edusync.git
cd Edusync
pnpm install
```

### Run the Development Server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
pnpm build
pnpm start
```

## Backend Configuration

The frontend authentication context currently expects the following endpoints:

```text
POST http://localhost:8080/api/login
GET  http://localhost:8080/api/auth/check
```

Login response format:

```json
{
  "token": "your-jwt-token",
  "user": {
    "id": "user-id",
    "name": "User Name",
    "email": "user@example.com",
    "role": "student"
  }
}
```

The `role` value must be either `student` or `teacher`.

## Project Structure

```text
Edusync/
├── app/
│   ├── dashboard/
│   │   ├── student/
│   │   └── teacher/
│   ├── login/
│   ├── register/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/
│   ├── profile-popup.tsx
│   ├── protected-route.tsx
│   └── theme-provider.tsx
├── contexts/
│   └── auth-context.tsx
├── hooks/
├── lib/
├── public/
├── styles/
├── package.json
└── tailwind.config.ts
```

## Development Scripts

| Command | Purpose |
|---|---|
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Run the production server |
| `pnpm lint` | Run lint checks |

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a pull request

## License

No license has been added to this repository. All rights remain with the project owner until a license is explicitly selected.

## Author

Created by [Aman Pathak](https://github.com/AmanPathak03).
