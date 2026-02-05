# 🛡️ Feedback Sentinel

> **Never read another troll comment again. Just get the insights.**

An open-source feedback API that filters toxic comments, blocks spam, and uses AI to aggregate user sentiment—so you can focus on building, not moderating.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

---

## 🎯 The Problem

You built a feedback form. Now you're drowning in:
- 💩 Spam: "pee poop," "nice app bro," gibberish
- 😡 Toxicity: Abusive rants that ruin your day
- 🌊 Noise: 200 comments, 3 actionable insights buried inside

**So you disabled the form.** Now you have no user feedback at all.

---

## ✨ The Solution

Feedback Sentinel is a **headless API** that sits between your users and your inbox:

```
User submits feedback → Your app → Feedback Sentinel API → Clean, aggregated insights
```

### What it does:
1. **Blocks the garbage** (Layer 1: Regex filters, rate limiting, IP blocking)
2. **Understands the rest** (Layer 2: AI-powered sentiment analysis via Gemini)
3. **Aggregates patterns** (Dashboard shows: "80% of users want dark mode")

### What you get:
- ✅ Sanitized summaries instead of raw toxicity
- ✅ Sentiment trends over time
- ✅ Tag-based clustering ("login bugs," "feature requests")
- ✅ Webhooks for critical issues (optional)

---

## 🚀 Quick Start

### Option 1: Docker (Recommended)

```bash
git clone https://github.com/yourusername/feedback-sentinel.git
cd feedback-sentinel
cp .env.example .env

# Add your Gemini API key to .env
# Get one free at: https://ai.google.dev/

docker-compose up -d
```

Your API is now running at `http://localhost:3000` 🎉

### Option 2: Manual Setup

```bash
npm install
npm run setup  # Creates MongoDB instance, runs migrations
npm run dev
```

---

## 📡 Usage

### Send feedback to the API:

```javascript
// In your React/Vue/React Native app
const submitFeedback = async (text) => {
  await fetch('http://localhost:3000/api/feedback', {
    method: 'POST',
    headers: { 
      'Content-Type': 'application/json',
      'X-API-Key': 'your_project_api_key' 
    },
    body: JSON.stringify({
      text: text,
      userId: 'optional_user_id',
      metadata: { page: 'checkout', version: '2.1.0' }
    })
  });
};
```

### What happens behind the scenes:

**Input:**
```
"Ur app sucks fix the login stupid idiot"
```

**Layer 1 Filter:** Detects profanity, strips it
**Layer 2 AI Analysis:** Extracts intent

**Output (saved to your dashboard):**
```json
{
  "summary": "User reported issue with login flow",
  "sentiment": "negative",
  "tags": ["bug", "authentication", "ux"],
  "priority": "medium",
  "originalHidden": true
}
```

You **never see** the toxic language. Just the actionable insight.

---

## 🎨 Dashboard Preview

```
╔══════════════════════════════════════════════════════════╗
║  Feedback Overview (Last 30 Days)                        ║
╠══════════════════════════════════════════════════════════╣
║  📊 Sentiment Distribution                               ║
║     😊 Positive:  45%  ████████████                      ║
║     😐 Neutral:   30%  ████████                          ║
║     😠 Negative:  25%  ██████                            ║
║                                                          ║
║  🏷️  Top Issues                                          ║
║     1. Login Flow (23 mentions) ⚠️                       ║
║     2. Dark Mode Request (18 mentions)                   ║
║     3. Mobile Performance (12 mentions)                  ║
║                                                          ║
║  🚨 Critical Alerts                                      ║
║     • Payment processing bug (reported 3x in 24h)        ║
╚══════════════════════════════════════════════════════════╝
```

Access at: `http://localhost:3000/dashboard`

---

## 🔧 Configuration

### `.env` file:

```bash
# Required
GEMINI_API_KEY=your_gemini_api_key_here
MONGODB_URI=mongodb://localhost:27017/feedback-sentinel

# Optional
NODE_ENV=production
PORT=3000
RATE_LIMIT_PER_HOUR=100
ENABLE_WEBHOOKS=true
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

### Advanced: Custom Filtering Rules

Edit `config/filters.js`:

```javascript
module.exports = {
  // Regex patterns for Layer 1 blocking
  spamPatterns: [
    /pee\s*poop/i,
    /(.)\1{10,}/,  // Repeated characters
    /buy\s*(viagra|cialis)/i
  ],
  
  // Words to strip (but not block entirely)
  profanityList: ['fuck', 'shit', 'ass'],
  
  // Auto-escalate to webhook if these appear
  criticalKeywords: ['payment failed', 'data loss', 'security']
};
```

---

## 🏗️ Architecture

```
┌─────────────────┐
│   User's App    │
│  (React/Native) │
└────────┬────────┘
         │ POST /api/feedback
         ▼
