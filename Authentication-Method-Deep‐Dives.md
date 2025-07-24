# Authentication Method Deep-Dives

This page provides detailed analysis of various authentication methods, with special emphasis on the critical distinction between user authentication and API authorization.

## Table of Contents
- [Key Concept: Authentication vs API Authorization](#key-concept-authentication-vs-api-authorization)
- [API Key Deep-Dive](#api-key-deep-dive)
- [OAuth 2.0 Deep-Dive](#oauth-20-deep-dive)
- [JWT (JSON Web Tokens) Deep-Dive](#jwt-json-web-tokens-deep-dive)
- [HTTP Basic Authentication Deep-Dive](#http-basic-authentication-deep-dive)
- [API Signature Methods Deep-Dive](#api-signature-methods-deep-dive)
- [Mutual TLS (mTLS) Deep-Dive](#mutual-tls-mtls-deep-dive)

## Key Concept: Authentication vs API Authorization

### The Critical Distinction

**⚠️ Important:** There's a fundamental difference between:
1. **User Authentication** - Proving who you are to obtain API credentials
2. **API Authorization** - Using credentials to authorize API requests

### The Two-Phase Process

#### Phase 1: User Authentication (Human → System)
This is where a **person** proves their identity to obtain API credentials:

```
User (Human) → Authentication → System → Issues API Key
```

**Methods used:**
- Username/password login
- Multi-factor authentication (MFA)
- Single Sign-On (SSO)
- Biometric authentication
- Social login (Google, GitHub, etc.)

**Purpose:** Verify the human user's identity before granting them the ability to generate API credentials.

#### Phase 2: API Authorization (Application → API)
This is where an **application** uses credentials to authorize API requests:

```
Application → API Key/Token → API Server → Authorizes Request
```

**Methods used:**
- API keys
- Bearer tokens
- OAuth access tokens
- API signatures

**Purpose:** Authorize programmatic access to resources without requiring human intervention.

### Real-World Example

**Stripe's Implementation:**
1. **User Authentication:** Developer logs into Stripe dashboard with email/password + 2FA
2. **Key Generation:** Authenticated user creates API keys in the dashboard
3. **API Authorization:** Application uses those API keys to process payments

```javascript
// Phase 1: User authenticates via web interface (not shown in code)
// User logs in → Stripe dashboard → Creates API key

// Phase 2: Application authorizes API requests
const stripe = require('stripe')('sk_test_...'); // API key from Phase 1
const payment = await stripe.charges.create({ // API request authorization
  amount: 2000,
  currency: 'usd',
  source: 'tok_visa'
});
```

### Why This Distinction Matters

#### 1. Security Boundaries
- **User authentication** protects against unauthorized credential generation
- **API authorization** protects against unauthorized resource access
- Compromise of one doesn't necessarily compromise the other

#### 2. Different Threat Models
- **User authentication** defends against account takeover
- **API authorization** defends against API abuse and unauthorized access

#### 3. Different Rotation Policies
- **User credentials** (passwords) rotate less frequently
- **API credentials** should rotate more frequently and can be automated
