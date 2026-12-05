# Jumping Fox Notes

A multimedia note-taking web application that brings rich-text editing, embedded sketches, images, and voice recordings into a single workspace. Jumping Fox Notes is designed for students and creative users who want to capture ideas without switching between separate writing, drawing, and recording tools.

## Features

- **Rich-text editing:** Format notes with bold, italic, underline, strikethrough, bullet lists, font families, and text colors using Tiptap.
- **Image attachments:** Insert images into notes and adjust their dimensions through an image-editing dialog.
- **Embedded drawing canvas:** Create freehand sketches, lines, and rectangles directly inside a note using a custom Tiptap node.
- **Drawing tools:** Includes drawing history, canvas clearing, and PNG export functionality.
- **Voice recordings:** Record microphone audio, play recordings back, and remove recordings from a note.
- **Note management:** Create, edit, delete, and search notes by title or tags.
- **Tabbed workspace:** Open multiple notes and home views within a browser-style tab interface.
- **Local persistence:** Store notes in browser localStorage with manual saving and automatic saving every 20 seconds.
- **Firebase integration:** Email/password authentication, user-specific Firestore note storage, and profile picture uploads. Cloud note and drawing persistence are still under development.
- **Customization:** Switch between light and dark themes and update the account avatar.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React 19 | Component-based user interface |
| JavaScript / TSX | Application logic and custom editor extensions |
| Tiptap 2 | Rich-text editor and custom document nodes |
| HTML Canvas | Interactive drawing surface |
| Rough.js | Hand-drawn geometric shapes |
| perfect-freehand | Freehand stroke generation |
| MediaRecorder API | Browser-based audio recording |
| Firebase Authentication | User registration and sign-in |
| Cloud Firestore | User profiles and cloud data persistence |
| Firebase Storage | Profile picture uploads |
| localStorage | Browser-local note persistence |
| React Router / react-tabs | Navigation and tabbed workspace |
| Bootstrap / CSS | Layout, styling, and interface components |
| Create React App | Development server and build tooling |

## Architecture

The application uses a React single-page frontend with Firebase as a managed backend. There is no separate Node.js or Express API server in this repository.

```mermaid
flowchart TD
    A[React workspace] --> B[Note editor]
    A --> C[Account and preferences]
    B --> D[Tiptap document]
    D --> E[Drawing canvas]
    B --> F[Audio recording]
    B --> G[Persistence layer]
    G --> H[Browser localStorage]
    G --> I[Cloud Firestore]
    C --> J[Firebase Auth and Storage]
```

### Custom drawing integration

One of the project's central technical features is a custom Tiptap drawing node. Instead of using a separate drawing application, the editor mounts a React canvas component within the document. The node defines serializable drawing elements, while Rough.js and perfect-freehand render the drawing on an HTML Canvas.

### Storage design

Local-only mode is enabled by default in the tabbed workspace. Note content is serialized as HTML, and media can be represented as data URLs. The Firebase integration provides cloud-oriented data access helpers alongside the browser-local storage implementation. Switching modes does not currently guarantee automatic synchronization between the two stores.

## Getting Started

### Prerequisites

- Node.js and npm
- A modern browser with Canvas and MediaRecorder support
- Your own Firebase project for authentication and cloud features

### 1. Obtain the source

Clone the repository from GitHub or extract the downloaded source archive. Open a terminal in the repository root, where `package.json` is located.

### 2. Install dependencies

```bash
npm ci
```

### 3. Configure Firebase

The Firebase client is initialized in `src/lib/firebase.js`. Before running the application against a live backend:

1. Create your own Firebase project and register a web app.
2. Enable email/password authentication.
3. Set up Cloud Firestore and Firebase Storage.
4. Replace the existing Firebase client configuration in `src/lib/firebase.js` with your project's configuration.
5. Review and configure restrictive database and storage access rules appropriate for your own project. Do not use open-access production rules or commit private service-account credentials.

The repository includes Firestore rules and emulator configuration. The optional Auth and Firestore emulator connections in `src/lib/firebase.js` are currently commented out. Cloud features require further integration testing before production use.

### 4. Start the development server

```bash
npm start
```

Navigate to **http://localhost:3000**. Create an account or log in using your configured Firebase project, then open the notes workspace.

Microphone recording requires browser permission and a supported browser running on localhost or HTTPS.

## Available Commands

| Command | Description |
| --- | --- |
| `npm ci` | Install dependencies using the lockfile. |
| `npm start` | Start the development server. |
| `npm run build` | Generate a production bundle in `build/`. |
| `npm test` | Start the test runner. |

## Project Structure

```text
jumping-fox-notes/
├── public/                 # HTML entry point and public assets
├── src/
│   ├── components/          # Authentication, navigation and editor components
│   │   ├── DrawingNode.tsx  # Custom Tiptap drawing extension
│   │   ├── Login.js
│   │   ├── Signup.js
│   │   ├── Avatar.jsx
│   │   ├── MenuBar.jsx
│   │   ├── Navbar.jsx
│   │   └── NoteCard.jsx
│   ├── lib/
│   │   ├── firebase.js      # Firebase initialization and drawing helpers
│   │   └── firestore.js     # Note persistence helpers
│   ├── pages/
│   │   ├── Home.jsx         # Note dashboard and search
│   │   ├── Editor.jsx       # Rich-text and multimedia editing
│   │   ├── DrawingEditor.js # Canvas rendering and drawing interactions
│   │   └── TabsContainer.jsx # Tab and workspace state
│   ├── styles/              # Component stylesheets
│   ├── tests/               # Test scaffolding
│   ├── App.js               # Application routes
│   └── index.js             # React entry point
├── firebase.json            # Firebase and emulator configuration
├── firestore.rules          # Firestore access rules
├── firestore.indexes.json
├── package.json
└── package-lock.json
```

## Current Status and Roadmap

Jumping Fox Notes is a development-stage application. This README describes functionality and integrations present in the source, not a verified production release. The repository was reviewed statically; installation, build, and browser workflows have not been tested for this revision.

Planned improvements include:

- Complete and test cloud note creation, retrieval, and editing.
- Improve drawing persistence and consistency across local and cloud modes.
- Store large multimedia attachments separately from note documents.
- Improve route protection, error handling, and backend authorization coverage.
- Replace the starter test with meaningful editor, persistence, and authentication tests.
- Improve accessibility and responsive layouts.
- Explore real-time collaborative editing.

## Engineering Highlights

- Extending a rich-text editor with a custom interactive React node.
- Integrating multiple browser APIs for image handling, audio recording, and Canvas rendering.
- Managing editor state, multiple open documents, theme preferences, and periodic persistence using React hooks.
- Connecting a component-based frontend to Firebase authentication, database, and storage services.

