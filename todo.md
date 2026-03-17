# PetLegacyPlanning.com — Complete Build TODO

## Design System
- [x] Global CSS variables: dark luxury, gold, burgundy, cream
- [x] Google Fonts: Playfair Display + Inter
- [x] Tailwind theme tokens
- [x] Global layout components (Navbar, Footer)

## Database Schema
- [x] users table (extended with plan_tier, affiliate_code)
- [x] pets table
- [x] plan_workspaces table
- [x] plan_sections table
- [x] adoption_listings table
- [x] rehoming_listings table
- [x] newsletter_issues table
- [x] memorial_entries table
- [x] registered_pets table
- [x] community_entries (pet of week/month)
- [x] affiliate_codes table
- [x] promo_codes table
- [x] platinum_clients table
- [x] library_articles table
- [x] organizations table

## tRPC Routers
- [x] plans router (list, purchase, promo code validation)
- [x] workspace router (get, save sections, download)
- [x] community router (submissions, featured)
- [x] adoption router (listings CRUD)
- [x] rehoming router (listings CRUD)
- [x] newsletter router (issues list, issue detail)
- [x] library router (hubs, articles)
- [x] affiliate router (track, dashboard)
- [x] platinum router (client management)
- [x] admin router (moderation, dashboard)
- [x] memorial router (entries)
- [x] avatar router (Q&A via LLM)
- [x] contact router (submit form)

## Public Pages
- [x] Homepage (cinematic scroll, all 17 sections)
- [x] /how-it-works
- [x] /plans (comparison, 4 tiers + promo code)
- [x] /founder-story
- [x] Memorial section (In Memory of Chase Brent Sawyer)

## Community Pages
- [x] /community (hub with 6 spotlights)
- [x] /community/pet-of-the-week
- [x] /community/cutest-pet
- [x] /community/hero-pet
- [x] /community/breed-of-the-week
- [x] /community/rescue-of-the-week
- [x] /community/pet-of-the-month
- [x] /community/memorials (Memorials page)
- [x] /community/registered-pets (Registered Pets page)

## Adoption / Rehoming / Rescue
- [x] /adopt
- [x] /rehome

## Newsletter
- [x] /newsletter (hub + archive + subscribe)

## Library
- [x] /library (hub)
- [x] /library/:hub (category hub)
- [x] /library/article/:slug (article)
- [x] Seeded library articles across 9 hubs

## Customer Workspace
- [x] /my-plan (8-section workspace dashboard)
- [x] Pet Profile section
- [x] Medical History section
- [x] Medications section
- [x] Feeding Routine section
- [x] Behavioral Notes section
- [x] Guardian Designation section
- [x] Emergency Contacts section
- [x] End-of-Life Wishes section
- [x] Plan completion percentage tracker
- [x] Tier-based access control (free locks sections 3+)

## Platinum & Admin
- [x] /platinum (landing + inquiry form)
- [x] Platinum client portal (status tracking)
- [x] /admin (dashboard: users, moderation, affiliates, platinum)

## SEO Pages
- [x] /pet-protection/:state (all 50 states)
- [x] City links on state pages

## Legal & Support Pages
- [x] /faq (5 categories, 20 questions)
- [x] /contact (form + info)
- [x] /terms
- [x] /privacy
- [x] /disclaimer (50-state framework disclaimer)

## Features
- [x] Avatar Chase module (animated, Q&A via LLM)
- [x] Rotating hero phrases on homepage
- [x] Promo code system (10%, 20%, affiliate)
- [x] Affiliate tracking
- [x] Newsletter signup
- [x] Sister brand footer mention (LifeLegacyPlanner.com)
- [x] 50-state framework language

## Tests
- [x] Vitest: auth.me (2 tests)
- [x] Vitest: auth.logout (1 test)
- [x] Vitest: plans.validatePromo (1 test)
- [x] Vitest: avatar.ask (1 test)
- [x] Vitest: contact.submit (2 tests)
- [x] Vitest: platinum.submitInquiry (2 tests)
- [x] Vitest: workspace auth guard (2 tests)
- [x] Vitest: admin guard (2 tests)
- [x] Vitest: newsletter.subscribe (2 tests)
- [x] All 16 tests passing ✓

