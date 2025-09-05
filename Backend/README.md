# GitHub Integration Platform

A full-stack application for seamless GitHub integration, data synchronization, and analytics.

## Overview

This project provides a comprehensive solution for integrating with GitHub's API to synchronize and analyze repository data. It allows users to authenticate with GitHub, sync organizations, repositories, commits, pull requests, issues, and users, and view this data through an intuitive dashboard.

## Tech Stack

### Backend
- **Node.js** with **Express.js** - RESTful API server
- **MongoDB** with **Mongoose** - Database and ORM
- **Passport.js** with **passport-github2** - OAuth authentication with GitHub
- **Axios** - HTTP client for GitHub API requests
- **Express Session** - Session management
- **Dotenv** - Environment variable management

### Frontend
- **Angular 19** - Modern, component-based UI framework
- **Angular Material** - UI component library
- **RxJS** - Reactive programming library
- **TypeScript** - Typed JavaScript superset
- **SCSS** - CSS preprocessor

## Features

- **GitHub OAuth Authentication** - Secure login with GitHub credentials
- **Data Synchronization** - Sync data from GitHub including:
  - Organizations
  - Repositories
  - Commits
  - Pull Requests
  - Issues
  - Users
- **Data Visualization** - View and filter synchronized data
- **Organization & Repository Selection** - Choose specific data to sync
- **Pagination & Sorting** - Efficiently navigate through large datasets
- **Search Functionality** - Find specific items quickly
- **Integration Management** - Connect and disconnect GitHub integration

## Architecture

The application follows a client-server architecture:

- **Backend**: Node.js/Express server that handles authentication, API requests to GitHub, and database operations
- **Frontend**: Angular application that provides the user interface and interacts with the backend API
- **Database**: MongoDB for storing synchronized GitHub data

## API Endpoints

### Authentication
- `GET /api/auth/github` - Initiate GitHub OAuth flow
- `GET /api/auth/github/callback` - GitHub OAuth callback
- `GET /api/auth/status` - Check authentication status
- `DELETE /api/auth/remove` - Remove GitHub integration

### GitHub Data
- `GET /api/github/sync/organizations` - Sync user's organizations
- `GET /api/github/sync/repositories/:orgName` - Sync repositories for an organization
- `GET /api/github/sync/commits/:owner/:repo` - Sync commits for a repository
- `GET /api/github/sync/pulls/:owner/:repo` - Sync pull requests for a repository
- `GET /api/github/sync/issues/:owner/:repo` - Sync issues for a repository
- `GET /api/github/sync/users/:orgName` - Sync users for an organization
- `GET /api/github/data/:collection` - Get data from a specific collection
- `GET /api/github/collections` - Get available collections

## Setup and Installation

### Prerequisites
- Node.js (v22.0.0 or higher)
- MongoDB
- GitHub OAuth Application credentials

### Backend Setup
1. Clone the repository
2. Navigate to the root directory
3. Create a `.env` file with the following variables:
   ```
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/integrations
   GITHUB_CLIENT_ID=your_github_client_id
   GITHUB_CLIENT_SECRET=your_github_client_secret
   SESSION_SECRET=your_session_secret
   ```
4. Install dependencies:
   ```
   npm install
   ```
5. Start the server:
   ```
   node app.js
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```
   cd frontend
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Start the development server:
   ```
   npm start
   ```
4. Access the application at `http://localhost:4200`

## Usage

1. Visit the application and click "Connect to GitHub"
2. Authorize the application to access your GitHub account
3. Once authenticated, you'll be redirected to the data dashboard
4. Select an organization to sync repositories
5. Select repositories to sync commits, pull requests, and issues
6. View and filter the synchronized data

## Security

- OAuth 2.0 authentication with GitHub
- Secure storage of access tokens
- No storage of GitHub passwords
- Session-based authentication for API access

## Performance

- Pagination for large datasets
- Efficient database queries
- Reactive UI updates with RxJS
- Optimized Angular components

## License

ISC License 