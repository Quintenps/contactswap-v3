# 030: Show the Value of a Complete Contact Card

## Status

Implemented

## Goal

Help friends and family understand why complete contact cards are useful when they open Quinten's guest link. Use a short, visual explanation to make the benefits feel practical and personal, not like a list of form requirements.

## Scope

- Add a concise, visually engaging benefits section to the active guest-link landing page at `/token/{token}`, alongside the existing owner-card preview and choices.
- Explain the value of both saving Quinten's card and optionally sharing the guest's details: each person can have useful, up-to-date information about the other.
- Show these relatable examples:
  - **Get there easily:** a saved address can help someone navigate to a contact, including by asking a compatible voice assistant for directions.
  - **Remember birthdays:** a saved birthday can appear in a contacts-integrated calendar, depending on the device, app, and settings.
  - **Recognize callers:** a saved name and optional photo can help identify an incoming call.
  - **Get in touch quickly:** use saved details to call, message, or email.
- Show each example as a compact icon and text label, with supporting explanations available in an optional expandable section. Make the meaning understandable without relying on the visual alone.
- Provide friendly, equivalent Dutch and English copy using the existing language support. Dutch remains the default.

## Visual and Content Direction

- Keep the owner preview and both existing choices easy to find. Place the explanation between the owner preview and the choices, without making it a blocking step, carousel, or modal.
- Keep the four benefit labels visible by default and let guests optionally expand their explanations, so the download choices are easier to reach.
- Keep the owner preview as the focal card. Present the benefits and actions as open sections rather than additional cards, using spacing and a subtle divider for hierarchy.
- Use the existing mobile-first visual style: friendly, light, and easy to scan. The benefits should support the page's actions rather than overwhelm them.
- Example English copy, to be adapted naturally in Dutch:
  - **A little more than a name** — A complete contact card makes staying in touch a little easier for both of us.
  - **Navigate to their address** — Save an address and ask your phone for directions to a contact.
  - **Remember the day** — A saved birthday can show up in your calendar, depending on your apps and settings.
- These are illustrative benefits, not new ContactSwap features. Do not promise that downloading automatically saves a contact, that voice commands work on every device, or that birthdays automatically appear in every calendar. Guests may need to import the downloaded card and configure their device or apps.
- Use generic visuals and example text. Do not display actual addresses, birthdays, phone numbers, or other owner contact fields in the landing-page preview.

## Existing Behavior and Privacy

- Preserve the prominent owner name and photo or initials preview and the existing primary share-then-download and secondary download-only choices. Opening the form must not submit or download anything; sharing remains optional and requires explicit submission.
- Preserve submission-before-download ordering, download-only behavior, link consumption, retry and unavailable states, and the 48-hour guest-submission retention notice. The explanation must not suggest ContactSwap automatically adds events or retains submitted details indefinitely.
- Show the benefits on the active landing page, not as a prerequisite for the submitted/download-retry, unavailable, error, or thank-you states. When the form opens, preserve the existing focused form experience; restoring the landing page restores the explanation.
- Do not add contact fields, APIs, tracking, external assets or requests, device integrations, or permissions. Do not expose guest tokens, signed URLs, or personal information through the visuals.

## Accessibility and Responsiveness

- Use semantic headings and readable text; mark purely decorative icons as such. The explanation must make sense to screen readers and without color or images.
- Keep both actions usable by keyboard and touch, with visible focus, sufficient contrast, and no horizontal overflow at 320px and wider.
- Any animation is optional and nonessential and must respect reduced-motion preferences.
- Switching between Dutch and English updates the explanation immediately without changing the guest-flow state or entered form values.

## Acceptance Criteria

- An active guest link displays a brief, visual explanation between the owner preview and actions, including navigation, birthdays, recognizing callers, and contacting someone using saved details.
- The four benefit labels are visible without interaction; their supporting explanations can be expanded and collapsed by keyboard or touch without changing the guest flow.
- The copy makes clear that the benefit applies to saving each other's details, without implying that the guest must submit their details to download Quinten's card.
- The examples do not guarantee automatic contact import, voice-assistant support, or calendar behavior; their dependence on the device, apps, or settings is clear.
- The explanation and any meaningful accessible labels are available in Dutch and English and update when the selected language changes.
- The owner preview remains limited to name and optional photo or initials. The explanation exposes no additional personal details and makes no external requests.
- The existing primary and secondary actions remain clear and work as before, including explicit submission, download-only, and retry behavior. The form and non-landing states remain usable without requiring interaction with the explanation.
- The section remains readable and usable on narrow mobile screens and with keyboard and assistive technology; reduced-motion preferences are respected.
- Focused frontend tests cover the benefits in both languages and their presence on the active landing page, while protecting both guest choices and form-opening behavior. Existing guest-flow tests continue to pass.

## Verification

Run the focused guest and language tests, web type checking, the frontend test suite, and the production build. Check the active landing page in Dutch and English at 320px and desktop widths; verify keyboard navigation, screen-reader text, reduced motion, and the unchanged share and download-only flows.
