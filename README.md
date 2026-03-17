# PetLegacy - Complete Website Source Code

## Overview

PetLegacy is a comprehensive pet protection planning platform with the following features:

- **50-State Structured Planning System**: Complete pet protection documentation
- **Pet Guardian Vault**: $7.97/month subscription service with secure online access
- **Stripe Payment Integration**: Full checkout, webhooks, and subscription management
- **AI Avatar (Chase-Brent)**: Photorealistic 3D avatar with lifelike movements, lip-sync, and voice synthesis
- **Community Hub**: Weekly trivia, memorials, pet spotlights, and rescue support
- **National Directory**: 50-state pet service directory (vets, emergency clinics, trainers, etc.)
- **Vault Sharing**: Secure token-based invite links for guardians
- **Email Notifications**: Automated emails for subscriptions, renewals, and share invites
- **Vault Templates**: Pre-built care guides (hamster care, etc.) that can be applied to pet profiles
- **Analytics Dashboard**: Comprehensive metrics and usage tracking
- **Viral Pet Quiz**: 6-question personality quiz with social sharing
- **Online-Only Access**: All subscriptions are online-only (no downloads allowed)
- **Subscription Enforcement**: Payment deadline tracking and automatic 14-day termination for unpaid subscriptions

## Technology Stack

- **Frontend**: React 19 + TypeScript + Tailwind CSS 4 + Wouter
- **Backend**: Express 4 + tRPC 11 + Node.js
- **Database**: MySQL with Drizzle ORM
- **3D Graphics**: Three.js (for Chase-Brent avatar)
- **Payment**: Stripe (checkout, webhooks, subscriptions)
- **Voice**: Web Speech API (speech synthesis and recognition)
- **Storage**: S3 (for static assets)
- **Authentication**: Manus OAuth

## Project Structure

```
petlegacy/
├── client/                          # React frontend
│   ├── src/
│   │   ├── pages/                  # Page components (Home, VaultDashboard, etc.)
│   │   ├── components/             # Reusable components
│   │   │   ├── ChaseBrentAvatar.tsx # 3D avatar with Three.js
│   │   │   ├── DashboardLayout.tsx  # Admin/member dashboard layout
│   │   │   └── ...
│   │   ├── lib/
│   │   │   ├── trpc.ts             # tRPC client configuration
│   │   │   ├── avatarEngine.ts     # Avatar animation engine
│   │   │   └── avatarScripts.ts    # Avatar dialogue scripts
│   │   ├── App.tsx                 # Main app with routing
│   │   └── main.tsx                # React entry point
│   ├── index.html                  # HTML template
│   └── package.json
├── server/                          # Express backend
│   ├── _core/                      # Framework core (OAuth, context, etc.)
│   ├── routers.ts                  # Main tRPC router
│   ├── routers/                    # Feature-specific routers
│   │   ├── guardianVault.ts        # Vault subscription and CRUD
│   │   ├── vaultSharing.ts         # Share invite links
│   │   ├── stripe.ts               # Payment processing
│   │   └── ...
│   ├── db.ts                       # Database query helpers
│   ├── services/
│   │   ├── emailService.ts         # Email notifications
│   │   └── subscriptionEnforcement.ts # Payment deadline tracking
│   ├── jobs/
│   │   └── terminateUnpaidSubscriptions.ts # Auto-termination job
│   └── scripts/
│       └── seed-vault-templates.mjs # Seed vault templates
├── drizzle/
│   ├── schema.ts                   # Database schema (Drizzle ORM)
│   └── migrations/                 # SQL migrations
├── shared/                          # Shared types and constants
├── storage/                         # S3 storage helpers
├── package.json                     # Dependencies
├── tsconfig.json                    # TypeScript config
├── vite.config.ts                   # Vite bundler config
└── README.md                        # This file
```

## Key Features Explained

### Chase-Brent Avatar (ChaseBrentAvatar.tsx)

The photorealistic 3D avatar is built with Three.js and features:

- **3D Head Rendering**: Realistic head geometry with brown hair, blue eyes, pink/coral shirt, and black blazer
- **Lifelike Animations**:
  - Natural blinking (4-second cycle)
  - Subtle head sway and rotation
  - Breathing animation
  - Eye movement
  - Mouth animation synchronized with speech
- **Voice Synthesis**: Web Speech API for text-to-speech
- **Voice Input**: Speech-to-text recognition
- **Chat Interface**: Question/answer system with comprehensive knowledge base
- **Auto-Greeting**: Plays welcome message 2.5 seconds after page load
- **Controls**: Play/pause, mute, and voice input buttons

### Pet Guardian Vault

A members-only $7.97/month subscription service:

- **Subscription Management**: Stripe checkout and billing portal
- **Pet Profiles**: Create and manage multiple pet profiles
- **Guardian Information**: Designate trusted guardians
- **Emergency Contacts**: Store emergency contact information
- **Vault Sharing**: Invite guardians with secure token-based links
- **Access Control**: Read-only access for invited guardians
- **Templates**: Apply pre-built care guides to pet profiles
- **Analytics**: Track vault usage and engagement

### Subscription Enforcement

Strict payment deadline tracking:

- **Payment Deadline**: 14 days to pay after subscription renewal
- **Access Control**: Unpaid subscriptions lose access immediately
- **Auto-Termination**: Subscriptions automatically terminate after 14 days unpaid
- **Status Tracking**: `paymentDueDate`, `daysUnpaid`, `terminatedAt` fields
- **Scheduled Job**: Automatic termination runs daily

### Email Notifications

Automated emails for key events:

