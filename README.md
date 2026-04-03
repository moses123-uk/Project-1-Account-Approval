📧 Project 1: Account Approval Transactional Email
Category: Transactional / Automated Trigger

Goal: To provide a clean, high-deliverability notification for newly approved user accounts.

🛠️ Technical Highlights
Outlook Compatibility: Implemented MSO Ghost Tables to prevent layout breaking in desktop versions of Outlook (2016-2019).

Bulletproof CTA: Developed a VML (Vector Markup Language) button to ensure the "Get Started" call-to-action renders correctly when images are disabled.

Liquid Personalization: Used advanced Liquid filters {{ person.first_name | title | default: 'Valuable Customer' }} to ensure names are properly capitalized and have a professional fallback.

Typography: Optimized with inline CSS for consistent font rendering across Gmail, Apple Mail, and Outlook.

📱 Performance & Rendering
Responsive: 100% mobile-friendly "Single Column" layout.

Dark Mode: Tested for legibility in Dark Mode environments using transparent PNG assets.

Accessibility: Semantic HTML structure with role="presentation" on tables for screen-reader compatibility.
