# WAXP-CONNECTORS
# WAXP CONNECTORS - Referral & Earn MVP

A comprehensive web-based platform for referral marketing with M-Pesa payment integration, built with Next.js and modern web technologies.

## Features

### 🔐 Authentication & Registration
- Secure user registration with email and phone validation
- M-Pesa STK Push integration for registration fee payment
- Real-time payment status updates
- JWT-based authentication system

### 💰 M-Pesa Integration
- Safaricom Daraja API integration
- STK Push for seamless mobile payments
- Webhook handling for payment confirmations
- Automatic user activation after successful payment

### 🔗 Referral System  
- Unique referral code generation (WAXP-XXXXX format)
- Trackable referral links with attribution
- Instant commission processing
- Referral performance analytics

### 📊 User Dashboard
- Real-time balance and earnings tracking
- Referral progress monitoring
- Payment history and withdrawals
- Task management system (surveys, academic writing)

### 👨‍💼 Admin Interface
- Comprehensive user management
- Payment tracking and reconciliation
- Referral network visualization
- CSV export functionality

## Tech Stack

- **Frontend**: Next.js 13+, React, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Backend**: Next.js API routes
- **Database**: Supabase/PostgreSQL (recommended)
- **Payments**: Safaricom Daraja API (M-Pesa)
- **Authentication**: JWT with secure cookies

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  phone TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  referral_code TEXT UNIQUE NOT NULL,
  referred_by TEXT REFERENCES users(referral_code),
  balance DECIMAL(10,2) DEFAULT 0,
  total_earned DECIMAL(10,2) DEFAULT 0,
  total_withdrawn DECIMAL(10,2) DEFAULT 0,
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'active', 'suspended')),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Payments Table
```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  amount DECIMAL(10,2) NOT NULL,
  mpesa_transaction_id TEXT,
  merchant_request_id TEXT,
  checkout_request_id TEXT,
  phone_number TEXT NOT NULL,
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'success', 'failed')),
  created_at TIMESTAMP DEFAULT NOW(),
  confirmed_at TIMESTAMP
);
```

### Referrals Table
```sql
CREATE TABLE referrals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  referrer_id UUID REFERENCES users(id),
  referee_id UUID REFERENCES users(id),
  commission_amount DECIMAL(10,2),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'completed')),
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Setup Instructions

### 1. Environment Variables
Create a `.env.local` file with the following:

```bash
# M-Pesa Configuration (Get from Safaricom Developer Portal)
MPESA_SHORTCODE=174379
MPESA_PASSKEY=bfb279f9aa9bdbcf158e97dd71a467cd2e0c893059b10f78e6b72ada1ed2c919
MPESA_CONSUMER_KEY=gBx9uKc5FLMrcK9ckfh0ANRpgxoz6cVT8O4t3A5X59n9ih58
MPESA_CONSUMER_SECRET=t2k3kiDtbIYeNAF6FGPKGQa194Wq7cPhzKcq4QyIPTKp7PV8ZKJd12nsvTkfEgY7

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://qtwsiirwdpopbudejggp.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InF0d3NpaXJ3ZHBvcGJ1ZGVqZ2dwIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTkxODQzNDgsImV4cCI6MjA3NDc2MDM0OH0.av8WDg_45xOzD6C2US-oDX3C_StVTPBEX9jxdZgttSc
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InF0d3NpaXJ3ZHBvcGJ1ZGVqZ2dwIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImlhdCI6MTc1OTE4NDM0OCwiZXhwIjoyMDc0NzYwMzQ4fQ.UbLX0foWqULXuP4NQuDQ-Vy0hSI5kO48cB_WyhX97ws

# App Configuration
NEXT_PUBLIC_BASE_URL=http://localhost:3000
JWT_SECRET=O1D4IsBj/6o25c52w1rdjkXpBVKU0xoocK7npqdggjadmMTMawr9shO0YeOQF4npXdzroFrdo4KQJfoVHLh4Pw==
REGISTRATION_FEE=200
REFERRAL_BONUS_PERCENTAGE=0.25
```

### 2. M-Pesa Setup
1. Create an account on [Safaricom Developer Portal](https://developer.safaricom.co.ke)
2. Create a new app and get your Consumer Key and Secret
3. For testing, use sandbox credentials
4. For production, complete KYC and get live credentials

### 3. Database Setup
1. Create a Supabase project
2. Run the SQL schema provided above
3. Enable Row Level Security (RLS)
4. Configure authentication policies

### 4. Installation & Development

```bash
# Clone the repository
git clone <your-repo-url>
cd waxp-connectors

# Install dependencies
npm install

# Start development server
npm run dev
```

## M-Pesa Integration Details

### STK Push Flow
1. User completes registration form
2. System triggers STK Push to user's phone
3. User enters M-Pesa PIN on their device  
4. M-Pesa sends callback to your webhook
5. System processes payment and activates user account

### Webhook Handling
The `/api/mpesa/callback` endpoint processes M-Pesa callbacks:
- Validates payment success/failure
- Updates user status in database
- Processes referral commissions
- Sends notifications to users

### Sample STK Push Payload
```javascript
{
  "BusinessShortCode": "174379",
  "Password": "base64_encoded_password",
  "Timestamp": "20250130120100",
  "TransactionType": "CustomerPayBillOnline", 
  "Amount": 200,
  "PartyA": "254712345678",
  "PartyB": "174379",
  "PhoneNumber": "254712345678",
  "CallBackURL": "https://yourdomain.com/api/mpesa/callback",
  "AccountReference": "WAXP-REG",
  "TransactionDesc": "WAXP CONNECTORS Registration Fee"
}
```

## Referral System Logic

### Code Generation
- Format: `WAXP-` + 6 random alphanumeric characters
- Each user gets a unique code upon successful registration
- Codes are case-insensitive and URL-safe

### Commission Calculation
- Default: 25% of registration fee (KSh 50 per referral)
- Instant credit upon successful referee payment
- Configurable via environment variables

### Tracking
- Referral links: `https://yourdomain.com/register?ref=WAXP-ABC123`
- Attribution tracked through URL parameters
- Stored in database for reporting and analytics

## Security Considerations

### Payment Security
- All M-Pesa credentials stored in environment variables
- Webhook endpoints validate callback authenticity
- Payment statuses tracked and reconciled

### Data Protection
- Passwords hashed using bcrypt
- JWT tokens for session management
- Input validation and sanitization
- SQL injection prevention

### Access Control
- Dashboard access only after payment confirmation
- Admin routes protected with role-based access
- API endpoints secured with authentication middleware

## Deployment

### Production Checklist
- [ ] Update M-Pesa credentials to live environment
- [ ] Configure production database
- [ ] Set up SSL certificates
- [ ] Configure webhook URLs
- [ ] Test payment flow end-to-end
- [ ] Set up monitoring and logging
- [ ] Configure backup strategy

### Recommended Hosting
- **Frontend**: Vercel, Netlify
- **Database**: Supabase, Railway, PlanetScale
- **Files**: Cloudinary, AWS S3

## Support & Maintenance

### Monitoring
- Payment success/failure rates
- User registration conversion
- Referral performance metrics
- System uptime and errors

### Regular Tasks
- Reconcile M-Pesa transactions
- Monitor user engagement
- Update security dependencies
- Backup database regularly

## License

This project is proprietary software. All rights reserved.

## Contact

For technical support or business inquiries, please contact the development team.
