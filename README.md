# NordWege Careers

Multilingual recruitment website built with Next.js App Router, TypeScript and Tailwind CSS. The site is designed as a serious, conversion-focused landing platform for candidates from Central Asia and other post-Soviet countries looking for jobs in Germany, especially around Waren (Mueritz) and Mecklenburg-Vorpommern.

## Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- Reusable typed data modules
- Client-side placeholder forms ready for later API integration

## Internal design system

The project now includes a small internal design system so page sections stay visually consistent.

- Design tokens: [lib/design-system.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/lib/design-system.ts)
- Global CSS tokens and utilities: [app/globals.css](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/app/globals.css)
- Buttons: [components/ui/button.tsx](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/components/ui/button.tsx)
- Badges: [components/ui/badge.tsx](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/components/ui/badge.tsx)
- Cards: [components/ui/card.tsx](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/components/ui/card.tsx)
- Form fields: [components/ui/form-field.tsx](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/components/ui/form-field.tsx)

Design system scope:

- Color tokens
- Spacing scale
- Radius system
- Shadow system
- Container widths
- Typography scale
- Button variants
- Badge styles
- Card variants
- Form styles

## Install

```bash
npm install
```

## Run locally

```bash
npm run dev
```

Open `http://localhost:3000`.

## Production build

```bash
npm run build
npm run start
```

## Where to edit content

- Jobs and vacancy data: [data/vacancies.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/vacancies.ts)
- Sector cards: [data/sectors.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/sectors.ts)
- Testimonials: [data/testimonials.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/testimonials.ts)
- FAQ: [data/faq.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/faq.ts)
- Translations:
  - [data/de.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/de.ts)
  - [data/ru.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/ru.ts)
  - [data/en.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/data/en.ts)

## Where to replace images and contacts

- Hero and supporting stock image URLs: [lib/content.ts](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/lib/content.ts)
- Contact details and legal placeholder text: translation files in `data/*.ts`
- Contact form structure: [components/lead-form.tsx](/C:/Users/gitar/OneDrive/Documents/Recruitment%20Bussines/components/lead-form.tsx)

## Project notes

- Default locale is German at `/de`
- Russian and English versions are available at `/ru` and `/en`
- New languages can be added by extending the `Locale` type and adding another translation dictionary
- Forms are placeholder-only right now and do not send data to a backend
- Legal pages contain demo text and must be replaced before launch
