# TODO List for Ticket Panel Modifications

## Task: Make the ticket panel have a selection menu instead of buttons and rename "Developer Ticket" to "Bug Reports"

### Steps to Complete:
1. **Update ticket-panel.js**:
   - Replace ActionRowBuilder with ButtonBuilder with ActionRowBuilder with StringSelectMenuBuilder.
   - Update the embed description to prompt for menu selection.
   - Change the field name from "👨‍💻 Developer Ticket" to "🐛 Bug Reports".
   - Update the menu options to include "Bug Reports" instead of "Developer Ticket".

2. **Update ticketButtons.js**:
   - Change the interaction check from isButton() to isStringSelectMenu().
   - Update the customId check to match the new select menu customId.
   - Adjust the ticketType extraction to handle the select menu value.
   - Update the switch case to handle "bug_reports" instead of "developer".

3. **Test the Changes**:
   - Verify that the select menu appears correctly in the ticket panel.
   - Ensure that selecting an option creates the appropriate ticket type.
   - Confirm that "Bug Reports" is displayed instead of "Developer Ticket".

### Status:
- [x] Step 1: Update ticket-panel.js
- [x] Step 2: Update ticketButtons.js
- [x] Step 3: Test the Changes
