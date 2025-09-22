project:
  name: "Raksha - Advanced Women's Safety Platform"
  description: >
    Raksha is a comprehensive women’s safety platform designed to provide
    real-time emergency response, biometric monitoring, and AI-powered safety
    assistance. It offers multi-layered protection through SOS alerts,
    guardian networks, voice stress analysis, and location-based safety
    features. Built with a full-stack TypeScript architecture, Raksha combines
    technology and community support to create safer environments.

overview:
  style: "Simple, everyday language"
  purpose: >
    To help women stay safe during emergencies by instantly alerting
    contacts and guardians, analyzing stress signals, and securing
    important evidence.

system_architecture:
  frontend:
    framework: "React SPA with Vite"
    components: "Shadcn/ui + Radix UI primitives"
    styling: "Tailwind CSS with design tokens, dark mode, and responsiveness"
    state_management: "React Query + React hooks"
    routing: "Wouter (lightweight SPA routing)"
    real_time: "WebSocket integration for live alerts and guardian responses"

  backend:
    framework: "Express.js with TypeScript"
    services: 
      - "Emergency response"
      - "AI stress analysis"
      - "WebSocket management"
      - "Data storage"
    real_time: "WebSocket server for alerts and live updates"
    database: "PostgreSQL with Drizzle ORM"
    integrations: "OpenAI API for stress analysis and safety recommendations"

database_design:
  engine: "PostgreSQL"
  core_tables:
    - "Users with emergency contacts"
    - "Emergency alerts with location"
    - "Guardian network responses"
    - "Biometric monitoring data"
    - "Safety zones mapping"
    - "Evidence vault for secure media storage"
  relationships: "Defined FKs between users, guardians, alerts, and responses"

features:
  - name: "Emergency System"
    description: "Multi-trigger SOS (manual, biometric, voice) with instant alerts"
  - name: "Biometric Monitoring"
    description: "Tracks heart rate & stress levels with auto-alerts"
  - name: "AI Companion"
    description: "Analyzes stress in voice + provides safety advice"
  - name: "Guardian Network"
    description: "Community-based emergency responders with location tracking"
  - name: "Location Services"
    description: "Safety zones, risk assessment, and routing"
  - name: "Evidence Vault"
    description: "Encrypted storage of emergency media and records"

security_and_privacy:
  real_time_alerts: "WebSocket-based emergency broadcasting"
  location_privacy: "Configurable sharing + emergency override"
  data_protection: "Encrypted storage, tamper-proof design"
  communication: "Multi-channel (SMS, call, in-app notifications)"

external_dependencies:
  database_and_orm:
    - "@neondatabase/serverless"
    - "drizzle-orm"
    - "drizzle-kit"
  frontend:
    - "@tanstack/react-query"
    - "wouter"
  ui_and_styling:
    - "@radix-ui/react-*"
    - "tailwindcss"
    - "class-variance-authority"
    - "lucide-react"
  real_time:
    - "ws"
    - "connect-pg-simple"
  dev_tools:
    - "vite"
    - "tsx"
    - "esbuild"

te


