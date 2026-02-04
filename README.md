# HAN

A Next.js application with Vercel Speed Insights integration.

## Features

- ⚡ Next.js 14 with App Router
- 📊 Vercel Speed Insights integrated
- 🎨 TypeScript support
- 🔧 ESLint configuration

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun

### Installation

Install the dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### Development

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build

Build the application for production:

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

### Start Production Server

Start the production server:

```bash
npm start
# or
yarn start
# or
pnpm start
# or
bun start
```

## Vercel Speed Insights

This project includes Vercel Speed Insights integration. The `<SpeedInsights />` component is added to the root layout (`app/layout.tsx`).

### How it works

Speed Insights automatically tracks:
- Core Web Vitals (LCP, FID, CLS)
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)

### Viewing Speed Insights Data

After deploying to Vercel:

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Speed Insights** tab
4. Enable Speed Insights if not already enabled

The `/_vercel/speed-insights/script.js` script will be automatically injected when deployed to Vercel.

## Deploy on Vercel

Deploy this app to Vercel:

```bash
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments on push.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Speed Insights Package](https://vercel.com/docs/speed-insights/package)
