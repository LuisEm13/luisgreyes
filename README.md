# Luis G. Reyes — Executive IT Portfolio

Responsive React portfolio built with Vite, Tailwind CSS, Framer Motion, Lucide React and React Router.

## Run locally

```sh
npm install
npm run dev
```

## Build and deploy

```sh
npm run build
npm run preview
```

The `vercel.json` rewrite supports client-side routes such as `/projects/oracle-sap` on Vercel. Deploy the repository as a Vite application. The generated site is in `dist/`.

## Contact form

The form validates required fields in the browser and displays sending, success and error states. Sending is disabled until EmailJS credentials are configured. Copy `.env.example` to `.env.local`, then set `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID` and `VITE_EMAILJS_PUBLIC_KEY`. Configure an EmailJS template using `from_name`, `reply_to`, `subject` and `message`. These are public client-side credentials; use EmailJS's own abuse controls.

## Content and assets

- Update career, expertise, project and education data in `src/main.jsx`.
- Replace `public/portrait.jpg` with an approved portrait, keeping the same filename or changing the image path in `src/main.jsx`.
- Update the professional email and LinkedIn URL in `src/data/content.js`.
- The Experience section lists the latest role by its documented start date. Confirm current employment before publishing an ongoing date range.
- The downloadable `public/luis-g-reyes-resume.pdf` preserves the six-page layout of the supplied resume. Private header details and phone numbers were removed, and the latest role shows its documented start date.
- Keep the original resume and portrait source outside `public/`. Review replacements for personal identifiers before updating the downloadable copy.

## Accessibility and customization

The site includes keyboard-visible focus, semantic sections, labeled form fields, reduced-motion support, responsive navigation and a persisted theme preference. Colors and layout are defined in `src/style.css`; typography uses Manrope and DM Sans.
