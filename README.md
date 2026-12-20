<p align="center">
  <img width="1897" height="887" alt="image" src="https://github.com/user-attachments/assets/d28fd01f-dad6-47b6-b75b-5bd3ad68b1b7" />
</p>
⚓ Torque IQ

### Maritime Voyage Optimization & Fleet Intelligence Platform

**Smarter Voyages. Optimized Operations. Sustainable Seas.**

Torque IQ is a maritime intelligence and voyage optimization platform designed to help maritime operators analyze fleet performance, evaluate voyage strategies, understand fuel consumption, and monitor environmental impact through a unified interactive interface.

Originally developed as part of **Smart India Hackathon (SIH) 2026**, Torque IQ is evolving beyond its hackathon origins into an independent open-source project.

Our goal is to explore how intelligent optimization, maritime analytics, and accessible technology can contribute to more efficient and sustainable maritime operations.

---

## Overview

Maritime operations involve complex decisions around vessel performance, voyage planning, fuel consumption, weather conditions, cargo requirements, and carbon emissions.

Torque IQ brings these operational perspectives together in a single platform.

It provides interactive dashboards, voyage planning tools, route comparisons, fleet intelligence, weather visualization, and simulation capabilities to help users explore operational scenarios and make more informed decisions.

## Key Features

### 1. Fleet Intelligence

- Interactive fleet overview.
- Vessel information and performance indicators.
- Fleet efficiency monitoring.
- Vessel status and operational insights.

### 2. Voyage Planning

- Configure voyage parameters.
- Compare alternative voyage strategies.
- Evaluate estimated voyage duration.
- Analyze fuel consumption and operational costs.
- Explore optimization recommendations.

### 3. Route Intelligence

- Interactive maritime route visualization.
- Route corridor comparisons.
- Distance and efficiency analysis.
- Port-to-port voyage exploration.

### 4. Weather Intelligence

- Ocean weather visualization.
- Weather condition indicators.
- Simulated forecast timelines.
- Weather-related voyage considerations.

### 5. Speed & Propulsion Optimization

- Speed-performance analysis.
- Fuel-efficiency comparisons.
- Voyage optimization calculations.
- Operational performance visualization.

### 6. What-If Simulator

Experiment with different voyage conditions and operational parameters.

Explore how changes in speed, cargo, fuel prices, and weather assumptions affect voyage outcomes.

### 7. Carbon Analytics

- Fuel-related CO₂ estimation.
- Fleet sustainability indicators.
- Carbon intensity analysis.
- Environmental performance visualization.

### 8. Cargo Management

- Cargo classification.
- Cargo-related information.
- Capacity and handling considerations.

### 9. Analytics & Reporting

- Fleet performance trends.
- Fuel and emissions analytics.
- Voyage and carbon reporting.
- CSV data exports.

### 10. User & Profile Management

- Account registration and login interface.
- User profiles.
- Saved voyage plans.
- Application preferences.

---

## Technology Stack

| Technology    | Purpose                       |
| ------------- | ----------------------------- |
| React 18      | Frontend application          |
| TypeScript    | Type-safe development         |
| Vite          | Development and build tooling |
| Tailwind CSS  | UI styling                    |
| React Leaflet | Interactive maps              |
| Leaflet       | Geographic visualization      |
| Recharts      | Data visualization            |
| Lucide React  | Icon library                  |
| Lenis         | Smooth scrolling              |
| LocalStorage  | Browser-side persistence      |

---

## Getting Started

Follow these instructions to run Torque IQ locally.

### Prerequisites

Make sure you have installed:

- Node.js (LTS recommended)
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Tarunxd04/TorqueIQ.git
```

Navigate into the project directory:

```bash
cd TorqueIQ
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### Production Build

To generate a production build:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

---

## Project Structure

```text
TorqueIQ/
│
├── src/
│   ├── components/
│   │   ├── analytics/
│   │   ├── auth/
│   │   ├── carbon/
│   │   ├── cargo/
│   │   ├── common/
│   │   ├── dashboard/
│   │   ├── fleet/
│   │   ├── landing/
│   │   ├── layout/
│   │   ├── map/
│   │   ├── optimization/
│   │   ├── reports/
│   │   ├── routes/
│   │   ├── settings/
│   │   ├── simulator/
│   │   ├── voyage/
│   │   └── weather/
│   │
│   ├── context/
│   ├── data/
│   ├── types/
│   ├── utils/
│   │
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
├── tsconfig.json
├── vite.config.ts
└── LICENSE
```

---

## Current Implementation Status

Torque IQ currently provides a frontend implementation with local datasets and browser-side functionality.

Some important implementation details:

- Maritime vessel and port information is provided through local datasets.
- Weather information currently uses simulated data.
- Voyage optimization and what-if simulations use client-side calculation functions.
- Account information and saved application data use browser LocalStorage.
- Geographic map functionality uses React Leaflet.

The current implementation should be considered an interactive prototype rather than a production maritime operations system.

Live vessel tracking, verified real-time weather feeds, production authentication, and backend integrations are not currently established.

---

## Roadmap

Our long-term development direction includes:

- [ ] Backend integration and persistent data storage.
- [ ] Real-time maritime weather integrations.
- [ ] Live vessel tracking.
- [ ] Enhanced voyage optimization algorithms.
- [ ] Advanced fleet intelligence.
- [ ] Improved simulation capabilities.
- [ ] API integrations for maritime data providers.
- [ ] Expanded testing and documentation.
- [ ] Community-driven feature development.

---

## Contributing

Torque IQ is evolving into an open-source project, and contributions are welcome.

Whether you're interested in frontend development, optimization algorithms, maritime data, visualization, testing, or documentation, there are opportunities to contribute.

### How to Contribute

1. Fork this repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request with a clear description.

Please keep contributions focused, documented, and consistent with the existing project structure.

---

## Project Origins

Torque IQ was originally developed as a team project for **Smart India Hackathon (SIH) 2026**.

It is now being developed further as an independent open-source initiative, with the ambition of making maritime technology and operational intelligence more accessible.

---

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

Built with a focus on maritime innovation, operational intelligence, and sustainable technology.

**Primary Developer & Maintainer:** Nainavarapu Tarun

---

**Torque IQ — Smarter Maritime Operations.**
