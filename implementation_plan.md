# Master Implementation Plan: HalalRistha

## 1. Project Overview
**Name:** HalalRistha  
**Type:** Single Page Application (SPA) - Landing Page Style  
**Objective:** A professional, modern Muslim Marriage Bureau website allowing users to view plans, understand the "same-plan matching" rule, and register. Registration data is appended to a Google Sheet.

## 2. Technology Stack
- **Framework:** React + Vite
- **Styling:** Tailwind CSS (for modern, responsive design)
- **Animations:** Framer Motion (for premium feel & "wow" factor)
- **Icons:** Lucide React
- **Data Backend:** Google Sheets (via Google Apps Script Web App)

## 3. Design Aesthetics
- **Theme:** Modern Islamic Professional.
- **Colors:**
  - *Primary:* Deep Emerald Green (`#047857`) - Symbolizing growth and peace.
  - *Secondary:* Luxury Gold (`#D97706`) - Symbolizing value/premium.
  - *Background:* Clean Slate/White with subtle patterns.
- **Typography:** 'Inter' or 'Poppins' (Clean sans-serif).

## 4. Content Sections

### A. Navbar
- Sticky, Glassmorphism effect.
- Links: Home, About, Plans, Register, Contact.

### B. Hero Section
- High-quality background image/gradient.
- Headline: "Pure Intentions, Blessed Unions."
- Subheadline: "HalalRistha - Your trusted partner in finding a righteous spouse."
- CTA Button: "Register Now" (Scrolls to form).

### C. About Us
- Mission statement: Providing a Sharia-compliant matchmaking service.
- Why Us: Privacy, Manual Verification, Dedicated Service.

### D. Plans & Pricing
*Strict Rule Displayed: "Matches are provided ONLY within the same plan category."*

| Plan Name | Registration Fee | Success Fee | Target Audience |
| :--- | :--- | :--- | :--- |
| **Silver** | ₹3,000 | ₹30,000 | Budget-conscious families |
| **Gold** | ₹5,000 | ₹50,000 | Middle-class families |
| **Diamond** | ₹10,000 | ₹100,000 | Elite/High-net-worth families |

### E. Registration Form
- **Format:** Multi-step or Single Long Form (Cleanly sectioned).
- **Sections:**
  1.  **Plan Selection:** (Silver/Gold/Diamond) - *Auto-sets the matching pool.*
  2.  **Personal Details:** Name, Age, Gender, Height, Marital Status.
  3.  **Contact Info:** Mobile, Email, City.
  4.  **Religious/Social:** Sect, Caste (if applicable), Education, Occupation.
  5.  **Partner Preference:** Brief expectations.
- **Logic:** On Submit -> Post JSON data to Google Apps Script URL -> Appends to Sheet.

### F. Privacy Policy & Terms
- **Privacy:** Data usage, non-disclosure commitment.
- **Terms:** Refund policy (non-refundable reg fee), Success fee payment terms.
- *Implementation:* Modal popups or footer links scrolling to text sections.

### G. Footer
- Quick Links, Social Media, Copyright, "Built with dignity".

## 5. Deployment & Data logic
- **Google Sheets Integration:** 
  - I will provide the `Apps Script` code block.
  - The React app will simple `fetch()` POST to the deployed script URL.

## 6. Execution Steps
1.  **Setup:** Initialize React+Vite, Tailwind, Lucide, Framer Motion.
2.  **Structure:** Create components for each section.
3.  **Develop:** Build UI with dummy data first.
4.  **Integration:** Add the Google Sheets submission logic.
5.  **Polish:** Add animations and scroll effects.
