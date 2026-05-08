# Project: The Onyx Signature Luxury E-Commerce Engine

## Brand Persona:
Elite, mysterious, high-fashion, and technologically advanced.

## Core Requirements:

### 1. Visual Engine & Aesthetic (The "Ice" & "Onyx")
*   **Theme:** "Ultra-Modern Dark Mode" with "Glassmorphism" UI style.
*   **Color Palette:**
    *   Primary: Deep Onyx Black (#000000).
    *   Accents: Metallic Silver (#C0C0C0), Electric Blue-White (#F0F8FF), Frosted Glass (translucent blurred overlays).
*   **Visual FX:**
    *   Apply 3D-depth shadows to product cards for a "pop" effect.
    *   Implement smooth CSS transitions for a "fluid" browsing experience.
*   **Typography:**
    *   Headers: Bold, wide Sans-Serif (e.g., Lexend, Syncopate) for power.
    *   Body Text: Elegant Serif (e.g., Playfair Display) for luxury.

### 2. Full-Stack E-Commerce Logic
*   **Front-End:**
    *   **Hero Section:** Full-screen immersive video header.
    *   **Collections:** Specialized grids for "Apparel," "Footwear," and "Fragrances."
    *   **The Cart:** Dynamic, slide-out AJAX cart with real-time updates (no page refresh).
*   **Backend & Security:**
    *   **Admin Portal:** Secure `/admin` route with multi-factor authentication login.
    *   **Management Suite:**
        *   Visual database for inventory (including stock alerts).
        *   Order fulfillment status tracking.
        *   Customer Relationship Management (CRM).

### 3. Regional & High-Function Features
*   **WhatsApp Direct-Connect:**
    *   Floating, frosted-glass WhatsApp icon fixed to the bottom-right.
    *   Logic: On click, redirect to `wa.me/2348152308916` with the pre-filled text: "I am browsing the Ice and Onyx collection and would like to inquire about..."
*   **Payment Ecosystem:**
    *   Checkout flow supporting international payments.
    *   Include placeholders for Nigerian gateways: Paystack and Flutterwave.
*   **Global Currency:**
    *   AI-driven currency switcher (NGN, USD, GBP, EUR).

### 4. Advanced Marketing & UX
*   **Automated Triggers:**
    *   Backend logic for "Abandoned Cart" recovery emails.
    *   "Restock Alert" for sold-out perfumes.
*   **Product Pages:**
    *   3D-gallery view.
    *   AI-generated descriptions focusing on "exclusivity and scent profiles."
    *   "Style with" recommendation engine.
*   **Performance:**
    *   Optimize for "Mobile-First" viewing.
    *   Ensure all "Onyx" assets are compressed for sub-2-second loading times.

---

## Agent Tasking:

1.  **Frontend Engineer:**
    *   **Initial Step:** Execute `generate_images_bulk` tool immediately.
    *   Implement all visual requirements (Theme, Colors, FX, Typography).
    *   Build Hero Section, Collections Grids, AJAX Cart.
    *   Implement WhatsApp Direct-Connect feature.
    *   Develop Product Pages (3D gallery, AI descriptions, recommendation engine).
    *   Ensure Mobile-First optimization and performance targets are met.
2.  **Supabase Engineer:**
    *   Set up database schemas for Inventory, Orders, and CRM.
    *   Implement secure Admin Portal with multi-factor authentication.
    *   Configure backend logic for stock alerts, order fulfillment, and abandoned cart/restock triggers.
    *   Integrate payment gateway placeholders (Paystack, Flutterwave) and currency switcher logic.
    *   Develop backend for the "Style with" recommendation engine.