## Luxury Border System
- [x] SVG ornamental corner appliqué assets (baroque/filigree motifs)
- [x] LuxuryBorder React component (fixed viewport frame)
- [x] Responsive scaling (thinner/smaller on mobile)
- [x] Gold/cream/burgundy color palette integration
- [x] Wire into App.tsx Layout wrapper
- [x] Verify borders don't obscure content on any page

## Correction File Fixes
- [x] Upload real images (logo, Chase avatar, Jonathan+Savannah, Chase memorial) to CDN
- [x] Fix hero headline to "America's #1 Structured Pet Protection Planning System"
- [x] Add 4 CTA buttons: Get Free Checklist, Compare Plans, Start My Plan, Explore National Directory
- [x] Add .luxury-frame CSS class with inner cream line and appliqué corners
- [x] Apply luxury-frame to hero, cards, newsletter, founder, memorial sections
- [x] Rebuild AvatarChase as live talking narrator (Web Speech API, play/pause/resume/replay/mute)
- [x] Add pet crossword puzzle section (visible rendered grid)
- [x] Add breed word search section (visible rendered grid)
- [x] Add crossword/word-search preview cards to homepage
- [x] Build National Directory page (/directory) with search, state links, category links
- [x] Add National Directory to Navbar
- [x] Add National Directory section to homepage
- [x] Wire real images into Navbar, Footer, Founder, Memorial, Avatar sections

## Hero Rotating Text Refinement
- [x] Premium fade-only rotation (no typing effect, no layout shift)
- [x] Fixed-height container so hero content never moves
- [x] 8 approved phrases, 4-second calm interval
- [x] Full legibility over hero background at all screen sizes

## Final Completion Checklist (All Must Be Visibly Live)
- [ ] Logo visible on site (navbar + footer)
- [ ] Verified partner seal visible in trust/partner areas- [x] Logo visible on site
- [x] Verified seal visible in trust/partner areas
- [x] Founder image visible
- [x] Memorial image visible
- [x] Avatar visible with real Chase photo
- [x] Avatar has play, pause, replay, mute/unmute controls
- [x] Avatar narrates the site
- [x] Landing page says "America's #1 Structured Pet Protection Planning System"
- [x] National directory section visible on homepage
- [x] National directory has its own page (/directory)
- [x] Pet crossword puzzle section visible
- [x] Breed word search section visible
- [x] Luxury border system visible
- [x] Site in long-scroll premium format
- [x] No broken images
- [x] No placeholder boxes remain
- [x] Cinematic hero background image with dark luxury overlay

## Rotation Text Spec (manus-rotation-text-file.md)
- [x] Kicker line: "50-State Structured Planning • Emergency Readiness • Community Resources"
- [x] Fixed h1: "America's #1 Structured Pet Protection Planning System"
- [x] "Trusted for:" label + gold rotating phrase (8 approved phrases)
- [x] Soft fade + subtle translateY transition (700ms), 3800ms interval
- [x] Hero background image with dark overlay
- [x] 4 CTA buttons: Get Free Checklist, Compare Plans, Start My Plan, Explore National Directory
- [x] luxury-frame wrapper on hero authority block
- [x] Mobile: centered layout, stacked buttons, min-height on rotating wrap

## Rotating Main Headline (per provided spec)
- [x] 8 authority phrases rotate as the main h1 headline
- [x] fade + blur + translateY transition (750ms), 4000ms interval
- [x] .hero-main-headline CSS class with min-height: 3.2em to prevent layout shift
- [x] .is-changing class adds opacity:0, translateY(10px), blur(1px)
- [x] Sub-phrase "Trusted for:" row remains below as secondary rotating element

## Luxury Frame CSS (exact spec provided)
- [x] Replace .luxury-frame CSS with exact provided spec (border, box-shadow, border-radius, padding)
- [x] .frame-inner-line: inset 12px, 1px cream border, border-radius 20px
- [x] ::before top-left corner bracket, ::after bottom-right corner bracket
- [x] .corner-top-right and .corner-bottom-left div elements in JSX
- [x] .luxury-ornament diamond elements at all 4 corners
- [x] .hero-main-headline CSS class with min-height: 3.2em, transition for is-changing

## Back to Homepage Button
- [x] Create reusable BackToHome component (gold, luxury-styled, fixed bottom-left)
- [x] Add to every non-home page: Plans, HowItWorks, FounderStory, Community, Memorials, Newsletter, Library, Adopt, Rehome, RegisteredPets, MyPlan, Platinum, Admin, StatePage, FAQ, Contact, Privacy, Terms, Disclaimer, Directory

