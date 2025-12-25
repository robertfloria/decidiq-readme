# Decidiq

A unified AI platform for freelancers, startups, and small teams that intelligently manages meetings, documents, decisions, and risks.

## 📊 Project Status

| Package | Status | Description |
|---------|--------|-------------|
| `@decidiq/web` | ✅ Complete | Next.js 16 frontend with React Query |
| `@decidiq/api` | ✅ Complete | NestJS backend |
| `@decidiq/ui` | ✅ Complete | Design system components |
| `@decidiq/types` | ✅ Complete | Shared TypeScript types |
| `@decidiq/database` | ✅ Complete | Prisma schema |

**Last Updated:** December 18, 2025

> **Important notice:** AI-generated outputs are for informational purposes only and are **not** legal, financial, medical, or other professional advice. You are solely responsible for decisions made using the Service. Always review results with qualified professionals.

## 🚀 Features

### 🎤 AI Meeting Intelligence
- **Audio/Video Transcription**: Upload recordings or paste transcripts for AI processing
- **Smart Summaries**: Get structured summaries with key points, topics, and takeaways
- **Action Items Extraction**: Automatically extract tasks with assignees, deadlines, and priorities
- **Decisions Tracking**: Identify and track decisions made during meetings
- **Export Options**: JSON, Markdown, and PDF exports

### 📄 AI Document & Contract Analyzer
- **Document Upload**: Support for PDF, DOCX, and TXT files
- **Clause Detection**: Automatically identify and categorize contract clauses
- **Risk Assessment**: AI-powered risk identification with severity ratings
- **Document Comparison**: Compare two document versions side by side
- **Summary Generation**: Short and extended summaries of any document

## 💰 Pricing

### Credit-Based System
| Action | Credits Cost |
|--------|-------------|
| Meeting transcription (per minute) | 2 |
| Meeting AI analysis | 10 |
| Document analysis (per page) | 1 |
| Document comparison | 15 |
| Risk report generation | 10 |

### Subscription Tiers
| Tier | Price | Monthly Credits | Features |
|------|-------|-----------------|----------|
| Free | $0 | 100 | Basic analysis, 5 meetings/month, 10 documents/month |
| Pro | $29/month | 1,000 | Full analysis, unlimited meetings/documents, exports |
| Enterprise | $99/month | 5,000 | Team features, API access, priority processing |

### Credit Packages (One-time)
- **500 credits**: $15
- **1,500 credits**: $39
- **5,000 credits**: $99

## 🛠 Tech Stack

### Frontend
- **Next.js 16** with App Router
- **React 19**
- **Tailwind CSS 4**
- **TanStack React Query v5**
- **TypeScript**

### Backend
- **NestJS 11**
- **Prisma ORM 6**
- **PostgreSQL**
- **JWT Authentication**

### AI & Payments
- **OpenAI GPT-4o** for AI analysis
- **OpenAI Whisper** for transcription
- **Stripe** for payments

### Infrastructure
- **PNPM Workspaces** + **Turborepo** for monorepo
- **Docker** for containerization
- **Railway** for deployment
- **GitHub Actions** for CI/CD

## 📁 Project Structure

```
decidiq/
├── apps/
│   ├── web/          # Next.js frontend
│   └── api/          # NestJS backend
├── packages/
│   ├── database/     # Prisma schema & client
│   ├── types/        # Shared TypeScript types
│   └── ui/           # Shared UI components
├── docker-compose.yml
├── turbo.json
└── pnpm-workspace.yaml
```

## 🚦 Getting Started

### Security & Compliance
- Store all secrets only in `.env` files or your secrets manager; never commit them.
- HTTPS is required in production; set `FRONTEND_URL` and CORS to your deployed domains.
- JWT secrets must be long and random; rotate periodically.
- Stripe webhooks: secure the signing secret and validate signatures server-side.
- Data protection: user content is redacted before storage and only redacted content is sent to OpenAI for processing; see [apps/web/src/features/legal/privacy-page.tsx](apps/web/src/features/legal/privacy-page.tsx) for details.

### Prerequisites
- Node.js >= 20.11.0
- PNPM >= 9.0.0
- Docker & Docker Compose (for containerized setup)

