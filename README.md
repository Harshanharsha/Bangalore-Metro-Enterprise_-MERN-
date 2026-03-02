# Bangalore Metro Enterprise (MERN)

High-level MERN app with login, dashboard, fare calculator, metro map, and train status.

## Objectives
- **Real-time Monitoring**: Platform for station/line selection with real-time arrivals and heatmaps.
- **Crowd Dynamics**: Detailed coach-wise congestion visualization and crowd percentages.
- **Simulation Engine**: Management of multiple concurrent trains with live timing and terminal resets.
- **Boarding Optimization**: Actionable insights to guide passengers to less crowded platform areas.
- **Secure Access**: Robust user authentication and profile management.

## Prerequisites
- Node.js 18+
- MongoDB running locally

## Setup

### Server
1. Copy server/.env.example to server/.env and update values.
2. Install dependencies and seed data.

### Client
1. Copy client/.env.example to client/.env if needed.
2. Install dependencies.

## Run (Development)

### Server
- Start the API on port 5000.

### Client
- Start the UI on port 5173.

## Notes
- Train congestion is simulated.
- Replace the sample seed data with live sources if available.