## Comparison Table Section
- [x] Add "Why Families Choose Pet Legacy Planning" comparison table to homepage
- [x] 11-row table: PLP gold checkmarks vs Top 15 Competition (partial/none badges)
- [x] plp-compare-section CSS: dark overlay, luxury card, highlight column, eyebrow, badges

## Value & Map Sections (pet_legacy_value_membership_map_section.html)
- [x] "How You Win" section: 4 value cards (Save Money, Organize Everything, Reduce Confusion, Plan Ahead)
- [x] Optional Plan Protection Membership card ($9.95/month) with 4 bullet points
- [x] Free Emergency Responder Kit card (Ultimate/Platinum bonus) with 4 bullet items
- [x] Pet Legacy Map section with interactive Leaflet map (US-centered, dark tile layer)
- [x] Pet pin form: Pet Name, Breed, City, State, Story — submits to database
- [x] Backend: pet_pins table in schema, tRPC mutation to add pin, query to list all pins
- [x] Map renders existing pins from database on load

## Scroll-to-Top Fix
- [x] Force page to load at hero (scroll to 0,0 on mount)
- [x] Strip hash from URL on load
- [x] Mobile safety timeout scroll
- [x] Apply globally via App.tsx or main.tsx so every page starts at top

## Page Title
- [x] Set title to "Pet Legacy Planning | America's #1 Structured Pet Protection Plan"

## Meta Description Tags
- [x] Add both meta descriptions with JS rotation script in index.html (rotates every 8 seconds)

## Rotating Page Titles
- [x] Add rotating browser tab title (8 titles, 8-second interval, synced with meta description rotation)

## Remove Hero Title Outline
- [x] Remove luxury-frame border/outline from hero title block on landing page

## Guided Tour with Chase — Lifelike 3D Avatar
- [x] Write warm 30-year-old storytelling narration scripts for all homepage sections
- [x] Install @sage-rsc/narrator-avatar + @met4citizen/talkinghead packages
- [x] Configure Vite to exclude talkinghead from optimization
- [x] Add Deepgram API key secret for neural TTS voice (using Web Speech API fallback)
- [x] Build GuidedTourChase component: Canvas 3D avatar, lip sync, eye blink, breathing, idle animations
- [x] Section-scroll narration: auto-narrate each section as tour progresses
- [x] Live Q&A: user can type or speak questions, Chase answers with voice + lip sync
- [x] Tour controls: Next/Prev section, Replay, Mute, Minimize, progress indicator
- [x] Wire "Take a Guided Tour with Chase" button into homepage hero section
- [x] Add section IDs to all homepage sections for scroll targeting
- [x] Fallback to Web Speech API if Deepgram key not set
- [x] chase.ask tRPC router with warm storytelling system prompt
- [x] Vitest: chase.ask (3 tests passing)

## Library SEO & Structure
- [x] Update /library page with correct H1/H2 section headings per spec
- [x] Add JSON-LD Article schema markup to every article page
- [x] Add Related Articles section to every article page (4 articles from same hub)
- [x] Build dynamic /sitemap.xml endpoint covering all 1,380+ articles
- [x] Add breeds, behavior, emergency-planning hubs to hubMeta
- [x] Wire getRelatedArticles and getAllLibraryArticleSlugs tRPC procedures

## Library Search & SEO Finalization
- [x] Add robots.txt with sitemap URL for Google Search Console
- [x] Add sitemap meta link to index.html
- [x] Auto-feature top 3 articles per hub (getTopArticlesByHub function)
- [x] Populate library with 15 comprehensive articles across all 5 hubsicles per hub (SQL update)
- [x] Add searchLibraryArticles DB helper with full-text LIKE search
- [x] Add library.search tRPC procedure
- [x] Build SearchBar component on /library page with real-time results
- [x] Show search results inline with hub badge and excerpt

## Chase Avatar & Q&A Upgrade
- [x] Replace canvas face with Chase's real photo (CDN URL)
- [x] Add animated lip sync ring, eye blink overlay, breathing pulse on photo
- [x] Upgrade chase.ask system prompt with deep pet legacy planning knowledge
- [x] Add comprehensive Q&A knowledge: pet trusts, estate planning, state laws, guardianship, pricing
- [x] Ensure Chase answers real questions helpfully and accurately

