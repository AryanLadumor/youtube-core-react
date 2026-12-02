# YouTube Core React

A highly optimized React single-page application built to demonstrate advanced UI patterns, performance optimization techniques, and responsive frontend architectures.

> [!TIP]
> This application serves as a developer-oriented showcase of state management, custom debounce mechanisms, caching layers, and recursive rendering patterns.

---

## Key Features & How They Work

### 🔍 Debounced Autocomplete Search with Redux Cache
- **Debouncing**: To minimize unnecessary network requests, search keystrokes are debounced with a 200ms delay.
- **JSONP Integration**: Autocomplete queries fetch live search suggestions directly from the YouTube API using dynamically injected script elements to circumvent CORS limitations.
- **Redux Cache Layer**: Successful suggestion sets are cached locally within a Redux store. Repeat queries fetch data instantaneously from the Redux cache without triggering subsequent API requests.

### 🔄 N-Level Nested Comments (Recursive UI)
- **Recursive Rendering**: The application displays infinite-depth nested reply threads.
- **Self-Referential Components**: Renders deep tree structures dynamically by referencing the `<CommentList />` component recursively from within itself.

### 💬 Live Chat Feed with Memory Management
- **Polling Simulation**: Mimics a live chat stream by periodically dispatching new mock chat messages at 1.5-second intervals.
- **Memory Guard (Queue Buffer)**: Slices the Redux state array at a threshold (configured at 100 messages) when adding new messages, keeping the active DOM node footprint light and preventing memory leaks.
- **Auto Scroll Containment**: Ensures the chat interface stays anchored to the bottom when active.

### 🔌 Higher-Order Components (HOC)
- Employs structural HOC patterns to wrap standard elements (such as `VideoCard`) to create sponsored/advertisement cards with customized styling overlays.

### 🧪 Hooks Optimization Playground
Includes a sandbox environment to demonstrate core performance hook differences:
- **`useMemo` Demo**: Illustrates how complex computations (e.g., calculating N-th prime numbers) can choke UI responsiveness (such as theme switching) if they are not memoized.
- **`useRef` Demo**: Contrasts lifecycle and rendering behaviors between local block variables, component states, and ref objects, as well as storing persistent interval references.

---

## Tech Stack

- **Core**: React 19, HTML5, Vanilla JavaScript
- **Styling**: Tailwind CSS v3
- **State Management**: Redux Toolkit (Slices for global UI, search caching, and live chat queues)
- **Routing**: React Router DOM (Hash Router)

---

## Installation & Setup

Follow these steps to run the application locally on your machine.

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed (LTS version recommended).

### 1. Download the Project
Clone the repository or download the source code:
```bash
git clone https://github.com/AryanLadumor/youtube-core-react.git
cd youtube-core-react
```

### 2. Install Dependencies
Run the installation command in the project directory:
```bash
npm install
```

### 3. Configure Environment Variables
Create a file named `.env` in the root of the project:
```env
REACT_APP_YOUTUBE_API_KEY=your_actual_youtube_data_api_v3_key
```

> [!IMPORTANT]
> You must generate a YouTube Data API v3 key from the [Google Cloud Console](https://console.cloud.google.com/) and place it in the `.env` file to fetch and render the live videos.

### 4. Run the Development Server
Start the local server:
```bash
npm start
```
The application will launch automatically in your default browser at `http://localhost:3000`.

### 5. Build for Production
To generate an optimized build for production:
```bash
npm run build
```

---

## Project Structure

```
youtube-core-react/
├── public/                 # Static assets and entry HTML
├── src/
│   ├── components/         # UI Components (Body, Header, WatchPage, etc.)
│   │   └── otherHooks/     # useMemo & useRef sandbox components
│   ├── utils/              # Redux slices, helpers, and constant configurations
│   ├── App.js              # Application routing and entry point
│   ├── index.js            # React DOM mounting
│   └── index.css           # Styling setup
├── .env                    # Local environment config
├── package.json            # Scripts & dependencies configuration
└── tailwind.config.js      # Tailwind configuration
```
