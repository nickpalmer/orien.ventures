# Orien Ventures

Official website for Orien Ventures LLC - Personal coaching for achieving your goals in weight loss, fitness, and personal empowerment.

## Setup

This site is hosted on GitHub Pages and uses a custom domain (orien.ventures).

### Local Development

Simply open `index.html` in your browser to preview the site locally.

### Deployment

Pushing a tag such as `v1.0.0` publishes the site. See [docs/releasing.md](docs/releasing.md) for setup,
releases and rollback. Until that setup is done, every push to `main` goes live immediately.

## Custom Domain Configuration

1. Create a CNAME file with `orien.ventures`
2. Configure DNS records:
   - Add A records pointing to GitHub Pages IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - Or add a CNAME record pointing to `yourusername.github.io`

## Repository Structure

```
orien.ventures/
├── index.html          # Main landing page
├── checkout/           # Merchant-of-record payment redirect
│   └── index.html      # Forwards ?to=<stripe-url> to Stripe (allowlisted)
├── CNAME              # Custom domain configuration
├── README.md          # This file
├── .gitignore         # Git ignore rules
└── logo/              # Logo assets
    ├── horizontal.jpeg
    └── [additional logo file]
```

## Payment redirect (`/checkout/`)

Orien Ventures LLC is the merchant of record for its subsidiary storefront(s).
`/checkout/` is a branded interstitial that forwards a customer to Stripe so
payment is presented and completed under the Orien Ventures brand:

- The storefront links to `https://orien.ventures/checkout/?to=<stripe-url>`.
- The page **only** forwards to `https://` URLs on `stripe.com` (or a
  `*.stripe.com` subdomain). Any other target shows an error and does not
  redirect — this prevents the endpoint from being abused as an open redirect.
- After payment, Stripe returns the customer to the originating storefront.

## Services

Orien Ventures provides individual coaching in:
- Weight loss and sustainable habit development
- Fitness and wellness programs
- Personal power and empowerment coaching

## License

All rights reserved © 2025 Orien Ventures LLC
