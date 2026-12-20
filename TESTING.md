# Pediatric Hospital Management System — Scope and Test Notes

## Current implementation

The repository contains a large single-file HTML/CSS/JavaScript interface (`pediatric-hms (3).html`) and a small GitHub Pages entry point. This is a browser-based prototype, not a connected hospital information system.

## Run locally

Open `pediatric-hms (3).html` in a modern browser. Internet access may be needed for externally hosted fonts or assets.

## Manual review checklist

- Confirm the page loads without a blank screen.
- Resize the browser to desktop and mobile widths.
- Navigate each visible section and test each visible button/form.
- Check form validation with empty and malformed values.
- Refresh the page and note whether any data persists.
- Review the browser console for JavaScript errors.
- Verify that no real patient information is entered or stored.

## Important limitations

- No verified backend API or database is present in the inspected repository files.
- No authentication/security review has been completed.
- No real patient records, billing, prescriptions, appointments or clinical workflows should be claimed unless implemented and tested.
- Do not use this prototype to store patient information or support medical decisions.

## Next development milestones

1. Split the single HTML file into maintainable HTML, CSS and JavaScript modules.
2. Define a documented data model and API.
3. Add server-side validation and role-based access control before handling any sensitive information.
4. Add automated tests and a non-production demo dataset.
