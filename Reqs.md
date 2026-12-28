# Chahak Atelier — V1 Technical Architecture & Requirements

**Project:** Chahak Atelier  
**Release:** V1 — Product Portfolio & Interactive Catalogue  
**Document Type:** Technical Architecture and Software Requirements Specification  
**Status:** Approved Architecture — Pending Implementation  
**Primary Backend:** Python / FastAPI  
**Primary Frontend:** Astro / TypeScript  
**Deployment Target:** Free-tier infrastructure  
**Future Release:** V2 — 3D Product Modeller Integration

---

# 1. Project Overview

## 1.1 Project Objective

Develop a premium, responsive, mobile-first website for Chahak Atelier.

The website will primarily function as a digital product portfolio and interactive catalogue where visitors can:

- Discover Chahak Atelier and its products.
- Browse product categories.
- View individual product details and photographs.
- Explore product specifications and descriptions.
- Contact the business.
- Submit product-specific inquiries directly through the website.
- Receive a clear confirmation when an inquiry email has been successfully delivered to the email provider.

The website must provide an attractive, professional and reliable experience across mobile, tablet and desktop devices.

## 1.2 Release Scope

### Included in V1

1. Public-facing website.
2. Responsive homepage.
3. Product catalogue.
4. Product category presentation.
5. Individual product detail pages.
6. Product image galleries.
7. Contact information.
8. Inquiry submission form.
9. Backend inquiry processing.
10. Transactional email integration.
11. SEO implementation.
12. Performance optimization.
13. Security and spam protection.
14. Error handling and monitoring.
15. Deployment and documentation.

### Explicitly excluded from V1

- E-commerce checkout.
- Online payments.
- Customer registration and login.
- CRM.
- ERP.
- Inventory management.
- Order management.
- Customer dashboards.
- Administrative dashboard.
- 3D product viewer.
- Native Android or iOS applications.
- Complex analytics infrastructure.

These features must not be introduced without a separate scope discussion.

---

# 2. Technology Stack

## 2.1 Frontend

| Technology | Purpose |
|---|---|
| Astro | Primary frontend framework |
| TypeScript | Type-safe frontend development |
| JavaScript | Browser interactions |
| HTML5 | Semantic markup |
| Sass / SCSS | Styling |
| PostCSS | CSS processing |
| Autoprefixer | Browser compatibility |
| Vite | Development server and bundler |
| Sharp | Image processing and optimization |
| Astro Content Collections | Structured product content |
| Astro Sitemap | XML sitemap generation |

### Frontend architecture

- Astro will handle page generation and rendering.
- TypeScript will be used wherever application logic benefits from type safety.
- Native JavaScript will handle lightweight interactions.
- React will only be considered if a genuinely complex interactive component requires it.
- No unnecessary client-side JavaScript.
- No Tailwind CSS.
- No Webpack.

### Styling architecture

Use SCSS with a modular structure.

- Global styles for resets, typography and design tokens.
- Component-specific styles.
- Shared mixins and variables.
- Responsive breakpoints.
- CSS custom properties.
- Consistent spacing and typography scales.

### Proposed frontend structure

    frontend/
    ├── public/
    │   ├── favicon/
    │   ├── images/
    │   └── robots.txt
    │
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   │   ├── common/
    │   │   ├── layout/
    │   │   ├── navigation/
    │   │   ├── products/
    │   │   └── forms/
    │   │
    │   ├── content/
    │   │   └── products/
    │   │
    │   ├── layouts/
    │   ├── pages/
    │   ├── scripts/
    │   ├── styles/
    │   │   ├── abstracts/
    │   │   ├── base/
    │   │   ├── components/
    │   │   ├── layout/
    │   │   └── utilities/
    │   │
    │   └── config/
    │
    ├── astro.config.mjs
    ├── postcss.config.mjs
    ├── package.json
    └── tsconfig.json

---

## 2.2 Backend

