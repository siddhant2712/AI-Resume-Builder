# 🤖 AI Resume Builder

Elevate your career with our state-of-the-art **AI Resume Builder**. This full-stack SaaS application enables you to create professional, high-impact resumes in minutes using the power of AI.

![AI Resume Builder Banner](https://github.com/user-attachments/assets/f3eaef96-9674-4201-afeb-4deb3500ab6d)

## ✨ Features

- **🧠 AI-Powered Content**: Auto-fill and optimize your resume using ChatGPT API.
- **📝 Multi-Step Form**: Seamless user experience with React Hook Form.
- **🖱️ Drag-and-Drop**: Organize your resume sections easily with `dnd-kit`.
- **💳 Subscription Tiers**: Integrated Stripe for Pro and Pro Plus tiers.
- **📱 Fully Responsive**: Optimized for all devices using Tailwind CSS and shadcn/ui.
- **📄 Export to PDF**: Get your resume ready for applications with `react-to-print`.
- **💾 Auto-Save**: Never lose your progress with our automatic saving hook.
- **📂 File Uploads**: Managed via Vercel Blob for profile pictures and assets.

## 🚀 Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/)
- **Auth**: [Clerk](https://clerk.com/)
- **Database**: [PostgreSQL](https://www.postgresql.org/) with [Prisma ORM](https://www.prisma.io/)
- **AI**: [OpenAI SDK](https://openai.com/)
- **Payments**: [Stripe](https://stripe.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/)

## 📦 Getting Started

### Prerequisites

- Node.js (v20 or higher)
- PostgreSQL Database
- Clerk, OpenAI, Stripe, and Vercel Blob accounts

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/siddhant2712/AI-Resume-Builder.git
   cd AI-Resume-Builder
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Copy `.env.example` to `.env` and fill in your credentials.
   ```bash
   cp .env.example .env
   ```

4. **Database Setup**:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Run the development server**:
   ```bash
   npm run dev
   ```

## 🛠️ Environment Variables

Ensure the following variables are set in your `.env` file:

```text
# Database
POSTGRES_URL=
POSTGRES_PRISMA_URL=
POSTGRES_URL_NO_SSL=
POSTGRES_URL_NON_POOLING=
POSTGRES_USER=
POSTGRES_HOST=
POSTGRES_PASSWORD=
POSTGRES_DATABASE=

# Auth (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# AI (OpenAI)
OPENAI_API_KEY=

# Storage (Vercel Blob)
BLOB_READ_WRITE_TOKEN=

# Payments (Stripe)
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
NEXT_PUBLIC_STRIPE_PRICE_ID_PRO_MONTHLY=
NEXT_PUBLIC_STRIPE_PRICE_ID_PRO_PLUS_MONTHLY=

# App
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

## 🛡️ License

This project is licensed under the MIT License.

---

Built with ❤️ for professional growth.
