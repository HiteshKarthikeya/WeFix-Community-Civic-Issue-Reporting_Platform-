# WeFix

A full-stack civic issue reporting platform that enables communities to report, track, and collaborate on resolving public infrastructure issues. The platform integrates AI-assisted issue categorization, geospatial mapping, community fundraising, and user engagement features to create a transparent workflow for reporting and resolving civic problems.

---

## Overview

WeFix addresses the gap between citizens and local authorities by providing a centralized platform for reporting issues such as potholes, garbage accumulation, water leakage, damaged streetlights, and other public infrastructure concerns.

Users can submit issues with images and precise geographic locations, while AI assists in categorizing reports for improved organization. The platform also supports community-driven fundraising, volunteer collaboration, and progress tracking throughout the issue lifecycle.

---

## Key Features

### Issue Reporting

- Report civic issues with detailed descriptions
- Upload supporting images
- Pin exact locations using interactive maps
- Track issue status from submission to resolution

### AI-Assisted Analysis

- Automatic issue categorization
- Image classification using TensorFlow.js
- Improved reporting consistency
- Faster issue organization

### Interactive Mapping

- OpenStreetMap integration
- Leaflet-based visualization
- Location-based issue discovery
- Interactive issue markers

### Community Collaboration

- Create and manage community groups
- Organize volunteers
- Coordinate local initiatives
- Encourage community participation

### Fundraising

- Create campaigns for civic projects
- Secure Stripe payment integration
- Donation tracking
- Transparent funding workflow

### User Engagement

- Leaderboard system
- Community contribution points
- Participation incentives
- User profiles

### Authentication

- Secure user authentication
- Protected application routes
- User account management

---

## Technology Stack

### Frontend

- React.js
- Vite
- Tailwind CSS
- React Router

### Backend

- Supabase
- PostgreSQL

### Artificial Intelligence

- TensorFlow.js
- MobileNet

### Maps

- Leaflet
- React Leaflet
- OpenStreetMap

### Payments

- Stripe

### Additional Libraries

- Axios
- Framer Motion

---

## Project Structure

```
src/
├── assets/
├── components/
├── contexts/
├── pages/
├── services/
├── utils/
└── App.jsx
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/suryateja116/WeFix-Community-Civic-Issue-Reporting-Platform.git
```

Navigate to the project directory

```bash
cd WeFix-Community-Civic-Issue-Reporting-Platform
```

Install the project dependencies

```bash
npm install
```

Start the development server

```bash
npm run dev
```

Open your browser and visit:

```text
http://localhost:5173
```

To create a production build

```bash
npm run build
```


---

## Future Improvements

- Real-time notifications
- Government portal integration
- Mobile application
- Advanced analytics dashboard
- Voice-based issue reporting
- Multi-language support
- AI-powered issue prioritization

---

