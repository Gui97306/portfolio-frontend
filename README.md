# Portfolio Website - Frontend

A modern, responsive portfolio website built with React and Vite, featuring a Jobs-inspired minimalist design with a beautiful pink and green color theme.

## Live Sites

- **Frontend (Live Website):** https://portfolio-pink-green.vercel.app
- **Backend (API):** https://portfolio-api-pink-nu.vercel.app

## Source Code

- **Frontend Repository:** https://github.com/Gui97306/portfolio-frontend
- **Backend Repository:** https://github.com/Gui97306/portfolio-backend

## Features

- **Home Page:** Hero section with animated background, about section, and skills showcase
- **Projects Page:** Display portfolio projects with links to GitHub repos and live demos
- **Blog Page:** Read and browse blog posts with full article view
- **Contact Page:** Send messages through a contact form
- **User Authentication:** Register, login, and manage your account
- **Admin Dashboard:** Create, edit, and delete projects and blog posts (protected route)
- **Comments System:** Add comments to blog posts (authenticated users)
- **Responsive Design:** Works beautifully on desktop, tablet, and mobile devices

## Tech Stack

- **React 19** - UI Library
- **Vite 7** - Build Tool
- **React Router DOM 7** - Client-side Routing
- **Axios** - HTTP Client
- **CSS3** - Styling with CSS Variables and Gradients

## Design Theme

The website features a **Jobs-style minimalist design** with:
- **Primary Color:** Pink (#FF6B9D)
- **Secondary Color:** Green (#50C878)
- **Clean typography** using system fonts
- **Smooth animations** and transitions
- **Glassmorphism effects** on header and footer

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Gui97306/portfolio-frontend.git
cd portfolio-frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file (optional - for custom API URL):
```env
VITE_API_URL=https://portfolio-api-pink-nu.vercel.app/api
```

4. Start the development server:
```bash
npm run dev
```

5. Open your browser and visit `http://localhost:5173`

### Connecting to the Backend API

By default, the frontend connects to the deployed backend API at:
```
https://portfolio-api-pink-nu.vercel.app/api
```

To connect to a local backend:
1. Start the backend server (see backend repository)
2. Create a `.env` file with:
```env
VITE_API_URL=http://localhost:5001/api
```

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
portfolio-frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Header.jsx / Header.css
│   │   ├── Footer.jsx / Footer.css
│   │   ├── ProjectCard.jsx / ProjectCard.css
│   │   ├── BlogPostCard.jsx / BlogPostCard.css
│   │   └── ProtectedRoute.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── Home.jsx / Home.css
│   │   ├── Projects.jsx / Projects.css
│   │   ├── Blog.jsx / Blog.css
│   │   ├── BlogDetail.jsx / BlogDetail.css
│   │   ├── Contact.jsx / Contact.css
│   │   ├── Login.jsx / Register.jsx / Auth.css
│   │   └── Admin.jsx / Admin.css
│   ├── services/
│   │   └── api.js
│   ├── App.jsx / App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── vercel.json
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## License

This project is open source and available under the MIT License.