### Quick Start (Docker - Recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/robertfloria/decidiq.git
   cd decidiq
   ```

2. **Set up environment variables**
   ```bash
   # Copy environment templates
   cp apps/api/.env.example apps/api/.env
   cp apps/web/.env.example apps/web/.env
   # Edit apps/api/.env with your JWT secrets (required)
   ```

3. **Start all services**
   ```bash
   docker-compose up -d
   ```

4. **Access the application**
   - **Web:** http://localhost:3000
   - **API:** http://localhost:4000/api/v1
   - **API Health:** http://localhost:4000/api/v1/health/live

📖 **For detailed Docker setup, see [DOCKER.md](./DOCKER.md)**

### Local Development (Without Docker)

1. **Clone and install**
   ```bash
   git clone https://github.com/robertfloria/decidiq.git
   cd decidiq
   pnpm install
   ```

2. **Set up environment variables**
   ```bash
   # Copy example env files
   cp apps/api/.env.example apps/api/.env
   cp apps/web/.env.example apps/web/.env
   # Edit both files with your secrets
   ```

3. **Start database (Docker)**
   ```bash
   docker-compose up -d db redis
   ```

4. **Run migrations**
   ```bash
   pnpm db:push
   ```

5. **Start development servers**
   ```bash
   pnpm dev
   ```

The web app will be available at `http://localhost:3000` and the API at `http://localhost:4000`.

### Environment Variables

Docker Compose and local development both use the same `.env` files in each app directory.

**API (apps/api/.env)**
```env
DATABASE_URL="postgresql://decidiq:decidiq_password@localhost:5432/decidiq"
JWT_SECRET="your-secure-secret"
JWT_REFRESH_SECRET="your-secure-refresh-secret"
JWT_EXPIRES_IN="7d"
FRONTEND_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."
OPENAI_API_KEY="sk-..."
STRIPE_SECRET_KEY="sk_test_..."
```

**Web (apps/web/.env)**
```env
NEXT_PUBLIC_API_URL="http://localhost:4000/api/v1"
```

📖 **See `.env.example` files for complete variable list**

## 🧪 Development Commands

```bash
# Install dependencies
pnpm install

# Run all apps in development
pnpm dev

# Run specific app
pnpm dev --filter @decidiq/web
pnpm dev --filter @decidiq/api

# Build all
pnpm build

# Database
pnpm db:generate    # Generate Prisma client
pnpm db:push        # Push schema to DB
pnpm db:migrate     # Run migrations
pnpm db:studio      # Open Prisma Studio

# Type checking
pnpm type-check

# Linting
pnpm lint

# Security checks
pnpm audit
pnpm lint
```

## 🐳 Docker

### Quick Commands

```bash
# Start all services (production mode)
docker-compose up -d

# Start with development hot reload
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down

# Reset everything (⚠️ deletes data)
docker-compose down -v
```

📖 **For detailed Docker setup, troubleshooting, and production deployment, see [DOCKER.md](./DOCKER.md)**

## 📝 API Endpoints

### Authentication
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/refresh` - Refresh token

### Meetings
- `GET /api/v1/meetings` - List user's meetings
- `POST /api/v1/meetings` - Create meeting
- `GET /api/v1/meetings/:id` - Get meeting details
- `POST /api/v1/meetings/:id/analyze` - Trigger AI analysis
- `PATCH /api/v1/meetings/:id` - Update meeting
- `DELETE /api/v1/meetings/:id` - Delete meeting

### Documents
- `GET /api/v1/documents` - List user's documents
- `POST /api/v1/documents` - Upload document
- `GET /api/v1/documents/:id` - Get document details
- `POST /api/v1/documents/:id/analyze` - Trigger AI analysis
- `POST /api/v1/documents/compare` - Compare two documents
- `DELETE /api/v1/documents/:id` - Delete document

### Billing
- `GET /api/v1/billing/credits` - Get current credits
- `POST /api/v1/billing/credits/purchase` - Buy credits
- `POST /api/v1/billing/subscription` - Create subscription
- `GET /api/v1/billing/usage` - Get usage history

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with ❤️ by the Decidiq team