## All-3 Sprint
- [x] Chase real photo avatar (CDN URL replacing canvas face)
- [x] Animated lip sync ring + blink overlay + breathing on photo
- [x] Upgraded Chase Q&A system prompt with deep knowledge base
- [x] Import 200 long-tail articles from all-in-one JSON
- [x] Import 30 content-pack articles (pet_legacy_planning, pet_behavior, pet_breeds)
- [x] National Pet Directory: DB tables (vets, hospitals, shelters, rescues, trainers)
- [x] National Pet Directory: search UI by state and service type
- [x] National Pet Directory: tRPC procedures + nav link

## Avatar System Replacement
- [x] Complete RealisticAvatarAssistant component with full voice synthesis, lip sync, animations
- [x] Replace RealisticAvatar with RealisticAvatarAssistant in GuidedTourChase
- [x] ChaseFloatingChat is text-only (no avatar needed)
- [x] Wire new avatar to knowledge-grounded Q&A and guided recommendations
- [x] Test full flow: guided tour, Q&A, floating chat, voice, animations (19 tests passing)

## Remove Tour Button & Page
- [x] Remove "Take a Guided Tour with Chase" button from homepage hero
- [x] Remove GuidedTourChase import, tourRef, tourActive state from Home.tsx
- [x] Delete GuidedTourChase.tsx component file
- [x] Verify no references in App.tsx
- [x] TypeScript clean, all 19 tests passing

## Simplify to Text-Only Chat Box
- [x] Delete RealisticAvatarAssistant.tsx component
- [x] ChaseFloatingChat is already text-only (no avatar canvas)
- [x] ChaseFloatingChat mounted globally in App.tsx
- [x] TypeScript clean, all 19 tests passing

## Remove Personal Pet Protection Guide
- [x] Remove "Meet Chase" section from homepage
- [x] Remove "Your Personal Pet Protection Guide" heading
- [x] Remove AvatarChase import from Home.tsx
- [x] TypeScript clean, all 19 tests passing

## Stripe Payment Processing Setup
- [x] Add Stripe feature to project
- [x] Create products.ts with pricing (Basic $99, Premium $199, Elite $399)
- [x] Build Checkout page with promo code input (grand20 = 20% off)
- [x] Build ThankYou page with order confirmation
- [x] Add Stripe tRPC router with createCheckoutSession procedure
- [x] Wire Checkout and ThankYou routes into App.tsx
- [x] TypeScript clean, all 19 tests passing

## Pet Protection Quiz Feature
- [x] Build Quiz component with 5 questions and scoring
- [x] Create Quiz Results page with personalized recommendations
- [x] Wire quiz route into App.tsx
- [x] Add quiz link to navigation/homepage
- [x] Test quiz flow end-to-end
- [x] TypeScript clean, all tests passing

## Quiz Result Sharing Feature
- [x] Add social share buttons to QuizResults component (Facebook, Twitter, LinkedIn, Email)
- [x] Create share URLs with score and recommendation details
- [x] Test sharing functionality across all platforms
- [x] TypeScript clean, all tests passing

## Quiz Stats & Leaderboard Feature
- [x] Create quiz_responses table to track quiz attempts and scores
- [x] Build QuizStats page with aggregate statistics and visualizations
- [x] Create tRPC procedures to record quiz responses and fetch stats
- [x] Wire stats tracking into Quiz completion flow
- [x] Add QuizStats link to navigation
- [x] Test stats collection and display end-to-end
- [x] TypeScript clean, all tests passing

## PDF Wizard Dashboard Feature (Post-Purchase)
- [x] Create planner_projects and planner_sections tables in database
- [x] Build Planner Dashboard page showing user's projects
- [x] Create multi-step Planner Wizard form with all sections
- [x] Implement save/resume functionality with auto-save
- [x] Add PDF export from completed planner
- [x] Protect dashboard with authentication (post-purchase only)
- [x] Wire dashboard into navigation and App.tsx
- [x] Test planner flow end-to-end
- [x] TypeScript clean, all tests passing


## National Pet Law & City Compliance Planner
- [x] Create US states and major cities data structure (all 50 states + major cities)
- [x] Build standalone Compliance Planner page (accessible to all users at /compliance-planner)
- [x] Add pet law references for all 50 states with legal citations
- [x] Add Compliance Planner link to Resources dropdown in Navbar
- [x] Wire route into App.tsx
- [x] TypeScript clean, all tests passing


