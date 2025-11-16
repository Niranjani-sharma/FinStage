# EcoMitra - AI Powered Fintech Platform 

## Overview
A web application designed to help individuals overcome financial literacy challenges and develop better money management habits. By providing engaging dashboard and summary of banking statements with AI-powered financial advice.

## Problem Statement
Many individuals face difficulties with:
- Poor financial literacy
- Overspending habits
- Ineffective budgeting
- Missed investment opportunities
- Lack of proper financial guidance

## Tech Stack
- **Next.js 15** - React framework with App Router and Server Actions
- **TypeScript** - Type-safe development
- **Prisma** - Database ORM with PostgreSQL
- **Clerk** - Authentication and user management
- **Google Gemini AI** - AI-powered financial advisor
- **Tailwind CSS** - Styling and UI components
- **Zod** - Runtime validation

## Features
- 🤖 **AI Financial Advisor** - Chat with AI for personalized financial advice
- 📊 **Personal Budget Tracking** - Set and monitor budgets by category
- 💰 **Expense Categorization** - Automatic transaction categorization
- 📈 **Spending Analytics** - Visual insights and trends
- 🏦 **Bank Account Management** - Connect and manage multiple accounts
- 💼 **Investment Tracking** - Monitor stocks, crypto, and other investments
- 📱 **Responsive Dashboard** - Beautiful, modern UI

## Quick Start

### Prerequisites
- Node.js 18+ 
- PostgreSQL 14+
- npm/yarn/bun

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd EcoMitra-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   bun install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add:
   - PostgreSQL database URLs
   - Clerk authentication keys ([Get from Clerk Dashboard](https://dashboard.clerk.com))
   - Google Gemini API key ([Get from Google AI Studio](https://makersuite.google.com/app/apikey))

4. **Set up database**
   ```bash
   # Generate Prisma Client
   npm run db:generate
   
   # Push schema to database
   npm run db:push
   ```

5. **Run development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

📖 **For detailed setup instructions, see [SETUP.md](./SETUP.md)**

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run linter
- `npm run db:generate` - Generate Prisma Client
- `npm run db:push` - Push schema changes to database
- `npm run db:studio` - Open Prisma Studio (database GUI)
- `npm run db:reset` - Reset database (⚠️ deletes all data)

## Project Structure

```
EcoMitra-master/
├── prisma/
│   └── schema.prisma          # Database schema
├── src/
│   ├── actions/               # Server actions (32+ endpoints)
│   │   ├── account/          # Account management
│   │   ├── banking/          # Bank account operations
│   │   ├── budgets/          # Budget management
│   │   ├── categories/       # Category operations
│   │   ├── chat/             # AI chat functionality
│   │   ├── dashboard/        # Dashboard data
│   │   ├── investments/      # Investment tracking
│   │   └── user/             # User management
│   ├── app/                  # Next.js pages (App Router)
│   ├── components/           # React components
│   ├── lib/                  # Utilities and configuration
│   └── middleware.ts         # Authentication middleware
└── .env.example              # Environment variables template
```

## Key Features Implementation

### AI Financial Advisor
- Context-aware prompts with user financial data
- Personalized advice based on portfolio analysis
- Chat history persistence
- Markdown response rendering

### Backend Architecture
- 32+ server actions organized by domain
- Type-safe database operations with Prisma
- Batch processing for CSV imports (100-item batches)
- Connection pooling for scalability

### Database Design
- 20+ models with proper relationships
- Multi-tenant workspace support
- Transaction history and audit trails
- Stats aggregation for analytics

## Environment Variables

Required environment variables (see `.env.example`):

```env
# Database
DATABASE_URL="postgresql://..."
DATABASE_URL_UNPOOLED="postgresql://..."

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."

# Google Gemini AI
NEXT_PUBLIC_GEMINI_API_KEY="your_api_key"

# Application
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is private and proprietary.

## Support

- 📖 [Setup Guide](./SETUP.md) - Detailed setup instructions
- 📊 [Project Analysis](./PROJECT_JD_ANALYSIS.md) - Technical analysis and architecture details

---

**Built with ❤️ for better financial management**

