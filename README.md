# Softie's Fit

Online store for African print fabrics in Nigeria, rebuilt from scratch.

> **Status:** plan for the new build. The code is not built yet.

## Features
- **Shop:** home, categories, collections, product pages, colours, size guide, lookbook, gallery
- **Orders:** cart, checkout, tracking, custom orders, proof-of-payment upload, delivery zones
- **Account:** sign-up, sign-in, password reset, two-factor sign-in, addresses, wishlist, orders, reviews
- **Admin:** products, orders, customers, users, content, FAQs, testimonials, messages, alerts, settings, AI assistant
- **Info:** about, contact, FAQ, fabric care, terms, privacy, newsletter

## Stack
React 19, TanStack Start (JavaScript), Tailwind CSS, shadcn/ui

## Integrations
| Service | Used for |
| --- | --- |
| Vercel | Hosting and server functions |
| Supabase Database | Products, orders, customers, content, with Row Level Security |
| Supabase Auth | Sign-in, password reset, two-factor, admin role |
| Supabase Storage | Public product images; private proofs and custom-order files |
| Gemini API | Shopping assistant (with lead capture) and admin product descriptions |
| Paystack | Card, bank transfer and USSD; server-side verification and webhook |
| Resend | Order emails to customers and admin |
| WhatsApp, Instagram | Links for ordering and community |
| Google Fonts | Playfair Display and Inter |

## Gemini API
- Endpoint: `generativelanguage.googleapis.com/v1beta`, method `generateContent`
- Model: `gemini-3.5-flash-lite` (set by `GEMINI_MODEL`)
- Server-side only; the key never reaches the browser
- The assistant answers only from live products, prices, sizes, delivery fees and FAQs

## Environment variables
| Name | Secret |
| --- | --- |
| `VITE_SUPABASE_URL` | No |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | No |
| `SUPABASE_SECRET_KEY` | Yes |
| `GEMINI_API_KEY` | Yes |
| `GEMINI_MODEL` | No |
| `PAYSTACK_SECRET_KEY` | Yes |
| `RESEND_API_KEY` | Yes |
| `EMAIL_FROM` | No |
| `SITE_URL` | No |

## Build order
1. Database, security rules and sign-in
2. Shop pages
3. Cart, checkout and Paystack
4. Admin
5. Gemini features and emails
6. Data migration, testing, launch
