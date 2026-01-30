# InsolvencyValue Pro

A professional asset valuation platform for insolvency practitioners, designed for UK-based valuers working with RICS Red Book and NAVA guidelines.

## Features

### Current (Phase 1)
- ✅ User authentication with role-based access (Admin, Valuer, Viewer)
- ✅ Client management with Companies House integration
- ✅ Case management with multiple case types (Administration, Liquidation, etc.)
- ✅ Comprehensive asset database with categorisation
- ✅ Multi-basis valuations (Market Value, Forced Sale Value, etc.)
- ✅ Comparable evidence recording
- ✅ Full audit trail with JSONB storage

### Planned
- 🔲 OSINT integration (Companies House API, auction data, vehicle guides)
- 🔲 Automated valuation suggestions
- 🔲 PDF report generation with customisable templates
- 🔲 Xero integration for invoicing
- 🔲 Document upload and management
- 🔲 Mobile-optimised PWA

## Tech Stack

- **Framework**: Next.js 14 (React)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: PostgreSQL 16
- **ORM**: Prisma
- **Authentication**: NextAuth.js

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 16+ (or Docker)
- npm or yarn

### Database Setup

Choose one of these options:

#### Option A: Docker (Recommended for development)

```bash
# Start PostgreSQL container
docker-compose up -d

# Verify it's running
docker ps
```

This creates a PostgreSQL database with:
- Host: `localhost`
- Port: `5432`
- Database: `insolvency_value`
- User: `postgres`
- Password: `postgres`

#### Option B: Local PostgreSQL Installation

1. Install PostgreSQL from https://www.postgresql.org/download/
2. Create a database:
```sql
CREATE DATABASE insolvency_value;
```

#### Option C: Cloud PostgreSQL (Recommended for production)

**Supabase** (free tier available):
1. Create account at https://supabase.com
2. Create new project
3. Copy connection string from Settings > Database

**Neon** (free tier available):
1. Create account at https://neon.tech
2. Create new project
3. Copy connection string

### Application Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd asset-valuation-app
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

4. Edit `.env` with your database connection string:
```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/insolvency_value"
```

5. Generate Prisma client:
```bash
npm run db:generate
```

6. Create database tables:
```bash
npm run db:push
```

7. Seed the database with demo data:
```bash
npm run db:seed
```

8. Start the development server:
```bash
npm run dev
```

9. Open [http://localhost:3000](http://localhost:3000)

### Demo Credentials

- **Admin**: admin@example.com / admin123
- **Valuer**: demo@example.com / demo123

## Project Structure

```
asset-valuation-app/
├── docs/                    # Documentation
│   └── ARCHITECTURE.md      # System architecture
├── prisma/
│   ├── schema.prisma        # Database schema (PostgreSQL)
│   └── seed.ts              # Demo data seeder
├── src/
│   ├── app/                 # Next.js app router
│   │   ├── (dashboard)/     # Protected dashboard routes
│   │   │   ├── assets/      # Asset management
│   │   │   ├── cases/       # Case management
│   │   │   ├── clients/     # Client management
│   │   │   └── dashboard/   # Main dashboard
│   │   ├── login/           # Authentication
│   │   └── layout.tsx       # Root layout
│   ├── components/          # React components
│   │   └── layout/          # Layout components
│   └── lib/                 # Utilities
│       ├── auth.ts          # NextAuth config
│       ├── prisma.ts        # Prisma client
│       ├── types.ts         # TypeScript types & enums
│       └── utils.ts         # Helper functions
├── docker-compose.yml       # PostgreSQL container
└── public/                  # Static assets
```

## Asset Categories

| Category | Description |
|----------|-------------|
| Plant & Machinery | Industrial equipment, manufacturing machinery, tools |
| Vehicles | Commercial vehicles, cars, specialist vehicles |
| Real Estate | Freehold, leasehold, development land |
| Stock & Inventory | Raw materials, WIP, finished goods |
| Fixtures & Fittings | Office furniture, shop fittings, trade fixtures |
| IT Equipment | Servers, computers, networking equipment |
| Intellectual Property | Patents, trademarks, copyrights |
| Goodwill | Personal, commercial, locational goodwill |

## Valuation Bases

Compliant with RICS Red Book (Global Standards 2022):

- **Market Value (MV)**: Standard basis for most valuations
- **Market Value for Existing Use (MV-EU)**: Continuation of existing use
- **Fair Value (FV)**: IFRS 13 compliant
- **Forced Sale Value (FSV)**: Limited marketing period
- **Estimated Realisation Price (ERP)**: Piecemeal disposal
- **Reinstatement Cost**: Insurance/replacement

## Database Management

```bash
# View database in Prisma Studio
npm run db:studio

# Create migration (after schema changes)
npm run db:migrate

# Reset database (drops all data!)
npx prisma db push --force-reset
npm run db:seed

# Format schema file
npx prisma format
```

## Docker Commands

```bash
# Start database
docker-compose up -d

# Stop database
docker-compose down

# Stop and remove data
docker-compose down -v

# View logs
docker-compose logs -f db
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `NEXTAUTH_URL` | App URL for authentication | Yes |
| `NEXTAUTH_SECRET` | Secret for session encryption | Yes |
| `COMPANIES_HOUSE_API_KEY` | Companies House API key | Phase 3 |
| `XERO_CLIENT_ID` | Xero integration | Phase 5 |
| `XERO_CLIENT_SECRET` | Xero integration | Phase 5 |

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

Proprietary - All rights reserved

## Support

For support, contact [your-email@example.com]
"# valuation_agent" 