- **Welcome Email**: Sent when subscription is created
- **Renewal Email**: Sent when subscription renews
- **Cancellation Email**: Sent when subscription is cancelled
- **Share Invite Email**: Sent when vault is shared with a guardian

## Setup Instructions

### Prerequisites

- Node.js 18+ (comes with npm/pnpm)
- MySQL 8.0+ or compatible database
- Stripe account (for payment processing)
- Manus OAuth credentials

### Installation

1. **Extract the ZIP file**:
   ```bash
   unzip petlegacy-complete.zip
   cd petlegacy
   ```

2. **Install dependencies**:
   ```bash
   pnpm install
   ```

3. **Set up environment variables**:
   Create a `.env.local` file in the root directory with:
   ```
   DATABASE_URL=mysql://user:password@localhost:3306/petlegacy
   JWT_SECRET=your-secret-key
   VITE_APP_ID=your-manus-app-id
   OAUTH_SERVER_URL=https://api.manus.im
   VITE_OAUTH_PORTAL_URL=https://portal.manus.im
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
   VITE_FRONTEND_FORGE_API_KEY=your-forge-key
   VITE_FRONTEND_FORGE_API_URL=https://api.manus.im
   BUILT_IN_FORGE_API_URL=https://api.manus.im
   BUILT_IN_FORGE_API_KEY=your-server-forge-key
   OWNER_NAME=Your Name
   OWNER_OPEN_ID=your-open-id
   VITE_APP_TITLE=PetLegacy
   VITE_APP_LOGO=https://cdn.../logo.png
   VITE_ANALYTICS_ENDPOINT=https://analytics.manus.im
   VITE_ANALYTICS_WEBSITE_ID=your-website-id
   ```

4. **Set up the database**:
   ```bash
   # Generate migrations from schema
   pnpm drizzle-kit generate
   
   # Apply migrations to your database
   mysql -u user -p petlegacy < drizzle/migrations/0000_initial.sql
   ```

5. **Seed vault templates** (optional):
   ```bash
   node server/scripts/seed-vault-templates.mjs
   ```

6. **Start the development server**:
   ```bash
   pnpm dev
   ```

   The app will be available at `http://localhost:3000`

## Deployment

### Building for Production

```bash
# Build the frontend
pnpm build

# The backend runs with Node.js
```

### Environment Variables for Production

Update your `.env.local` with production values:
- Use live Stripe keys (not test keys)
- Use production database URL
- Update OAuth URLs to production endpoints
- Set proper JWT_SECRET and other secrets

### Database Migrations

Always run migrations before deploying:

```bash
# Generate new migrations if schema changed
pnpm drizzle-kit generate

# Apply migrations
mysql -u user -p petlegacy < drizzle/migrations/latest.sql
```

## Key API Routes

### tRPC Procedures

All backend operations are exposed through tRPC procedures. Key endpoints:

- **Authentication**: `trpc.auth.me`, `trpc.auth.logout`
- **Vault**: `trpc.vault.subscribe`, `trpc.vault.getSubscription`, `trpc.vault.updateProfile`
- **Sharing**: `trpc.vaultSharing.createShare`, `trpc.vaultSharing.getShares`
- **Stripe**: `trpc.stripe.createCheckoutSession`, `trpc.stripe.getPaymentHistory`
- **Templates**: `trpc.templates.list`, `trpc.templates.apply`

### Webhook Endpoints

- **Stripe Webhooks**: `/api/webhooks/stripe` - Handles payment events
- **Subscription Events**: Automatically updates vault status on payment/cancellation

## Testing

### Run Tests

```bash
pnpm test
```

### Test Files

- `server/auth.logout.test.ts` - Reference test file
- Add tests for new features in `server/*.test.ts`

## Troubleshooting

### Avatar Not Rendering

1. Check browser console for WebGL errors
2. Ensure Three.js is installed: `pnpm list three`
3. Verify GPU acceleration is enabled in browser

### Stripe Payments Not Working

1. Check that `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` are set correctly
2. Verify webhook URL is registered in Stripe dashboard
3. Check server logs for webhook errors

### Database Connection Issues

1. Verify `DATABASE_URL` is correct
2. Ensure MySQL server is running
3. Check database user has proper permissions
4. Run migrations: `pnpm drizzle-kit generate`

### Subscription Access Denied

1. Check `subscriptions` table for payment status
2. Verify `paymentDueDate` and `daysUnpaid` fields
3. Check `subscriptionEnforcement.ts` for access control logic

## Important Notes

### Online-Only Access

All subscriptions are **online-only**. No downloads or file exports are available:
- PDF downloads are disabled
- File exports are disabled
- All data is accessed through the web interface

### Payment Deadline Enforcement

Unpaid subscriptions are strictly enforced:
- Access is blocked immediately if payment is overdue
- Subscriptions auto-terminate after 14 days unpaid
- Scheduled job runs daily to check and terminate unpaid subscriptions

### Avatar Customization

To customize the Chase-Brent avatar:

1. Edit `client/src/components/ChaseBrentAvatar.tsx`
2. Modify Three.js geometry, colors, or animations
3. Update avatar scripts in `client/src/lib/avatarScripts.ts`
4. Restart dev server: `pnpm dev`

## Support and Documentation

- **Manus Framework Docs**: See `README.md` in the template
- **Three.js Docs**: https://threejs.org/docs/
- **tRPC Docs**: https://trpc.io/docs/
- **Stripe Docs**: https://stripe.com/docs
- **Drizzle ORM Docs**: https://orm.drizzle.team/

## License

This project is proprietary. All rights reserved.

## Contact

For questions or support, contact the PetLegacy team.