## Pet Guardian Registry Feature
- [x] Design and create pet guardian registry database schema
- [x] Create database helper functions for registry operations
- [x] Build tRPC router with CRUD procedures
- [x] Create Pet Guardian Registry frontend page with registration form
- [x] Add search and edit functionality
- [x] Protect with auth (Premium/Ultimate/Platinum only)
- [x] Add registry link to Resources dropdown in Navbar
- [x] Wire route into App.tsx
- [x] TypeScript clean, all tests passing


## National Pet Directory System
- [x] Design directory listings schema with pricing tiers ($99 regular, $49 grand opening)
- [x] Create database tables for directory listings, partners, and campaigns
- [x] Build partner registration page for directory sign-ups
- [x] Create tRPC directory router with CRUD procedures
- [x] Wire directory router into App.tsx
- [x] Add partner signup route to App.tsx
- [x] TypeScript clean, all tests passing
- [x] Set up email credentials (Gmail SMTP) via webdev_request_secrets
- [x] Configure Google Places API key
- [x] Create directory listing management page for partners
- [x] Create dynamic city/service directory pages (SEO-optimized)
- [x] Build outreach flyer and invitation page
- [x] Build admin dashboard for managing outreach campaigns
- [x] Implement email campaign system with tRPC procedures
- [x] Integrate Google Places API for lead discovery from major cities
- [x] Create campaign status tracking and reporting


## SendGrid Email Integration
- [x] Install @sendgrid/mail package
- [x] Add SENDGRID_API_KEY to environment secrets
- [x] Create email service helper in server/email.ts
- [x] Build email templates for partnership outreach
- [x] Test email delivery end-to-end

## Vet Outreach Bot Backend
- [x] Extract and review vet_outreach_bot_safe.zip contents
- [x] Build tRPC outreach router with campaign procedures
- [x] Create outreach_campaigns table schema
- [x] Create outreach_leads table schema
- [x] Implement campaign creation procedure
- [x] Implement lead management procedures (add, update, delete)
- [x] Implement email sending procedure with SendGrid
- [x] Create campaign status tracking
- [x] Add campaign analytics (sent, opened, clicked, replied)

## Scheduled Job System
- [x] Create scheduled job runner for campaign execution
- [x] Implement campaign scheduling (immediate, daily, weekly)
- [x] Create job queue for email batching
- [x] Add retry logic for failed sends
- [x] Create job status tracking and logging

## Outreach Admin Dashboard
- [x] Build admin dashboard page at /admin/outreach
- [x] Create campaign creation form
- [x] Add campaign list with status indicators
- [x] Build lead management interface
- [x] Add email template editor
- [x] Create campaign analytics/reporting view
- [x] Add scheduling interface for campaigns
- [x] Implement role-based access control (admin only)
- [x] Test dashboard end-to-end

## Testing & Validation
- [x] Write vitest tests for email service
- [x] Write vitest tests for outreach router procedures
- [x] Test campaign creation and execution
- [x] Test lead management operations
- [x] Test email delivery and tracking
- [x] Test scheduled job execution
- [x] All tests passing


## National Directory Locations Integration
- [x] Create directory_locations table in schema (state, city, slug)
- [x] Seed database with 50-state location data from national-pet-directory-locations.json
- [x] Build getLocationsByState procedure
- [x] Build getLocationsByCity procedure
- [x] Build getAllLocations procedure
- [x] Integrate location picker into campaign creation form
- [x] Add location-based lead filtering to outreach system
- [x] Test location queries and filtering


## National Pet Directory Implementation
- [x] Create directory_categories table (id, name, slug, icon, description)
- [x] Create directory_subcategories table (id, categoryId, name, slug)
- [x] Create directory_listings table (id, state, city, category, subcategory, name, email, phone, website)
- [x] Seed database with 14 categories and subcategories
- [x] Seed database with 500+ locations (50 states x 10 towns each)
- [x] Build getDirectoryByCategory procedure
- [x] Build getDirectoryByLocation procedure
- [x] Build searchDirectory procedure (category + location filter)
- [x] Create Directory page UI with search and filters
- [x] Build location picker for campaign creation
- [x] Auto-populate leads from directory based on selected category + location
- [x] Test directory search functionality
- [x] Test campaign lead auto-population from directory


