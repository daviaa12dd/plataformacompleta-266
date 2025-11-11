# ExecutiveAI Pro - Replit Configuration

## Project Overview
ExecutiveAI Pro is a full-stack SaaS business management platform with:
- React 18 + TypeScript frontend with Vite
- Express.js + TypeScript backend
- PostgreSQL database with Drizzle ORM
- Supabase integration for external data
- WhatsApp Business integration via Evolution API
- Google Calendar synchronization
- Workspace platform (Notion-style)
- Banking integration via Pluggy
- Biometric authentication support

## Technology Stack

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite 5.4
- **UI Components**: Radix UI + Shadcn/ui
- **Styling**: Tailwind CSS
- **State Management**: Zustand + React Query
- **Routing**: Wouter

### Backend
- **Server**: Express.js 5.1
- **Language**: TypeScript
- **Database**: PostgreSQL (Replit-managed)
- **ORM**: Drizzle ORM
- **Authentication**: JWT + Sessions + WebAuthn (biometric)
- **Rate Limiting**: Express Rate Limit

### Integrations (Optional - Configure in UI)
- Supabase (external data storage)
- Evolution API (WhatsApp Business)
- Google Calendar
- Pluggy.ai (200+ Brazilian banks)
- N8N (workflow automation)
- Sentry (error tracking)
- Resend (email)
- Redis (caching)

## Project Structure

```
├── src/                    # React frontend
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components
│   ├── platforms/         # Desktop/Mobile specific code
│   ├── hooks/             # React Query hooks
│   ├── lib/               # Utilities and helpers
│   └── main.tsx           # Frontend entry point
├── server/                # Express backend
│   ├── routes/            # API endpoint handlers
│   ├── lib/               # Backend utilities
│   ├── middleware/        # Express middleware
│   ├── formularios/       # Forms platform
│   └── index.ts           # Server entry point
├── shared/                # Shared types and schema
│   └── db-schema.ts       # Drizzle database schema
└── public/                # Static assets
```

## Configuration

### Environment Secrets (Configured)
- ✅ `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- ✅ `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- ✅ `JWT_SECRET` - JWT signing key
- ✅ `REACT_APP_SUPABASE_URL` - Supabase project URL
- ✅ `REACT_APP_SUPABASE_ANON_KEY` - Supabase public API key

### Optional Secrets (Configure via UI at /configuracoes)
All other integrations can be configured through the application settings UI:
- Evolution API (WhatsApp)
- Google Calendar
- Pluggy
- N8N
- Sentry
- Resend
- Redis
- Cloudflare

## Development Workflow

### Running the Application
The workflow `dev-server` is configured to run:
```bash
npm run dev
```

This starts:
1. Express backend on port 5000 (localhost)
2. Vite dev server integrated via middleware
3. All background jobs and automations

### Database Commands
```bash
npm run db:push         # Sync schema to database
npm run db:push --force # Force reset (caution!)
```

### Build Commands
```bash
npm run build           # Production build
npm start               # Run production server
```

## Deployment Configuration

