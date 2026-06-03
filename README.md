# Impact Fundraising Platform

Impact is a Flutter/Firebase fundraising platform prototype built for a real client as a senior capstone project.

The app was developed by a 4-person team over two semesters. It was designed to help organizations create and manage fundraising workflows such as donation forms, event forms, membership forms, online shop forms, peer-to-peer fundraising, auctions, raffles, and custom forms.

## Features

* Firebase Authentication login flow
* Dashboard with recent campaign cards and quick actions
* Form selection page for different fundraising campaign types
* Multi-step form workflows with General, Customization, and Advanced sections
* Required-field validation for form workflows
* Form preview screens
* Contact management screen with add-contact modal
* Payment tracking screen with search, filters, status tags, and add-payment modal
* Bank/account screen with mock connected account cards and add-bank modal
* Homepage and footer sections with grouped navigation items
* Firebase-backed data handling using Cloud Firestore and Firebase services
* State management with Riverpod / StateNotifier

## Tech Stack

* Flutter
* Dart
* Firebase Authentication
* Cloud Firestore
* Firebase Storage
* Firebase Analytics
* Riverpod / StateNotifier
* Flutter Quill

## Design and Architecture

The app was built with a modular Flutter structure. Major features were separated into screens/modules such as authentication, dashboard, form builder, contacts, payments, bank connections, and shared UI components.

The form builder used a three-step flow: General, Customization, and Advanced. It included progress indicators, required-field validation, and preview screens.

Figma was used during early planning to outline some of the main screens and workflows.

## My Role

I contributed as part of the 4-person capstone team. My work focused mainly on Flutter form workflows, routing, UI consistency, validation, dashboard-related screens, and final project cleanup.

My contributions included:

* Implementing and refining donation, peer-to-peer, online shop, event, and custom fundraising form workflows
* Adding validation logic across multiple form types using Flutter form keys and required-field validators
* Updating step navigation so users could not move through form flows without completing required fields
* Supporting Firebase-connected form behavior, including donation form submission and form data handling
* Improving homepage/footer UI with grouped Solutions, Features, and Support sections
* Working on dashboard-related screens, including payment and bank/account pages
* Debugging routing, navigation, and screen-flow issues across multiple form types
* Supporting UI consistency, testing/debugging, and final project delivery materials

## Running the Project

This project is a Flutter web application.

### Prerequisites

* Flutter installed
* Chrome or another supported browser for Flutter web

### Setup

Clone the repository:

```bash
git clone https://github.com/Layth313/impact-fundraising-platform.git
cd impact-fundraising-platform
```

Install dependencies:

```bash
flutter pub get
```

Run the project in Chrome:

```bash
flutter run -d chrome
```

Some backend features, including login, publishing forms, database writes, and storage-related actions, may require Firebase Authentication, Cloud Firestore, Firebase Storage, and updated Firebase configuration files.

## Screenshots

### Homepage

![Homepage](docs/screenshots/homepage.png)

### Login

![Login](docs/screenshots/login.png)

### Dashboard

![Dashboard](docs/screenshots/dashboard.png)

### Form Selection

![Form Selection](docs/screenshots/form-selection.png)

### Event Form Workflow

![Event General](docs/screenshots/event-general.png)

![Event Customization](docs/screenshots/event-customization.png)

![Event Advanced](docs/screenshots/event-advanced.png)

### Form Preview

![Form Preview](docs/screenshots/form-preview.png)

### Contacts

![Contacts](docs/screenshots/contacts.png)

![Add Contact](docs/screenshots/add-contact.png)

### Payments

![Payments](docs/screenshots/payments.png)

![Add Payment](docs/screenshots/add-payment.png)

### Bank Accounts

![Bank Accounts](docs/screenshots/bank.png)

![Add Bank](docs/screenshots/add-bank.png)

## Notes

* This repository is a cleaned portfolio version of the original capstone project.
* The project is presented as a collaborative academic/client project rather than a solo-built commercial product.
* Bank connections are mock forms and do not connect to real bank accounts.

## Status

Completed as a senior capstone project and organized for resume/GitHub portfolio use.
