<div align="center">

# NexLaunch

**A modern, responsive SaaS landing page template built with Next.js, Chakra UI, Tailwind CSS, and Framer Motion.**

![Next.js](https://img.shields.io/badge/Next.js-13-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?style=flat-square&logo=typescript)
![Chakra UI](https://img.shields.io/badge/Chakra%20UI-2.8-319795?style=flat-square&logo=chakra-ui)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.3-06B6D4?style=flat-square&logo=tailwindcss)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-10-FF0055?style=flat-square&logo=framer)

[Live Demo](https://akajdidm.vercel.app/) · [Portfolio](https://akajdidm.vercel.app/) · [LinkedIn](https://linkedin.com/in/mostafa-akajdid)

</div>

---

## Overview

NexLaunch is a production-ready SaaS landing page template featuring a clean, modern design with smooth animations. It includes all the essential sections a SaaS product needs to convert visitors into customers.

## Sections

| Section | Description |
|---------|-------------|
| **Header** | Responsive navigation bar with mobile menu |
| **Hero** | Eye-catching hero section with call-to-action |
| **Features** | Product features showcase with icons |
| **Clients** | Client/partner logos carousel |
| **Pricing** | Pricing tiers comparison table |
| **Reviews** | Customer testimonials carousel |
| **FAQ** | Frequently asked questions accordion |
| **Download** | Call-to-action download section |
| **Newsletter** | Email subscription form |
| **Footer** | Site footer with links and socials |

## Tech Stack

- **Framework:** Next.js 13 (App Router)
- **Language:** TypeScript
- **UI Library:** Chakra UI
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Carousel:** Splide.js with auto-scroll
- **Image Optimization:** Sharp

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
git clone https://github.com/akajdid-mostafa/nexlaunch.git
cd nexlaunch
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
npm start
```

## Project Structure

```
nexlaunch/
├── app/                  # Next.js App Router pages
├── components/           # Reusable UI components
│   ├── Header/
│   ├── Footer/
│   ├── Logo/
│   ├── Icon/
│   ├── Layout/
│   ├── Socials/
│   ├── Switch/
│   └── ToggleTheme/
├── templates/            # Page templates
│   └── HomePage/
│       ├── Hero/
│       ├── Features/
│       ├── Clients/
│       ├── Pricing/
│       ├── Reviews/
│       ├── Faq/
│       ├── Download/
│       └── Newsletter/
├── mocks/                # Mock data for sections
├── public/               # Static assets
└── tailwind.config.js    # Tailwind configuration
```

## Customization

All section content is driven by mock data files in the `mocks/` directory. Edit these files to customize:

- `features.tsx` — Feature descriptions and icons
- `pricing.tsx` — Pricing tiers and plans
- `reviews.tsx` — Customer testimonials
- `faqs.tsx` — FAQ entries
- `clients.tsx` — Client/partner logos

## License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built by [Mostafa Akajdid](https://github.com/akajdid-mostafa)** · [Portfolio](https://akajdidm.vercel.app/) · [LinkedIn](https://linkedin.com/in/mostafa-akajdid)

</div>
