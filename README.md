## Hi, I'm Ziyan

Lead software engineer working in **Ruby on Rails** and **Elixir/Phoenix**, with 13 years building web platforms and the last 9 in payments and fintech. I work remotely from Colombo, Sri Lanka with US and UK teams.

**I'm available for a new role now.** Senior or lead backend / full-stack, remote. → [CV and experience](https://www.jdeen.com/experience) · [LinkedIn](https://www.linkedin.com/in/ziyanjunaideen) · [ziyan@jdeen.com](mailto:ziyan@jdeen.com)

### What I've done

- **[Edge Payments Technologies](https://tryedge.io)** (2022–2026), founding engineer, then lead of the tooling team of 3. Built the payment gateway in Rails, took it through RS2 processor certification, and migrated it to Elixir and Phoenix. Later built merchant onboarding (KYB/KYC with Middesk and Veriff, bank verification with Plaid), 3-D Secure, invoicing and hosted checkout.
- **[GivingFire](https://givingfire.com)** (2017–2022), sole engineer on a Rails donation platform used by about 250 churches and non-profits, processing $100M+ a year across card, ACH and cash.
- Before that: e-commerce and logistics at Textbook Valet, and a fashion marketplace at Orpiva.

### Products I've built

I designed and built these products end to end, from the data model to deployment. Each is a Phoenix LiveView app on PostgreSQL, shipped through GitHub Actions to servers provisioned with Ansible. The code is in private repositories, which is why much of my contribution graph doesn't link to public code.

- **[FindLove](https://www.findlove.lk)**, a dating and matrimony platform for Sri Lanka. I built PostGIS-based discovery, passkey sign-in, one subscription model across Stripe, the App Store and Google Play, and an MCP server for admin tasks.
- **[InMemory](https://www.inmemory.lk)**, an obituary and memorial platform, with family-managed notices, a vendor portal and identity verification.
- **[The Roll](https://www.theroll.lk)**, a directory of Sri Lanka's attorneys, law firms and chambers, searchable by district, practice area and language.

### Platforms for niche businesses

I've also built foundations for specific industries. Each one already covers the public website, back office and customer portal a business in that niche needs, so a tailored, feature-rich app can ship quickly rather than being built from scratch. Every deployment serves a single business and runs on Phoenix LiveView and PostgreSQL.

- **[Chimes](https://www.chimeschms.com)**, for churches: a church website plus giving, attendance, child check-in and a member app. Congregations license and host it themselves, with no monthly subscription.
- **[Estate](https://estate.jdeen.com)**, for real-estate agencies: a listings website, a back office, and a portal where landlords, tenants, buyers and sellers manage shortlists, enquiries, viewings and invoices.
- **Counsel**, for law firms, chambers and solo lawyers: a practice website and administration, designed to sync the practice's profile with The Roll.
- **Vigil**, for funeral homes: a public website, a staff back office and a family portal.

### Open source

Most of my public code is payments tooling: SDKs and store plugins for the Edge gateway.

| | |
| --- | --- |
| [xkpassword](https://github.com/jdeen/xkpassword) | Memorable, hard-to-crack password generator for Ruby. 150k+ downloads on RubyGems. |
| [edge-ruby](https://github.com/ziyan-junaideen/edge-ruby) · [edge-php-sdk](https://github.com/ziyan-junaideen/edge-php-sdk) | API clients for the Edge JSON:API. |
| [solidus_edge](https://github.com/ziyan-junaideen/solidus_edge) · [edge-woocommerce](https://github.com/ziyan-junaideen/edge-woocommerce) · [omnipay-edge](https://github.com/ziyan-junaideen/omnipay-edge) | Store plugins that take card payments through a hosted iframe, so card data never reaches the merchant's server. |
| [ex_quickbooks](https://github.com/ziyan-junaideen/ex_quickbooks) · [ex_disposable](https://github.com/ziyan-junaideen/ex_disposable) | Elixir libraries for QuickBooks and disposable-email detection. |
| [jdeen-cli](https://github.com/ziyan-junaideen/jdeen-cli) | Go command-line client for my site's JSON:API. |

### Stack

- **Languages:** Ruby, Elixir, JavaScript/TypeScript; learning Rust
- **Frameworks:** Ruby on Rails, Phoenix LiveView, Stimulus
- **Payments:** gateways, card processing, ACH, 3-D Secure, ISO 8583, PCI DSS, Stripe
- **Data and delivery:** PostgreSQL, PostGIS, Redis, Sidekiq, Oban, GitHub Actions, Ansible, AWS

I write about what I build at [jdeen.com](https://www.jdeen.com).
