
# Enterprise Cloud Service Catalog

## Project Description

This project is a Node.js web application developed using the Express framework. It provides an interface to explore cloud services and check the system status through two JSON API endpoints.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- JavaScript
- Vercel
- GitHub

## Port Configuration: Local vs Production

During local development, the application uses port 8080 as its default port. This allows developers to access the application through http://localhost:8080. The port is configured using process.env.PORT || 8080. When deployed to Vercel, the platform manages the production environment and provides the port through its environment configuration. The application reads this assigned port dynamically instead of depending on a fixed port. This makes the application flexible across different environments. Therefore, port 8080 is used as a local fallback, while the deployed application follows the hosting platform's assigned configuration.

## API Endpoints

- GET /api/services - Returns the list of cloud services.
- GET /api/status - Returns the application health status.

## How to Run Locally

1. Install dependencies using npm install.
2. Start the server using npm start.
3. Open http://localhost:8080 in your browser.
