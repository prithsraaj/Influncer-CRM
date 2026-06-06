# WhatsApp Business Automation SaaS

A modern SaaS platform for automating WhatsApp business communications, lead management, and CRM operations.

## Features

- 🔐 Google & OTP Authentication
- 💬 WhatsApp Integration
- 📱 Lead Management & CRM
- 📅 Appointment Booking
- 📢 Broadcast Campaigns
- 💳 Razorpay Subscription Billing
- 👥 Admin Panel
- 📊 Analytics Dashboard
- 🎯 Lead Qualification & Scoring
- ⚡ Auto-replies & Automations

## Tech Stack

### Frontend
- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- ShadCN UI
- Zustand (State Management)
- React Hook Form
- Zod (Validation)
- Recharts (Analytics)

### Backend
- Node.js
- Express.js
- PostgreSQL
- Supabase
- Bull Queue
- Razorpay API

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/prithsraaj/Influncer-CRM.git
cd Influncer-CRM

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Project Structure

```
src/
├── app/              # Next.js App Router
├── components/       # Reusable UI Components
├── lib/             # Utility functions & helpers
├── hooks/           # Custom React hooks
├── store/           # Zustand stores
├── types/           # TypeScript type definitions
└── styles/          # Global styles
```

## Development

```bash
# Build for production
npm run build

# Start production server
npm start

# Run linting
npm run lint
```

## License

MIT
