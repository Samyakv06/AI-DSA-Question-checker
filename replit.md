# CodeBattle Learn

## Overview

CodeBattle Learn is a cyberpunk-themed coding practice platform that combines competitive programming with AI-powered learning. Users can solve coding problems in a Monaco editor and compare their solutions against AI-generated answers using Google's Gemini API. The platform features a modern cyberpunk design with neon colors, split-screen coding interface, and real-time performance metrics to create an engaging learning experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The frontend is built using React with TypeScript, following a modern component-based architecture:

- **Framework**: React 18 with TypeScript for type safety
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management
- **UI Components**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom cyberpunk theme variables
- **Code Editor**: Monaco Editor for syntax highlighting and code editing
- **Animations**: Framer Motion for smooth UI transitions

### Backend Architecture
The backend follows a simple Express.js REST API pattern:

- **Framework**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **AI Integration**: Google Gemini API for generating code solutions and explanations
- **Storage**: In-memory storage with planned database migration
- **API Design**: RESTful endpoints for problems, solutions, and user interactions

### Database Schema
The application uses a PostgreSQL database with the following core entities:

- **Users**: Authentication and user profiles
- **Problems**: Coding challenges with metadata, examples, and test cases
- **User Problems**: Tracking user attempts and solutions
- **AI Solutions**: Cached AI-generated solutions and explanations

### Key Features
- **Split-screen Arena**: User code editor on left, AI solution reveal on right
- **Problem Library**: Categorized coding problems with difficulty levels and topics
- **Performance Metrics**: Runtime, memory usage, and typing speed tracking
- **AI Comparison**: Real-time comparison between user and AI solutions
- **Cyberpunk Theme**: Dark theme with neon accent colors and custom fonts

### Development Workflow
- **Build System**: Vite for fast development and optimized production builds
- **Database Migrations**: Drizzle Kit for schema management
- **Type Safety**: Shared TypeScript types between frontend and backend
- **Development Server**: Hot reload with Vite middleware integration

## External Dependencies

### Core Dependencies
- **React Ecosystem**: React, React DOM, React Router (Wouter)
- **State Management**: TanStack React Query for server state
- **UI Framework**: Radix UI primitives with Shadcn/ui components
- **Styling**: Tailwind CSS with PostCSS processing
- **Code Editor**: Monaco Editor for VS Code-like editing experience
- **Animations**: Framer Motion for UI transitions

### Backend Services
- **Database**: Neon PostgreSQL serverless database
- **ORM**: Drizzle ORM with PostgreSQL adapter
- **AI Service**: Google Gemini API for solution generation
- **Session Management**: Connect-pg-simple for PostgreSQL session storage

### Development Tools
- **Build Tool**: Vite with React plugin and runtime error overlay
- **TypeScript**: Strict type checking across the entire codebase
- **Database Tools**: Drizzle Kit for migrations and schema management
- **Replit Integration**: Vite plugin for Replit development environment

### UI and Styling
- **Component Library**: Extensive Radix UI components (Dialog, Select, Dropdown, etc.)
- **Icons**: Lucide React for consistent iconography
- **Fonts**: Google Fonts integration (Inter, JetBrains Mono, Orbitron)
- **Form Handling**: React Hook Form with Zod validation
- **Utilities**: Class Variance Authority for component variants, clsx for conditional classes

### API and Networking
- **HTTP Client**: Native fetch API with custom query client
- **Validation**: Zod for runtime type validation
- **Error Handling**: Centralized error handling with toast notifications