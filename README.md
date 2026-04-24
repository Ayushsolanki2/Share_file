# MVP Hiring Project

## Overview
The MVP Hiring project is an AI Resume Shortlisting Portal designed to streamline the hiring process by leveraging artificial intelligence to evaluate resumes. This project consists of a backend server built with Node.js and Express, which handles API requests and integrates with various services.

## Project Structure
```
MVP_Hiring
├── package.json
├── README.md
└── backend
    ├── src
    │   ├── server.js
    │   ├── routes
    │   │   └── index.js
    │   ├── controllers
    │   │   └── index.js
    │   ├── middleware
    │   │   └── auth.js
    │   ├── services
    │   │   └── index.js
    │   ├── scripts
    │   │   └── cloudinaryTest.js
    │   └── utils
    │       └── index.js
    ├── package.json
    └── README.md
```

## Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm (Node Package Manager)

### Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```
   cd MVP_Hiring
   ```
3. Install the dependencies:
   ```
   npm install
   ```

### Running the Application
To start the backend server in development mode, run:
```
npm run dev
```

### Testing Cloudinary Integration
To test the Cloudinary integration, run:
```
npm run cloudinary:test
```

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any improvements or features.

## License
This project is licensed under the ISC License.