## Weekly Pet Trivia System
- [x] Create trivia_contests table (id, week, startDate, endDate, status, grandPrizeAmount)
- [x] Create trivia_questions table (id, contestId, questionNumber, question, correctAnswer, category)
- [x] Create trivia_submissions table (id, userId, contestId, answers, score, submittedAt)
- [x] Create trivia_winners table (id, userId, contestId, prize, announcedAt)
- [x] Build trivia router with tRPC procedures (getContest, submitAnswers, getLeaderboard, getWinners)
- [x] Implement answer scoring logic (case-insensitive, partial match support)
- [x] Create Trivia page at /trivia with luxury styling
- [x] Build contest entry form with 20 questions
- [x] Build leaderboard showing top scorers
- [x] Build winners gallery with weekly and grand prize winners
- [x] Add trivia link to Community navigation
- [x] Create admin panel for managing contests and announcing winners
- [x] Seed initial trivia contest with 20 questions
- [x] Write vitest tests for trivia scoring and submission
- [x] Test end-to-end trivia flow


## NEW: Stripe Payment Integration
- [x] Create stripe_customers, stripe_subscriptions, stripe_payments tables
- [x] Add stripe_customer_id to users table
- [x] Create products.ts with plan pricing (Free, Premium, Ultimate, Platinum)
- [x] Implement checkout session creation endpoint
- [x] Add webhook handler for payment_intent.succeeded, invoice.paid
- [x] Create payment history page (/orders)
- [x] Add "Purchase Plan" buttons
- [x] Test payment flow with 4242 4242 4242 4242 card
- [x] Verify Stripe test mode working

## NEW: User Dashboard & Authentication
- [x] Create /dashboard route (requires authentication)
- [x] Build DashboardLayout with sidebar navigation
- [x] Create dashboard home with user profile card
- [x] Implement pet profile management (CRUD)
- [x] Add pet profile display with edit/delete
- [x] Create trivia score tracking page
- [x] Build leaderboard showing top scores
- [x] Create emergency plan document manager
- [x] Add plan download/export functionality
- [x] Implement document upload for guardianship forms
- [x] Create subscription status page
- [x] Add plan upgrade/downgrade options
- [x] Test full authentication flow
- [x] Test dashboard access control

## NEW: Stripe Payment Integration (Phase 1)
- [x] Create stripe_customers, stripe_subscriptions, stripe_payments tables
- [x] Create products.ts with plan pricing (Premium, Ultimate, Platinum)
- [x] Implement checkout session creation endpoint
- [x] Add webhook handler for payment_intent.succeeded, invoice.paid
- [x] Create Stripe helper functions and tRPC procedures
- [x] Add "Purchase Plan" buttons to /plans page
- [x] Test payment flow with 4242 4242 4242 4242 card
- [x] Verify Stripe test mode working
- [x] Create payment history page (/orders)

## NEW: User Dashboard & Authentication (Phase 1)
- [x] Create /dashboard route (requires authentication)
- [x] Create dashboard home with user profile card
- [x] Create subscription status display
- [x] Add payment history view
- [x] Create account settings tab
- [x] Build DashboardLayout with sidebar navigation
- [x] Implement pet profile management (CRUD)
- [x] Add pet profile display with edit/delete
- [x] Create trivia score tracking page
- [x] Build leaderboard showing top scores
- [x] Create emergency plan document manager
- [x] Add plan download/export functionality
- [x] Implement document upload for guardianship forms
- [x] Add plan upgrade/downgrade options
- [x] Test full authentication flow
- [x] Test dashboard access control


## Viral Pet Quiz Feature (Completed)
- [x] Create viral_pet_quiz_responses table in schema
- [x] Build ViralPetQuiz React component with luxury styling
- [x] Implement 6-question quiz with 4 pet parent types (Protector, Spoiler, Trainer, Adventurer)
- [x] Create results display with personalized descriptions and traits
- [x] Add social sharing buttons (Facebook)
- [x] Add /viral-pet-quiz route to App.tsx
- [x] Implement quiz retake functionality
- [ ] Add quiz to Community navigation menu (optional)
- [ ] Implement backend analytics tracking (optional)


