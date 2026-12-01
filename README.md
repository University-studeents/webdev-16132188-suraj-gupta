# Community Wellbeing Hub - Web Prototype (Artefact)
**Module:** HCI and Web Development (505IT)  
**Assignment Title:** Designing and Prototyping a User-Centred Website Interface  
**Scenario:** Community Wellbeing Hub Website for Regional Local Authority  

---

## 1. Overview of the Prototype
This interactive web artefact has been designed and implemented in response to the Coventry University 505IT coursework brief. The hub serves local residents across diverse age groups, socio-economic backgrounds, and digital literacy proficiencies by providing accessible information, service discovery, calendar scheduling, interactive workshop registration, friendly callbacks, and community support channels.

The implementation strictly adheres to:
- **Human-Computer Interaction (HCI) Principles:** Norman's fundamental design principles (visibility, feedback, affordance, mapping, constraints), Fitts's Law (enlarged touch and click targets), and Hick's Law (progressive disclosure and categorical filtering to minimize decision friction).
- **Web Content Accessibility Guidelines (WCAG 2.1 AA):** High-contrast color palette (>7:1 text contrast ratio), accessible keyboard navigation (`:focus-visible` styling, modal focus trapping, and skip-to-content anchor), ARIA live regions and attributes, and responsive layout across smartphone, tablet, and desktop viewports.

---

## 2. Core Features & Refinements Implemented
1. **Homepage & Mission Introduction:** Accessible hero banner, transparent and consistent opening hours across all pages, 24/7 NHS 111 crisis helpline banner, and key statistics.
2. **Dedicated Telephone Callback System:** Dedicated "Request a Friendly Callback" modal collecting preferred time windows (morning/afternoon/evening) and specific topics with affirmative confirmation.
3. **Interactive Service Directory:** Real-time search by keyword and synonyms (e.g. *therapy, counsellor, yoga, walking, debt, toddler*), distinct category filter pills, direct telephone lines on every card, and clear separation between drop-in sessions and appointment bookings.
4. **Upcoming December 2026 Programme & Adaptive Calendar:** Dynamically computed exact weekdays (12th Sat, 14th Mon, 16th Wed, 18th Fri, 20th Sun), dual-view switcher (card list vs calendar view), and an adaptive mobile layout that displays a clean chronological day-by-day agenda on narrow mobile screens (375px), avoiding table overflow.
5. **Multi-Step Booking Wizard Modal:** A 3-step progressive registration flow with robust regex email validation, mandatory age-bracket selection (no preselected default to prevent errors), dynamic activity-to-date synchronization, age-bracket review row, and an explicit **Demonstration Booking Logged** Step 4 screen clearly explaining that it is a prototype demonstration and no real server booking has been made.
6. **Community News & Rich Story Modals:** Interactive modals providing full stories, recipes, and sensory room specifications for Arthur's Walking Story, Family Budget Cooking, and the Sensory Quiet Space.
7. **Drop-in Guidance Modal:** Detailed session guide for drop-in activities explaining what to expect, attire, venue, and support for first-time visitors.
8. **Support & Contact Channels:** Dedicated Hub Reception phone banner (`024 7699 8877`), clear visual separation from 24/7 emergency lines, contact enquiry form with prototype demonstration notices, opening hours table, and an accessible FAQ accordion.
9. **Accessibility Toolbar:** Dynamic high-contrast toggle and interactive typography scaling controls (A- / Normal / A+) scaling all text across the entire interface.

---

## 3. Instructions for Running and Testing
No complex compilation or backend server setup is required. The prototype is built entirely with standards-compliant HTML5, CSS3, and modern vanilla JavaScript.

### How to Run:
1. **Direct Browser Launch:**
   - Double-click `index.html` or right-click `index.html` and select **Open with** (Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari).
2. **Local HTTP Server (Optional):**
   - Alternatively, open a terminal in this directory and run:
     ```bash
     python -m http.server 8000
     ```
   - Then navigate to `http://localhost:8000` in your web browser.

### Key Interactive Flows to Test:
- **Filtering Services:** Click any category pill under "Directory of Local Support Services" (e.g., *Mental Health* or *Senior Care*) or type "therapy" / "yoga" into the search bar.
- **Booking an Activity:** Click "Book Appointment / Slot" on a service card or "Book Free Place" on an event card. Complete Steps 1 through 4 of the modal wizard. Note the email validation, mandatory age-bracket selection, age-bracket review row, and the clear prototype demonstration notice on Step 4.
- **Testing Drop-in Guidance:** Click "View Drop-in Details & Schedule" on the *Men's Wellbeing Walk & Talk* or *Gentle Chair Yoga* card to see the drop-in modal.
- **Testing Callback Flow:** In the hero section, click "Request a Friendly Callback" to test the dedicated callback dialogue.
- **Testing Calendar View & Mobile Responsiveness:** In the "Upcoming Workshops & Event Calendar" section, switch between "List of Upcoming Events" and "Monthly Calendar View". Resize your browser to 375px or inspect on mobile: notice how the monthly calendar automatically presents a clean, touch-friendly day-by-day agenda without horizontal table overflow.
- **Reading Community Stories:** In the "Community News & Resident Stories" section, click "Read Arthur's Full Story", "See Recipes & Details", or "Explore the Quiet Space".
- **Testing Accessibility Modes:** Click the "High Contrast" button in the top black header bar. Click the "A+" button to enlarge text across the entire website. Test keyboard navigation using Tab, Shift+Tab, Enter, Space, and Escape.