| Technology | Purpose |
|---|---|
| Python 3.12 | Backend runtime |
| FastAPI | API framework |
| Uvicorn | ASGI server |
| Pydantic v2 | Validation and settings |
| HTTPX | Asynchronous HTTP requests |
| Email validation | Email address validation |
| Pytest | Automated testing |
| Ruff | Linting and formatting |

### Backend architecture

Use a modular monolith.

The backend must maintain clear separation between:

- API endpoints.
- Request and response schemas.
- Business logic.
- Email delivery.
- Security and validation.
- Configuration.
- Middleware.
- Application lifecycle.
- Logging and exception handling.

### Proposed backend structure

    backend/
    ├── app/
    │   ├── main.py
    │   │
    │   ├── api/
    │   │   └── v1/
    │   │       ├── router.py
    │   │       └── endpoints/
    │   │           ├── inquiries.py
    │   │           └── health.py
    │   │
    │   ├── core/
    │   │   ├── config.py
    │   │   ├── lifespan.py
    │   │   ├── logging.py
    │   │   ├── security.py
    │   │   └── exceptions.py
    │   │
    │   ├── schemas/
    │   ├── services/
    │   │   └── email_service.py
    │   │
    │   ├── middleware/
    │   └── utils/
    │
    ├── tests/
    ├── requirements/
    ├── Dockerfile
    ├── .env.example
    └── README.md

---

## 2.3 API Architecture

**Selected architecture: REST API.**

SOAP will not be used.

The API will use JSON request and response bodies and versioned routes.

Base path:

    /api/v1/

Initial endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/v1/inquiries | Submit a product inquiry |
| GET | /health/live | Process liveness |
| GET | /health/ready | Service readiness |

The product catalogue will initially be delivered through Astro Content Collections rather than a database-backed API.

### Inquiry request

    {
      "name": "Customer Name",
      "email": "customer@example.com",
      "phone": "+91XXXXXXXXXX",
      "product_id": "actual-product-id",
      "message": "I would like more information about this product.",
      "captcha_token": "verification-token"
    }

Fields must be validated on the backend.

The product identifier must correspond to a real product in the catalogue. Product names and other business information must not be trusted from arbitrary client input.

---

# 3. Product Catalogue and Content Management

## 3.1 Data Strategy

V1 will not use a database.

Product information will be maintained through Astro Content Collections using structured files.

Each product record should support:

- Unique identifier.
- Product name.
- URL slug.
- Category.
- Short description.
- Detailed description.
- Actual product photographs.
- Product specifications.
- Material information, when verified.
- Dimensions, when verified.
- Availability information, only when verified.
- SEO title.
- SEO description.
- Publication status.

Optional information must be omitted when unavailable.

### Important data integrity requirements

- No invented products.
- No fabricated prices.
- No fake inventory.
- No fabricated dimensions.
- No fake customer testimonials.
- No fake reviews or ratings.
- No fabricated company statistics.
- No misleading availability claims.
- No placeholder products published as actual products.

If actual product information is unavailable, the website must handle the empty state gracefully.

## 3.2 Image Management

Product photographs are essential to the catalogue.

Requirements:

- Use real product photographs.
- Maintain original high-quality source images.
- Generate optimized WebP or AVIF variants where supported.
- Use responsive image sizes.
- Define image dimensions to prevent layout shifts.
- Implement lazy loading below the fold.
- Prioritize the main hero image.
- Provide meaningful alt text.
- Avoid unnecessary image downloads.
- Use CDN delivery where possible.

Product image filenames should be descriptive and consistent.

---

# 4. Mobile-First Requirements

The majority of the intended audience may access the website through smartphones.

Therefore, mobile experience is a primary design requirement, not a secondary responsive adjustment.

### Requirements

- Mobile-first layouts.
- Responsive navigation.
- Touch-friendly controls.
- Readable typography.
- Optimized product galleries.
- Responsive product cards.
- Proper image sizing.
- Fast initial rendering.
- Minimal JavaScript.
- Accessible forms.
- Clear inquiry confirmation.
- No horizontal overflow.
- No hover-only functionality.
- Proper keyboard navigation.

