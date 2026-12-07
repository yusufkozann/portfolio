# Yusuf Kozan — Engineering Portfolio Website

Personal engineering portfolio built with **React**, **Vite**, **Tailwind CSS**, and **Framer Motion**, hosted on GitHub Pages at [yusufkozann.github.io/portfolio](https://yusufkozann.github.io/portfolio/).

## Local Development

```bash
npm install
npm run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Contact Form Configuration (EmailJS)

Optional Vite environment variables can override the default EmailJS identifiers (create a local `.env` file, excluded from Git):

```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

## Deployment

Published via `gh-pages` from the `main` branch (`npm run deploy`).

## License

Licensed under the [MIT License](LICENSE).