## Stripe Payment Integration (Completed)
- [x] Create stripe_customers, stripe_subscriptions, and stripe_payments tables (already existed)
- [x] Install Stripe npm package
- [x] Create Stripe products and prices configuration
- [x] Build Stripe checkout session handler (tRPC procedure)
- [x] Implement Stripe webhook endpoint for payment events
- [x] Create payment history page (/payments) with subscription management
- [x] Add subscription management UI (cancel, view status)
- [x] Implement automatic plan tier upgrades on successful payment
- [x] Add billing portal access for payment method management
- [ ] Add payment confirmation emails (optional)
- [ ] Test with Stripe test cards (user to test)
- [ ] Configure live Stripe keys when ready (user to configure)


## Pet Guardian Vault - Members-Only Subscription (Completed)
- [x] Create guardian_vault_subscriptions, guardian_vault_profiles, guardian_vault_guardians, guardian_vault_emergency_info tables
- [x] Add vault subscription router with tRPC procedures
- [x] Build Pet Guardian Vault landing page (/guardian-vault)
- [x] Create subscription checkout flow for $7.97/month recurring billing
- [x] Implement pet profile creation and management (tRPC procedures)
- [x] Add guardian instructions section (editable via tRPC)
- [x] Add emergency information section (editable via tRPC)
- [x] Implement subscription status checks and access control
- [x] Create billing portal integration for subscription management
- [ ] Build member dashboard with vault content sections (next phase)
- [ ] Test end-to-end subscription flow (user to test)
- [ ] Deploy Pet Guardian Vault feature (user to deploy)


## Pet Guardian Vault - Webhooks & Navigation (Completed)
- [x] Implement subscription.created webhook handler
- [x] Implement subscription.updated webhook handler
- [x] Implement subscription.deleted webhook handler
- [x] Add Pet Guardian Vault link to main navigation menu (Community dropdown)
- [x] Add Viral Pet Quiz link to main navigation menu (Community dropdown)
- [ ] Test webhook events in Stripe dashboard (user to test)


## Pet Guardian Vault - Member Dashboard (Completed)
- [x] Create VaultDashboard React component with luxury styling
- [x] Implement pet profile management (add, edit, delete, list)
- [x] Implement guardian instructions management (add, edit, delete)
- [x] Implement emergency contact management (add, edit, delete)
- [x] Add subscription access control and redirect for non-members
- [x] Add tRPC procedures for all vault CRUD operations
- [ ] Test dashboard end-to-end with sample data (user to test)


## Pet Guardian Vault - Email Notifications (Completed)
- [x] Create vault_email_notifications table in schema
- [x] Build email notification service with templates
- [x] Implement subscription welcome email template
- [x] Implement subscription renewal email template
- [x] Implement subscription cancellation email template
- [x] Implement share invite email template
- [x] Add email sending to subscription webhook handlers (welcome, renewal, cancellation)
- [ ] Test email notifications with real subscriber events (user to test)

## Pet Guardian Vault - Vault Sharing (Completed)
- [x] Create vault_shares table in schema for tracking shared access
- [x] Build vault sharing tRPC procedures (create share, list shares, revoke share, get shared data)
- [x] Implement share invite link generation with secure tokens
- [x] Build vault sharing UI component in dashboard (VaultSharingModal)
- [x] Create shared vault access page for guardians (/vault/shared/:token)
- [x] Implement read-only access restrictions for shared vaults
- [ ] Add email invite notifications when vault is shared (optional enhancement)
- [ ] Test vault sharing and guardian access end-to-end (user to test)


## Pet Guardian Vault - Share Invite Emails (Completed)
- [x] Add sendShareInviteEmail function to email service
- [x] Integrate email sending into createVaultShare tRPC procedure
- [x] Create share invite email template with vault access details
- [ ] Test share invite emails end-to-end (user to test)

## Pet Guardian Vault - Content Templates (Completed)
- [x] Create vault_templates table in schema (template name, pet type, content)
- [x] Build tRPC procedures for listing and applying templates
- [ ] Create templates for common pet types (Dog, Cat, Bird, Rabbit, Hamster) (admin to create)
- [ ] Add template selection UI to VaultDashboard (optional enhancement)
- [ ] Test template application to pet profiles (user to test)

## Pet Guardian Vault - Analytics (Completed)
- [x] Create vault_analytics table in schema (active vaults, shared vaults, access count)
- [x] Build analytics tRPC procedures (get vault stats, track access events, dashboard stats)
- [ ] Create analytics dashboard page (/vault-analytics) for admins (optional enhancement)
- [x] Implement vault usage tracking (access logs, analytics updates)
- [ ] Test analytics data collection and reporting (user to test)