Test at representative viewport widths:

- 320px.
- 375px.
- 390px.
- 430px.
- 768px.
- 1024px.
- 1440px.

No separate React Native or Flutter application is required.

A Progressive Web App may be considered later, but is not a V1 requirement.

---

# 5. Inquiry and Email System

## 5.1 Email Provider

Selected provider: Brevo transactional email API.

SendGrid is not selected for the initial free-only deployment.

Twilio SMS and WhatsApp integration are deferred.

## 5.2 Inquiry Workflow

1. Visitor opens a product page.
2. Visitor selects the inquiry option.
3. Inquiry form opens with the actual product identifier.
4. Visitor enters contact details and message.
5. Frontend validates required fields.
6. Backend receives the request.
7. Backend validates the request independently.
8. Backend verifies bot-protection token.
9. Backend applies rate limiting.
10. Backend constructs an email using trusted product data.
11. Backend submits the email through Brevo.
12. Backend returns a success response only after successful provider acceptance.
13. Frontend displays the appropriate result.

### Inquiry email requirements

The business email should receive:

- Customer name.
- Customer email.
- Customer phone, if supplied.
- Product name.
- Product identifier.
- Customer message.
- Submission timestamp.

The customer's email address should be configured as Reply-To, not as the authenticated sender.

### Delivery reliability

Provider acceptance does not guarantee final inbox delivery.

The system must distinguish between:

- Request received.
- Email accepted by provider.
- Email delivery failure.
- Email delivery status, when provider events are available.

Do not claim that an email was delivered merely because the API request was accepted.

### Error handling

- Clear success message.
- Clear failure message.
- No fake success state.
- Prevent accidental duplicate submissions.
- Allow safe retries.
- Never expose provider API credentials.
- Do not display internal error details to visitors.

V1 does not have persistent inquiry storage or a durable message queue. If the provider is unavailable, the visitor must receive a failure response and be offered the business's direct contact details.

---

# 6. Security Requirements

Security must be implemented from the beginning.

## 6.1 Application Security

- Validate all incoming requests.
- Enforce request size limits.
- Use secure configuration management.
- Never commit API keys or secrets.
- Restrict CORS to the actual frontend origins.
- Use HTTPS in production.
- Apply appropriate security headers.
- Avoid leaking internal stack traces.
- Prevent injection vulnerabilities.
- Keep dependencies updated.
- Use safe error handling.

## 6.2 Inquiry Protection

- Cloudflare Turnstile verification.
- Server-side CAPTCHA verification.
- Rate limiting.
- Honeypot field.
- Input length restrictions.
- Email format validation.
- Duplicate-submission protection.
- Abuse monitoring.

## 6.3 Secret Management

Environment variables:

    APP_ENV
    API_PREFIX
    FRONTEND_ORIGIN
    BREVO_API_KEY
    BUSINESS_EMAIL
    EMAIL_SENDER
    TURNSTILE_SECRET_KEY
    TURNSTILE_SITE_KEY

Only public configuration belongs in frontend environment variables.

Private keys must remain on the backend.

---

# 7. Performance, Caching and Resource Management

Performance must be considered throughout implementation.

## 7.1 Frontend Performance

- Prefer static generation for catalogue pages.
- Minimize JavaScript shipped to browsers.
- Optimize images.
- Use CDN caching.
- Use responsive image formats.
- Avoid unnecessary dependencies.
- Lazy-load non-critical images.
- Preload only genuinely critical assets.
- Minimize layout shifts.
- Avoid excessive animation.
- Use reduced-motion preferences.

## 7.2 Caching

V1 will primarily use static hosting and CDN caching.

| Layer | Strategy |
|---|---|
| Static pages | Build-time generation |
| Static assets | Versioned CDN caching |
| Product photographs | Long-lived immutable caching when filenames are versioned |
| HTML | Appropriate revalidation policy |
| Inquiry API | No shared response caching |
| Browser | HTTP cache headers and ETags where applicable |

