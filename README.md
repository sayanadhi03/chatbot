# AI ChatBot

An intelligent chatbot application built with React and powered by Google's Gemini AI. This full-stack application features a modern chat interface with real-time messaging capabilities.

## Features

- 🤖 **AI-Powered Conversations**: Uses Google's Gemini 2.0 Flash model for intelligent responses
- 💬 **Real-time Chat Interface**: Smooth, responsive chat experience
- 🎨 **Modern UI**: Clean and intuitive chat interface with loading indicators
- 🔄 **Session Management**: Maintains chat history during your session
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices

## Tech Stack

- **Frontend**: React 18, CSS3
- **Backend**: Node.js, Express.js
- **AI**: Google Gemini AI
- **Additional**: CORS, dotenv for environment management

## Prerequisites

Before running this application, make sure you have:

- Node.js (v14 or higher)
- npm or yarn package manager
- Google Gemini API key

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd chatbot
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   
   To get a Gemini API key:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Copy the key to your `.env` file

4. **Start the application**
   
   **Development mode (recommended):**
   ```bash
   npm run dev
   ```
   This runs both the React frontend and Express backend concurrently.
   
   **Or run them separately:**
   ```bash
   # Terminal 1 - Start the backend server
   npm run server
   
   # Terminal 2 - Start the React app
   npm start
   ```

5. **Access the application**
   
   Open [http://localhost:3000](http://localhost:3000) in your browser to start chatting!

## Available Scripts

### `npm run dev`
Runs both the backend server and React app concurrently in development mode.

### `npm start`
Runs only the React app in development mode on [http://localhost:3000](http://localhost:3000).

### `npm run server`
Runs only the Express backend server on port 5000.

### `npm test`
Launches the test runner in interactive watch mode.

### `npm run build`
Builds the React app for production to the `build` folder.

## Project Structure

```
chatbot/
├── public/                 # Static files
├── src/
│   ├── components/        # React components
│   │   ├── ChatMessage.js # Individual chat message component
│   │   └── LoadingDots.js # Loading indicator component
│   ├── api/
│   │   └── chatService.js # API service for backend communication
│   ├── App.js            # Main React application
│   ├── App.css           # Application styles
│   └── index.js          # React entry point
├── server.js             # Express backend server
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## How It Works

1. **Frontend**: React-based chat interface where users can type messages
2. **Backend**: Express server that receives messages and forwards them to Google Gemini AI
3. **AI Integration**: Google Gemini processes the messages and returns intelligent responses
4. **Real-time Updates**: The chat interface updates in real-time with AI responses

## Customization

- **Styling**: Modify `src/App.css` to customize the chat interface appearance
- **AI Model**: Change the Gemini model in `server.js` (currently using "gemini-2.0-flash")
- **Chat History**: Currently stored in memory - can be extended to use a database for persistence

## Troubleshooting

**Common Issues:**

1. **API Key Error**: Make sure your `.env` file contains a valid `GEMINI_API_KEY`
2. **Port Conflicts**: If port 3000 or 5000 are in use, the app will prompt to use different ports
3. **Dependencies**: Run `npm install` if you encounter module-related errors

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you encounter any issues or have questions, please feel free to open an issue in the repository.