┌─────────────────────────────────────────┐
│         FEEDBACK SENTINEL API            │
├─────────────────────────────────────────┤
│  Layer 1: "Dumb" Filter                 │
│   • Rate Limiter (100/hour per IP)      │
│   • Regex Spam Blocker                  │
│   • Length Validation                   │
│          ▼                               │
│  Layer 2: AI Analysis (Gemini)          │
│   • Sentiment Classification            │
│   • Topic Extraction                    │
│   • Summary Generation                  │
│          ▼                               │
│  Storage: MongoDB                        │
│   • Raw text (encrypted)                │
│   • Processed analysis                  │
│          ▼                               │
│  Webhooks (Optional)                    │
│   • Discord/Slack notifications         │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│    Dashboard    │
│  (React + D3)   │
└─────────────────┘
```

---

## 🛠️ Tech Stack

- **Backend:** Node.js + Express
- **Database:** MongoDB
- **AI Engine:** Google Gemini (via `@google/generative-ai`)
- **Frontend:** React + TailwindCSS
- **Deployment:** Docker / Vercel / Railway

---

## 💰 Cost Breakdown

### Self-Hosted (BYO API Key):
- **Gemini API:** 14,000 free calls/month ([Tier 1 free tier](https://ai.google.dev/pricing))
- **MongoDB:** Free on MongoDB Atlas (512MB)
- **Hosting:** $0-5/month (Railway free tier / your own VPS)

**Total:** Effectively **free** for small projects (<500 feedback/day)

### Managed Hosting (Coming Soon™):
We'll handle everything for you:
- 🟢 **Starter:** $12/mo (1k feedback/month)
- 🔵 **Pro:** $39/mo (10k feedback/month + webhooks)

---

## 📚 Examples

### Integrate with Next.js:

```typescript
// app/api/feedback/route.ts
export async function POST(request: Request) {
  const { text } = await request.json();
  
  await fetch('http://your-sentinel-instance/api/feedback', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-API-Key': process.env.SENTINEL_API_KEY
    },
    body: JSON.stringify({ text })
  });
  
  return Response.json({ success: true });
}
```

### React Native:

```javascript
// FeedbackForm.tsx
import { useState } from 'react';

export const FeedbackForm = () => {
  const [text, setText] = useState('');
  
  const submit = async () => {
    await fetch('https://your-sentinel.com/api/feedback', {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json',
        'X-API-Key': 'sk_live_...' 
      },
      body: JSON.stringify({ text })
    });
    
    Alert.alert('Thanks! We read every submission.');
  };
  
  return (
    <View>
      <TextInput value={text} onChangeText={setText} />
      <Button title="Send Feedback" onPress={submit} />
    </View>
  );
};
```

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. 🐛 **Found a bug?** Open an issue
2. 💡 **Have an idea?** Start a discussion
3. 🔧 **Want to code?** Check out [CONTRIBUTING.md](CONTRIBUTING.md)

### Development Setup:

```bash
git clone https://github.com/yourusername/feedback-sentinel.git
cd feedback-sentinel
npm install
npm run dev

# Run tests
npm test

# Lint
npm run lint
```

---

## 🗺️ Roadmap

- [x] Core API with AI filtering
- [x] Basic dashboard
- [ ] Webhook integrations (Discord, Slack, Zapier)
- [ ] Multi-language support (currently English-only)
- [ ] Sentiment trend charts
- [ ] Export to CSV/JSON
- [ ] White-label mode (remove branding)
- [ ] SSO for enterprise (OAuth, SAML)
- [ ] Mobile app (React Native dashboard)

Vote on features: [GitHub Discussions](https://github.com/yourusername/feedback-sentinel/discussions)

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

**TL;DR:** Use it for free, commercially or personally. Just don't sue us if it breaks. 😅

---

## 🙏 Credits

Built by developers who are **tired of reading "pee poop" in their feedback forms.**

Inspired by:
- [Perspective API](https://perspectiveapi.com/) (toxicity detection)
- [Canny](https://canny.io/) (feedback aggregation)
- Every indie dev who's ever shut down their contact form

---

## 💬 Community

- 🐦 Twitter: [@FeedbackSentinel](https://twitter.com/FeedbackSentinel)
- 💬 Discord: [Join our server](https://discord.gg/feedbacksentinel)
- 📧 Email: hello@feedbacksentinel.dev

---

## ⭐ Star History

If this project helps you, please consider giving it a star! It helps others discover it.

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/feedback-sentinel&type=Date)](https://star-history.com/#yourusername/feedback-sentinel&Date)

---

**Made with ❤️ (and a healthy dose of frustration with online trolls)**