Redis is not required.

Redis may be introduced if future requirements justify shared caching or distributed rate limiting.

## 7.3 Garbage Collection and Memory Management

Python's default garbage collection and reference counting must remain enabled.

Requirements:

- Avoid unnecessary manual garbage collection.
- Avoid global mutable request state.
- Close HTTP clients and other resources properly.
- Use application lifecycle management.
- Avoid loading large files entirely into memory.
- Apply upload and request size limits.
- Avoid unbounded in-memory collections.
- Monitor memory usage.
- Investigate memory leaks.

Manual `gc.collect()` calls must only be introduced if profiling demonstrates a real requirement.

## 7.4 Concurrency and Multithreading

FastAPI's asynchronous execution model will be used appropriately.

Requirements:

- Async endpoints for asynchronous operations.
- Async HTTP client for Brevo integration.
- Properly managed connection lifetimes.
- Controlled threadpool use for blocking operations.
- Avoid blocking the event loop.
- Avoid spawning uncontrolled threads.
- Use separate processes for future CPU-heavy operations.
- Select production worker counts according to actual resource limits.

The inquiry API must remain lightweight.

---

# 8. SEO Requirements

SEO is a core requirement.

## 8.1 Technical SEO

- Server-rendered or statically generated HTML.
- Unique page titles.
- Unique meta descriptions.
- Canonical URLs.
- XML sitemap.
- Robots.txt.
- Clean URL structure.
- Semantic HTML.
- Proper heading hierarchy.
- Descriptive image alt text.
- Open Graph metadata.
- Social sharing metadata.
- Mobile-friendly layouts.
- HTTPS.
- Search engine indexing controls.

## 8.2 Structured Data

Use Schema.org JSON-LD where relevant.

Potential types:

- Organization.
- WebSite.
- Product.
- BreadcrumbList.

Only publish structured data that reflects verified business and product information.

Do not invent:

- Aggregate ratings.
- Reviews.
- Product prices.
- Stock availability.
- Business opening hours.
- Address details.

## 8.3 Search Performance

- Google Search Console setup.
- Sitemap submission.
- Indexing verification.
- Broken-link checks.
- Canonical URL checks.
- Search appearance monitoring.

---

# 9. Accessibility and User Experience

Target WCAG 2.2 AA where reasonably applicable.

Requirements:

- Semantic HTML.
- Keyboard accessibility.
- Visible focus states.
- Accessible labels.
- Sufficient contrast.
- Form error descriptions.
- Appropriate ARIA usage.
- Alternative text for meaningful images.
- Accessible navigation.
- Reduced-motion support.
- Screen-reader-compatible feedback.

The design must remain visually consistent while accommodating different screen sizes and accessibility needs.

---

# 10. Design System

Use the established Chahak Atelier colour palette.

| Purpose | Colour |
|---|---|
| Primary background | #F5EFC6 |
| Primary emphasis | #4D0E12 |
| Secondary accent | #A5BCD6 |
| Earthy secondary | #4A2E27 |
| Main typography | #231815 |

The design system should define:

- Colour tokens.
- Typography.
- Spacing.
- Grid and layout rules.
- Responsive breakpoints.
- Border radius.
- Shadows.
- Button styles.
- Form styles.
- Animation rules.

Avoid inconsistent styling and arbitrary values across components.

---

# 11. Hosting and Deployment

## 11.1 Initial Hosting

| Component | Provider |
|---|---|
| Frontend | Cloudflare Pages |
| Backend | Render Free |
| Transactional email | Brevo Free |
| Source control | GitHub |
| CI | GitHub Actions |
| Domain | Separately purchased domain, if required |
| Static asset delivery | Cloudflare CDN |

### Hosting limitations

The initial deployment targets free tiers.

However:

- Render Free services can sleep after inactivity.
- Cold starts can delay inquiry submission.
- Free-tier availability and resource quotas can change.
- Email sending limits apply.
- Free hosting does not imply free custom-domain registration.
- Production reliability must be evaluated separately from development convenience.

