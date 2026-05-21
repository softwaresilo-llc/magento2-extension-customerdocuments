# Magento 2 Extension Customer Documents

This Magento 2 Extension adds a document area to customer accounts. It is built for B2B shops that need to share invoices, contracts, manuals, certificates, delivery notes, or onboarding files with the right customers after login.

The point is simple: documents should not live in scattered emails, shared drives, or manual support replies. They should be attached to the customer relationship in Magento, with access rules and a clear download path.

## What it is used for

- Upload and manage customer documents in the Magento admin panel
- Show assigned documents inside the customer account
- Restrict documents by customer, customer group, visibility, date range, or password
- Organize documents with categories and tags
- Link documents to orders and product pages when that context matters
- Send document notifications and keep download activity traceable
- Support API-based document workflows and CSV import/export processes

## Typical Magento 2 use cases

- B2B account areas with invoices, contracts, certificates, and manuals
- Customer-specific document libraries for distributors, dealers, or project customers
- ERP or back-office flows that push documents into Magento after an order or shipment
- Product pages with technical downloads for logged-in customers
- Support teams that need one place to check which files a customer can access
- Shops that need bulk document downloads instead of sending many files one by one

## Feature overview

Customer Documents handles document storage, assignment, frontend display, download protection, and document linking from inside Magento. A merchant can publish a public manual, assign a contract to one customer, limit a certificate to a customer group, or attach files to order-related views.

For larger document workflows, the extension can also fit into API and import/export based processes. That keeps Magento usable when documents come from ERP, accounting, or another system instead of being uploaded manually.

## Screenshots

### Document management in admin

![Magento 2 Customer Documents admin grid](screenshots/customerdocuments-admin-overview.png)

Admins can manage documents from a dedicated grid with document names, categories, visibility, status, and access-related metadata.

### Document record view

![Magento 2 Customer Documents record view](screenshots/customerdocuments-admin-record-view.png)

Each document can carry its own access settings, category, tags, validity dates, password protection, and assignment rules.

### Customer Documents settings

![Magento 2 Customer Documents configuration](screenshots/customerdocuments-config-section.png)

The configuration area controls frontend availability, storage behavior, allowed file types, sidebar display, ZIP downloads, notifications, and linked document behavior.

### Configuration validation

![Magento 2 Customer Documents configuration validation](screenshots/customerdocuments-config-validation.png)

Validation helps keep document settings consistent, especially for file handling, security limits, and automated document features.

### Customer account document area

![Magento 2 customer account document overview](screenshots/customerdocuments-frontend-overview.png)

Customers can find assigned documents in their account instead of searching through email threads or asking support for another copy.

### Linked order documents

![Magento 2 linked documents in order view](screenshots/customerdocuments-frontend-linked-order-view.png)

Order-related documents can appear where customers expect them, for example next to the matching order in the account area.

### Frontend download flow

![Magento 2 Customer Documents frontend download flow](screenshots/customerdocuments-frontend-flow.png)

The frontend flow supports document discovery, access checks, and downloads without exposing files that the customer should not see.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-customerdocuments
- Documentation: https://kb.softwaresilo.io/customerdocuments
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
