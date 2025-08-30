# Mangrove Conservation Dashboard

A React web dashboard for company workers to manage mangrove conservation reports submitted from a mobile app.

## Features

- **Authentication**: Secure login system for workers
- **Dashboard Overview**: View key statistics and recent reports
- **Reports Management**: View, filter, and update report statuses
- **Interactive Map**: Visualize report locations on a map
- **Real-time Updates**: Instant updates when new reports are submitted
- **Push Notifications**: Get notified about new reports
- **Support Chat**: Real-time communication with app users

## Tech Stack

- **Frontend**: React with TypeScript
- **Styling**: TailwindCSS
- **UI Components**: shadcn/ui
- **Routing**: React Router
- **Maps**: Leaflet/React-Leaflet
- **Real-time Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Storage**: Firebase Storage
- **Push Notifications**: Firebase Cloud Messaging

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Firebase account

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/AyushAwasthi52/DashBoard-For-Mangroove.git
   cd DashBoard-For-Mangroove
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Create a `.env` file in the root directory with your Firebase configuration:
   ```
   VITE_FIREBASE_API_KEY=your-api-key
   VITE_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your-project-id
   VITE_FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
   VITE_FIREBASE_APP_ID=your-app-id
   VITE_FIREBASE_MEASUREMENT_ID=your-measurement-id
   VITE_FIREBASE_VAPID_KEY=your-vapid-key
   ```

4. Start the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Project Structure

```
src/
├── assets/         # Static assets
├── components/     # Reusable UI components
│   ├── layouts/    # Layout components
│   ├── navigation/ # Navigation components
│   └── ui/         # UI components from shadcn/ui
├── contexts/       # React contexts
├── hooks/          # Custom React hooks
├── lib/            # Utility functions and libraries
├── pages/          # Page components
├── services/       # API and service functions
└── types/          # TypeScript type definitions
```

## Firebase Setup

1. Create a new Firebase project at [firebase.google.com](https://firebase.google.com)
2. Enable Authentication, Firestore, Storage, and Cloud Messaging
3. Set up Firestore security rules
4. Generate a VAPID key for web push notifications
5. Add your web app to the Firebase project and get the configuration

## Deployment

1. Build the project:
   ```bash
   npm run build
   # or
   yarn build
   ```

2. Deploy to Firebase Hosting:
   ```bash
   firebase deploy
   ```

## Mobile App Integration

This dashboard is designed to work with the Mangrove Protector mobile app. The mobile app allows users to:

1. Submit reports with photos and location data
2. View the status of their reports
3. Communicate with conservation workers
4. Receive updates on conservation efforts

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgements

- [React](https://reactjs.org/)
- [Vite](https://vitejs.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Firebase](https://firebase.google.com/)
- [Leaflet](https://leafletjs.com/)