If uninterrupted inquiry availability becomes essential, an always-on backend may require paid hosting.

No paid infrastructure or billing should be introduced without explicit approval.

## 11.2 Docker

Docker will be used for reproducible backend packaging and local environment consistency.

Kubernetes is not required.

## 11.3 GitHub

Use Git and GitHub for:

- Version control.
- Branch management.
- Change tracking.
- Pull requests where applicable.
- Project documentation.
- CI integration.

## 11.4 GitHub Actions

Initial CI pipeline:

1. Install frontend dependencies.
2. Run TypeScript checks.
3. Build Astro.
4. Install backend dependencies.
5. Run Ruff.
6. Run Pytest.
7. Verify Docker build.
8. Report failures.

Deployment should only proceed when required checks pass.

---

# 12. Monitoring and Reliability

Initial requirements:

- Structured backend logs.
- Request error logging.
- Email provider error logging.
- Health endpoints.
- Deployment logs.
- Basic uptime monitoring.
- Dependency monitoring.
- Clear operational error messages.

Endpoints:

    GET /health/live
    GET /health/ready

Liveness checks whether the process is running.

Readiness checks whether the application can serve requests and its required services are available.

Never expose secrets, customer information or internal stack traces in public responses.

---

# 13. Testing Requirements

## 13.1 Backend

- Endpoint tests.
- Schema validation tests.
- Invalid email tests.
- Invalid product identifier tests.
- Email provider failure tests.
- Rate-limit tests.
- CAPTCHA verification tests.
- Configuration tests.
- Health endpoint tests.

Use mocked external email calls during automated tests.

No real customer email should be sent from ordinary test runs.

## 13.2 Frontend

- Page rendering.
- Navigation.
- Product catalogue rendering.
- Product detail pages.
- Responsive layouts.
- Inquiry form validation.
- Success and failure states.
- Accessibility checks.
- Broken image checks.
- SEO metadata checks.

## 13.3 End-to-End Testing

Use Playwright for important browser workflows.

Test both desktop and mobile viewports.

## 13.4 Performance Testing

Measure:

- Largest Contentful Paint (LCP).
- Interaction to Next Paint (INP).
- Cumulative Layout Shift (CLS).
- Initial page weight.
- Image loading performance.
- API response time.
- Cold-start behaviour.

Target Core Web Vitals:

- LCP: 2.5 seconds or less.
- INP: 200 milliseconds or less.
- CLS: 0.1 or less.

Targets should be evaluated using representative real-world devices and network conditions.

---

# 14. Technologies Explicitly Not Required in V1

| Technology | Decision | Reason |
|---|---|---|
| React Native | Excluded | Responsive website is sufficient |
| Flutter | Excluded | Native app unnecessary |
| Webpack | Excluded | Astro uses Vite |
| SOAP | Excluded | REST is sufficient |
| NestJS | Excluded | FastAPI is the backend |
| TypeORM | Excluded | No TypeScript backend |
| Redis | Deferred | No current shared-cache requirement |
| PostgreSQL | Deferred | No database required initially |
| SQLAlchemy | Deferred | No database ORM required initially |
| Twilio | Deferred | No SMS or WhatsApp requirement |
| SendGrid | Excluded initially | Brevo selected |
| Nginx | Managed | Hosting handles reverse proxy |
| Apache | Excluded | Not required |
| Kubernetes | Excluded | Infrastructure is too small |
| Terraform | Deferred | Infrastructure is initially simple |
| Auth0 | Excluded | No customer accounts |
| Elasticsearch | Excluded | Catalogue search does not justify it |
| Snowflake | Excluded | No analytics warehouse |
| RabbitMQ | Excluded | No asynchronous job queue requirement |

These technologies may be reconsidered if actual requirements change.

---

# 15. V2 Compatibility

The existing 3D product modeller will remain an independent project during V1 development.

V1 must not depend on the modeller.

