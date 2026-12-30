# BidarGeneration — Education and commerce platform

[All products](index.html) · [فارسی](fa/bidar-generation.md) · [HTML](bidar-generation.html)

**Courses, products and consultations in one customer journey.**

BidarGeneration is a portfolio example of a custom education and storefront application, not one of the three CyrusAsha commercial products. It illustrates a Persian-only application interface and catalog (with separate bilingual brochures), multiple product types, account and administrative workflows, and a payment-integration architecture. It is a project under acceptance rather than a live, downloadable or production-ready public store.

## Who it is for

Training institutes, educators, digital-content publishers, small storefront operators, and service providers evaluating a tailored education/commerce solution.

## Capabilities

### Unified product catalog

Organize categories, courses with lessons, downloadable products, physical products and consultation offerings. Manage product properties, descriptions and presentation from appropriate administrative roles.

### Customer account and purchase journey

Account registration, authentication, password workflows, cart and orders, coupon/discount logic, wallet and invoice management. Exact production payment and notification acceptance remain separate steps.

### Learning and digital delivery

Present courses and episodes and configure authorized access or download rules for digital products. Distinguish a customer-visible product from operational publishing readiness.

### Consultation workflows

Consultant schedules, time slots and appointment booking, including in-person/online choices as appropriate. Availability, cancellation and concurrency must be exercised in the final acceptance environment.

### Administration and integration

Role-based administration, content, products, transaction records, and configurable payment/SMS/email/file storage adapters. Synthetic sandbox and mock integration tests do not establish successful production settlement or delivery.

## How it works

Illustrative customer journey (not a screenshot).

1. **Explore:** A visitor browses a course, digital item or consultation.
2. **Select:** Review the product or appointment details and add to a basket where applicable.
3. **Order:** Sign in and confirm the synthetic order; apply eligible discounts.
4. **Checkout:** Use an isolated test gateway or mock, never a real payment in the pilot.
5. **Fulfill:** Review the mock order, learning access or booking. Administrator checks status.

![Conceptual customer journey, not a screenshot or live store.](assets/bidar-workflow.png)

*Conceptual customer journey, not a screenshot or live store.*

## Example workflows

- A course customer selects a sample course, signs in, and follows an isolated order flow.
- A digital product demonstration shows the intended authorized download journey; no real licensed customer file is used.
- A consultation booking illustrates availability and account management; actual booking/payment launch requires formal acceptance.

## Availability and acceptance

> Custom portfolio project in controlled acceptance. Synthetic route, database, cancellation and storage-adapter tests exist. Fresh normal-browser TLS acceptance, clean rebuild and current artifacts, full end-to-end storefront review, real gateways/notifications and production deployment are not demonstrated here. Do not describe it as publicly live or ready for payment.

## Administrator and deployment guide

Select supported app hosting, database and trusted HTTPS; establish test/prod separation and a role matrix. Verify account security, storage access and backup, checkout idempotency/cancellation, provider settlement, messaging consent and booking concurrency before go-live. Test local/remote storage and migrate files using approved procedures.

## Why this matters

Combine education, commerce and consultations in one tailored experience; retain control through a unified admin and distinct customer flows.

## Discuss a controlled demonstration

Visit the official website to discuss a pilot and your language, workflow, deployment and acceptance criteria.

[Official website](https://hamzeh-asadi.runasp.net/cyrusasha)

Print or save as PDF from your browser. Pages are designed for A4 and mobile.