**Type**: VM (persistent server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

The application requires a VM deployment because it:
- Maintains background jobs
- Runs scheduled tasks
- Keeps persistent connections (WhatsApp, WebSocket)

## Important Notes

### Port Configuration
- **Frontend**: Served on port 5000 (configured in vite.config.ts)
- **Backend**: Integrated with Vite middleware on same port
- **Host**: Frontend uses 0.0.0.0, backend uses localhost
- **Allowed Hosts**: Configured to accept all hosts (required for Replit proxy)

### Database
- PostgreSQL database is managed by Replit
- Schema is defined in `shared/db-schema.ts`
- Migrations are handled automatically via `npm run db:push`
- Never manually write SQL migrations - always use Drizzle commands

### Auto-Initialization
On server startup, the application automatically:
1. ✅ Connects to PostgreSQL database
2. ✅ Syncs with all 12 Supabase tables (if configured)
3. ✅ Creates default labels for WhatsApp
4. ✅ Starts background job queues
5. ✅ Initializes automation manager
6. ✅ Starts quota monitoring
7. ✅ Begins automatic alerting

### Login Credentials
**Default Login**:
- Email: admin@example.com
- Password: 123456

⚠️ **Security Note**: These are development credentials. For production:
1. Change JWT_SECRET and SESSION_SECRET
2. Update login credentials
3. Use strong passwords

## Features Overview

### Core Features
- 🎯 **Executive Dashboard** - Real-time metrics and analytics
- 📅 **Google Calendar** - Automatic synchronization
- 🔐 **Biometric Auth** - Fingerprint/Face login
- 📊 **Workspace** - Notion-style editor with databases and kanban
- 💳 **Banking** - Integration with 200+ Brazilian banks via Pluggy
- 📎 **File Management** - Upload with OCR via N8N
- 📱 **PWA** - Installable app with push notifications
- 📞 **WhatsApp Business** - Messages + automatic labels

### WhatsApp Label System
The application includes an automatic label synchronization system that:
- Connects to Supabase form submissions
- Creates 7 default labels in PostgreSQL
- Syncs form data every 2 minutes
- Works even without existing submissions
- Auto-assigns colored labels in WhatsApp based on form status

### Multi-Tenant Support
- Session-based authentication
- User data isolation
- Configurable per-client settings

## Recent Changes (Import Setup - Nov 11, 2025)

### ✅ Completed Setup Tasks
1. Created .gitignore file with proper Node.js exclusions
2. Installed all npm dependencies (883 packages)
3. Configured PostgreSQL database connection
4. Pushed database schema via Drizzle
5. Set up dev-server workflow on port 5000
6. Verified application runs successfully
7. Configured VM deployment for production
8. Confirmed Supabase auto-connection (12/12 tables)
9. **Fixed Forms API** - Modified GET /api/forms to fetch from Supabase instead of empty local DB
10. **Added Data Normalization** - Implemented toCamelCase helper to convert Supabase snake_case responses to camelCase for frontend compatibility

### 🔍 Current Status
- ✅ Server running on port 5000
- ✅ Vite development server active
- ✅ Database schema synchronized
- ✅ All integrations initialized
- ✅ Login page accessible and functional
- ✅ Supabase connected successfully (12/12 tables)
- ✅ Forms API now fetches from Supabase with proper field name conversion
- ✅ Ready for development and testing

### 🆕 Latest Updates (Forms System Fix)
**Date**: November 11, 2025

**Problem**: The forms page (/admin/ver-formularios) was showing empty results because the API was querying the local PostgreSQL database instead of Supabase, where the actual form data is stored.

**Solution Implemented**:
1. Modified `server/routes/forms.ts` to use `getGlobalSupabaseClient()` for data fetching
2. Added fallback to local PostgreSQL when Supabase is not configured
3. Created `toCamelCase()` helper function to normalize Supabase responses (snake_case → camelCase)
4. Applied conversion to maintain consistency with Drizzle ORM schema expectations

**Technical Details**:
- Supabase returns fields like `created_at`, `updated_at` (snake_case)
- Frontend expects `createdAt`, `updatedAt` (camelCase per Drizzle schema)
- The helper recursively converts all nested objects and arrays
- Both data sources now return identical field structures

## Troubleshooting

### Application Not Loading
1. Check workflow status: dev-server should be RUNNING
2. Verify DATABASE_URL is configured
3. Check logs for errors: Use Replit logs viewer

### Database Issues
1. Run `npm run db:push` to sync schema
2. If needed, use `npm run db:push --force` (caution: resets data)

### Integration Issues
1. Most integrations are optional
2. Configure via UI at /configuracoes
3. Supabase requires REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY

### Service Worker Errors
- Service worker errors in development are normal
- They don't affect core functionality
- PWA features work correctly when deployed

## Next Steps

### For Development
1. Login with admin@example.com / 123456
2. Configure optional integrations in Settings
3. Test all features
4. Customize branding and content

### For Production
1. Update JWT_SECRET and SESSION_SECRET
2. Change default login credentials
3. Configure production integrations
4. Click "Deploy" in Replit
5. Set up custom domain (if needed)

## Documentation
- **Full Technical Docs**: DOCUMENTATION.md
- **WhatsApp Labels**: WHATSAPP_LABELS_AUTO_SYNC.md
- **Export Guide**: GUIA_EXPORT_OTIMIZADO.md
- **Quick Start**: QUICK_START_WHATSAPP_LABELS.md

---

**Last Updated**: November 11, 2025
**Status**: ✅ Fully Operational
**Platform**: Optimized for Replit
**Import**: Successfully completed and tested