However, the product content architecture should permit future integration.

Potential V2 product fields:

- 3D asset reference.
- Viewer configuration.
- Product image sequence.
- Model processing status.
- Viewer availability.

These fields should only be introduced when the V2 integration is designed.

V2 functionality may include:

- Interactive 360-degree product viewing.
- 3D product presentation.
- Integration with actual catalogue products.
- Optimized model and image delivery.
- Product-specific viewer configuration.

The integration must not require rewriting the V1 catalogue or replacing its existing product identifiers.

---

# 16. Development Repository

Target location:

    /home/zelcian/Desktop/Code/ChahakAteliers/Final/Website_V1/

Repository structure:

    Website_V1/
    ├── frontend/
    ├── backend/
    ├── infrastructure/
    │   └── docker/
    ├── docs/
    ├── scripts/
    ├── docker-compose.yml
    ├── .gitignore
    └── README.md

The existing 3D_Modeller project must remain untouched.

---

# 17. Implementation Sequence

Development will follow this order:

| Step | Work |
|---|---|
| 01 | Environment verification |
| 02 | Repository initialization |
| 03 | Astro initialization |
| 04 | SCSS and design-system foundation |
| 05 | FastAPI initialization |
| 06 | Backend configuration and lifecycle |
| 07 | API validation and error handling |
| 08 | Shared frontend layouts |
| 09 | Homepage |
| 10 | Product catalogue |
| 11 | Product details and galleries |
| 12 | Contact and inquiry forms |
| 13 | Brevo email integration |
| 14 | Bot protection and rate limiting |
| 15 | SEO |
| 16 | Image and performance optimization |
| 17 | Security verification |
| 18 | Automated testing |
| 19 | Docker and deployment |
| 20 | Production verification |

Implementation will be manual and incremental.

Each module must be understood, implemented, tested and verified before moving to the next dependent module.

---

# 18. V1 Acceptance Criteria

V1 will be considered ready for release when:

- [ ] Website is accessible on desktop and mobile.
- [ ] Homepage renders correctly.
- [ ] Actual products appear in the catalogue.
- [ ] Product detail pages display verified information.
- [ ] Product images load correctly.
- [ ] Navigation works across devices.
- [ ] Contact information is accurate.
- [ ] Inquiry forms validate correctly.
- [ ] Inquiry submissions reach the backend.
- [ ] Valid inquiries are accepted by the email provider.
- [ ] Failed email submissions show an honest failure state.
- [ ] Spam protection is operational.
- [ ] No private credentials are exposed.
- [ ] SEO metadata is implemented.
- [ ] Sitemap and robots.txt are correct.
- [ ] Structured data contains only verified information.
- [ ] Core Web Vitals are tested.
- [ ] Accessibility checks are completed.
- [ ] Automated tests pass.
- [ ] Production HTTPS is enabled.
- [ ] Deployment and recovery procedures are documented.
- [ ] No fabricated business or product data is published.
- [ ] V1 operates independently of the 3D modeller.

---

# 19. Core Development Principles

1. Build for actual business requirements, not unnecessary complexity.
2. Prioritize mobile users.
3. Keep the website fast and SEO-friendly.
4. Use real business and product information only.
5. Keep frontend and backend responsibilities separate.
6. Protect all private credentials.
7. Handle errors honestly.
8. Avoid unnecessary dependencies.
9. Keep infrastructure within the approved free-tier budget.
10. Maintain compatibility with the future 3D modeller.
11. Prefer maintainable code over premature optimization.
12. Do not introduce new scope without discussion.
13. Verify functionality instead of assuming it works.
14. Keep the first release complete within its agreed scope rather than delivering it in partial public phases.

---

**Document status:** Architecture approved for implementation.

**Next milestone:** Environment verification and repository initialization.

**V1 objective:** Deliver a complete, mobile-first, SEO-friendly Chahak Atelier product portfolio with a functional inquiry email system.

**V2 objective:** Integrate the independently developed 3D product modeller without disrupting V1.
