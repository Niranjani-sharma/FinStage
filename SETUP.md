# EcoMitra Setup Guide

Complete setup instructions for the EcoMitra AI-powered fintech platform.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.x or higher ([Download](https://nodejs.org/))
- **npm** or **yarn** or **bun** (package manager)
- **PostgreSQL** 14+ ([Download](https://www.postgresql.org/download/))
- **Git** ([Download](https://git-scm.com/))

## Step 1: Clone the Repository

```bash
git clone <repository-url>
cd EcoMitra-master
```

## Step 2: Install Dependencies

Choose one of the following package managers:

### Using npm
```bash
npm install
```

### Using yarn
```bash
yarn install
```

### Using bun (recommended - project has bun.lock)
```bash
bun install
```

## Step 3: Set Up PostgreSQL Database

1. **Create a PostgreSQL database:**
   ```sql
   CREATE DATABASE ecomitra;
   ```

2. **Or using psql command line:**
   ```bash
   createdb ecomitra
   ```

3. **Note your database credentials:**
   - Host: `localhost` (or your PostgreSQL host)
   - Port: `5432` (default)
   - Database: `ecomitra`
   - Username: Your PostgreSQL username
   - Password: Your PostgreSQL password

## Step 4: Configure Environment Variables

1. **Copy the example environment file:**
   ```bash
   cp .env.example .env
   ```

2. **Edit `.env` file and fill in your credentials:**

   ```env
   # Database Configuration
   DATABASE_URL="postgresql://username:password@localhost:5432/ecomitra?pgbouncer=true&connection_limit=1"
   DATABASE_URL_UNPOOLED="postgresql://username:password@localhost:5432/ecomitra"
   
   # Clerk Authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
   CLERK_SECRET_KEY="sk_test_..."
   
   # Google Gemini AI
   NEXT_PUBLIC_GEMINI_API_KEY="your_gemini_api_key_here"
   
   # Application URL
   NEXT_PUBLIC_APP_URL="http://localhost:3000"
   ```

### Getting API Keys

#### Clerk Authentication Keys
1. Go to [Clerk Dashboard](https://dashboard.clerk.com)
2. Create a new application or select an existing one
3. Navigate to **API Keys** section
4. Copy:
   - **Publishable Key** → `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
   - **Secret Key** → `CLERK_SECRET_KEY`

#### Google Gemini API Key
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click **Create API Key**
4. Copy the API key → `NEXT_PUBLIC_GEMINI_API_KEY`

## Step 5: Set Up Database Schema

1. **Generate Prisma Client:**
   ```bash
   npm run db:generate
   # or
   bun run db:generate
   ```

2. **Push the database schema:**
   ```bash
   npm run db:push
   # or
   bun run db:push
   ```

   This will create all the necessary tables in your PostgreSQL database.

3. **Optional: Seed initial data (currencies):**
   ```bash
   # This will be done automatically on first run, or you can create a seed script
   ```

## Step 6: Run the Development Server

```bash
npm run dev
# or
bun run dev
```

The application will be available at [http://localhost:3000](http://localhost:3000)

## Step 7: Access the Application

1. Open your browser and navigate to `http://localhost:3000`
2. Sign up or sign in using Clerk authentication
3. Start using the platform!

## Additional Commands

### Database Management

```bash
# Generate Prisma Client (after schema changes)
npm run db:generate

# Push schema changes to database
npm run db:push

# Open Prisma Studio (database GUI)
npm run db:studio

# Reset database (⚠️ WARNING: Deletes all data)
npm run db:reset

# Deploy database changes
npm run db:deploy
```

### Development

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start

# Run linter
npm run lint
```

## Troubleshooting

### Database Connection Issues

**Error: `Can't reach database server`**
- Ensure PostgreSQL is running: `pg_isready` or check service status
- Verify database credentials in `.env`
- Check if PostgreSQL is listening on the correct port (default: 5432)

**Error: `relation does not exist`**
- Run `npm run db:push` to create database tables
- Ensure `DATABASE_URL` is correct

### Clerk Authentication Issues

**Error: `Clerk: Missing publishableKey`**
- Ensure `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` is set in `.env`
- Restart the development server after adding environment variables
- Check that the key starts with `pk_test_` or `pk_live_`

### Gemini AI Issues

**Error: `API key not valid`**
- Verify your Gemini API key at [Google AI Studio](https://makersuite.google.com/app/apikey)
- Ensure `NEXT_PUBLIC_GEMINI_API_KEY` is set correctly
- Check API key quota/limits

### Port Already in Use

**Error: `Port 3000 is already in use`**
- Kill the process using port 3000:
  ```bash
  # Windows
  netstat -ano | findstr :3000
  taskkill /PID <PID> /F
  
  # Mac/Linux
  lsof -ti:3000 | xargs kill
  ```
- Or use a different port: `PORT=3001 npm run dev`

## Project Structure

```
EcoMitra-master/
├── prisma/
│   └── schema.prisma          # Database schema
├── src/
│   ├── actions/               # Server actions (backend API)
│   │   ├── account/
│   │   ├── banking/
│   │   ├── budgets/
│   │   ├── categories/
│   │   ├── chat/              # AI chat functionality
│   │   ├── dashboard/
│   │   ├── investments/
│   │   └── user/
│   ├── app/                   # Next.js app router pages
│   ├── components/            # React components
│   ├── lib/                   # Utilities and config
│   └── middleware.ts          # Auth middleware
├── .env.example               # Environment variables template
├── package.json               # Dependencies
└── README.md                  # Project overview
```

## Next Steps

1. **Explore the Dashboard**: Navigate to `/dashboard` to see your financial overview
2. **Add Bank Accounts**: Connect or manually add bank accounts
3. **Import Transactions**: Upload CSV files with transaction data
4. **Chat with AI**: Visit `/talk` to interact with the AI financial advisor
5. **Set Budgets**: Create budgets for different categories
6. **Track Investments**: Add and monitor your investments

## Support

For issues or questions:
- Check the [README.md](./README.md) for project overview
- Review [PROJECT_JD_ANALYSIS.md](./PROJECT_JD_ANALYSIS.md) for technical details
- Open an issue on the repository

## Production Deployment

For production deployment:

1. Set `NODE_ENV=production` in your environment
2. Use production database (consider managed PostgreSQL like Supabase, Neon, or AWS RDS)
3. Update `NEXT_PUBLIC_APP_URL` to your production domain
4. Use production Clerk keys (`pk_live_` and `sk_live_`)
5. Run `npm run build` to create optimized production build
6. Deploy to Vercel, Railway, or your preferred hosting platform

---

**Happy coding! 🚀**

