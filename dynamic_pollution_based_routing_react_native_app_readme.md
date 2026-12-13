# Dynamic Pollution-Based Routing (React Native App)

A React Native mobile application that calculates eco-friendly navigation routes by factoring in air quality and pollution metrics alongside travel time and distance, paired with a local environment and route history dashboard.

## Screenshots

> Add the three app screenshots to a `screenshots/` (or `assets/screenshots/`) folder in your repository and update the relative paths below if needed.

| Home & Pollution Map | Eco-Friendly Route Comparison | Activity & Environment Dashboard |
| :---: | :---: | :---: |
| ![Home and Pollution Map](screenshots/home-map.jpeg) | ![Eco-Friendly Route Comparison](screenshots/route-comparison.jpeg) | ![Activity and Environment Dashboard](screenshots/dashboard.jpeg) |
| Origin/destination search with color-coded air quality overlay | Route polyline comparison with AVG AQI, CO, $\text{NO}_2$, and route scores | Local weather, AQI status, Eco Scores, and past route history |

## Features

- **Eco-Friendly Route Discovery:** Enter an origin (defaulting to current location) and destination to find routes optimized for lower pollution exposure.
- **Pollution Heatmap / Air Quality Overlay:** Visualizes regional air quality conditions directly over map tiles.
- **Route Comparison & Metrics:** Compares alternative routes (e.g., *Best* vs. *Worst*) displaying duration, distance, route score, average AQI, $\text{CO}$ ($\text{ppb}$), and $\text{NO}_2$ ($\text{ppb}$), along with route sharing support.
- **Activity & Environment Dashboard:** Tracks local weather and AQI status alongside a chronological log of past routes, travel durations, distances, $\text{CO}$ metrics, and **Eco Scores**.

## Tech Stack

- **Framework:** React Native (Expo / React Native CLI — update to match your project setup)
- **Maps & Routing:** Google Maps / Directions & Air Quality APIs (update with exact libraries and APIs used)
- **State & Storage:** React hooks / local storage (update with exact state management or persistence layer)

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm or yarn
- Expo Go or an Android Emulator / iOS Simulator (and Android Studio / Xcode if building native binaries)
- API keys for maps, directions, and environmental/air quality data

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ParthGawad/Dynamic-Pollution-based-routing-react-native-app.git
   cd Dynamic-Pollution-based-routing-react-native-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Create a `.env` file (or configure your app config) with your required API keys:
   ```env
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key
   AIR_QUALITY_API_KEY=your_air_quality_api_key
   ```

4. Start the development server:
   ```bash
   npx expo start
   ```
   *(If using bare React Native CLI, run `npx react-native start` and `npx react-native run-android` or `npx react-native run-ios`.)*

## Project Structure

```text
Dynamic-Pollution-based-routing-react-native-app/
├── app/ or src/          # Screens (e.g., index/home map, route view, dashboard) & components
├── screenshots/          # App screenshots referenced in this README
├── package.json          # Project dependencies and scripts
└── README.md
```

## Roadmap / Future Improvements

- Real-time live turn-by-turn navigation guidance along selected eco-routes
- Custom weighting between shortest travel time, shortest distance, and lowest air pollution exposure
- Exportable health/exposure summaries and cloud sync for route history

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

## License

Specify your license here (for example, MIT License).