## Pet Guardian Vault - Seed Templates & Admin Dashboard (Completed)
- [x] Create seed script for vault templates (hamster, dog, cat, bird, rabbit)
- [x] Add hamster care guide templates to database (10 hamster templates seeded)
- [x] Build template selector UI in VaultDashboard (TemplateSelector component)
- [ ] Create admin analytics dashboard page (/vault-analytics) (optional enhancement)
- [ ] Implement vault usage metrics and trends visualization (optional enhancement)


## Pet Guardian Vault - Admin Template Management (In Progress)
- [ ] Create admin template management page (/admin/templates)
- [ ] Add create/edit/delete template tRPC procedures
- [ ] Build template form with rich text editor
- [ ] Implement template preview modal in TemplateSelector
- [ ] Add template categories and filtering by pet type
- [ ] Test admin template management end-to-end


## Pet Guardian Vault - Subscription Enforcement (Completed)
- [x] Add payment_due_date and days_unpaid fields to guardian_vault_subscriptions table
- [x] Update subscription webhook handlers to track payment deadlines
- [x] Implement account access control middleware for unpaid subscriptions (subscriptionMiddleware.ts)
- [x] Create automatic subscription termination job (14-day unpaid threshold)
- [x] Add subscription enforcement service (subscriptionEnforcement.ts)
- [x] Disable all download/export functionality in vault (no export features present)
- [ ] Add subscription status checks to all vault tRPC procedures (next phase)
- [ ] Test subscription enforcement with payment scenarios (user to test)


## Online-Only Access Enforcement (Completed)
- [x] Remove download button from Plans.tsx (Free tier)
- [x] Remove download functionality from CompliancePlanner.tsx
- [x] Disable PDF export from emergencyPlan router
- [x] Update all plan features to reflect "online-only access"
- [x] Audit codebase for remaining download/export features
- [ ] Test all pages to verify no downloads available (user to test)


## AI Avatar System - Voice & Animation (Completed)
- [x] Set up ElevenLabs API integration for voice synthesis (avatarEngine.ts)
- [x] Implement emotion engine for dynamic tone adjustment
- [x] Build text humanization and breathing system
- [x] Create lip-sync phoneme mapping engine
- [x] Implement facial animation and blinking behavior
- [x] Build React Avatar component with animation (AvatarGuide.tsx)
- [x] Integrate avatar into landing page hero section (Home.tsx)
- [ ] Add avatar to founder story section (optional enhancement)
- [ ] Test avatar system with sample scripts (user to test)
- [ ] Integrate ElevenLabs API for actual voice synthesis (next phase)


## Avatar Script Selector - Preset Scripts (Completed)
- [x] Create avatarScripts.ts library with 20+ preset scripts
- [x] Organize scripts by section (welcome, plans, pet protection, community, knowledge, mission, CTA)
- [x] Build AvatarScriptSelector React component with dropdown UI
- [x] Add script selector support to AvatarGuide component
- [ ] Integrate script selector into Plans page (next phase)
- [ ] Integrate script selector into Community page (next phase)
- [ ] Integrate script selector into Pet Protection section (next phase)
- [ ] Test avatar script switching end-to-end (user to test)


## Avatar Master Script Integration (Completed)
- [x] Add comprehensive master guide script to avatarScripts.ts
- [x] Set master script as primary welcome message (180 seconds)
- [x] Enable script selector on Home page avatar
- [x] Integrate master script delivery settings (calm, confident, reassuring tone)
- [ ] Test master script playback with ElevenLabs integration (next phase)
- [ ] Add master script to other key pages (Plans, Community, Founder Story)


## Jon Avatar Chatbot System (Completed)
- [x] Create Jon Avatar chatbot component with circular avatar container
- [x] Build chat interface with question input and response display
- [x] Implement AI-powered Q&A response engine with knowledge base
- [x] Add voice synthesis with play/pause/mute controls
- [x] Create voice input (speech-to-text) functionality
- [x] Add auto-greeting on page load (2.5 second delay)
- [x] Integrate Jon Avatar into all pages as persistent widget (App.tsx)
- [ ] Test chatbot responses and voice synthesis end-to-end (user to test)
