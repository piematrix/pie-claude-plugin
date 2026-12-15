# Pie Project Management (connector + skills) for Claude

This plugin connects Claude to [Pie](https://www.pie.me), the project management
app from PieMatrix, and teaches Claude to plan a whole Pie project or recipe (a
reusable project template) from a short request. Ask "Create a project for a
Salesforce CPQ implementation" and Claude writes the slices, process boxes and
tasks, with how-to descriptions, roles, days and hours, then Pie builds it in
one step, the same way Pie's own Create from AI button does. Claude can also
build a new project or recipe based on an existing one, with new modules added.

## What is inside

- **Pie connector**: the Pie AI connection at `https://my.pie.me/mcp`. It is
  the same server as the "Pie Project Management" connector in Claude's
  directory, so people who have both see one set of Pie tools.
- **create-from-ai skill**: the planning rules Pie's Create from AI follows,
  and the steps to create the plan in one request.

## Before you start

- You need a Pie account in an organization on Pie's Enterprise plan (trials
  included), and your organization admin must allow AI connections.
- The first time Claude uses Pie, it opens Pie's sign-in page. You sign in and
  choose the one organization Claude may work in. You can disconnect at any
  time.

## What Claude can read and change

Claude acts as you, with your own Pie permissions, inside the organization you
chose. Some changes are not available to AI assistants at all. The full list is
at [my.pie.me/mcp/permissions](https://my.pie.me/mcp/permissions).

## Data

The plugin runs no code on your computer and sends data only to Pie
(`https://my.pie.me`), through the connector, after you sign in. The skill is
text instructions for Claude. See Pie's
[privacy policy](https://www.pie.me/privacy-policy) and
[terms of service](https://www.pie.me/terms-of-service).

## Support

Visit the [Pie help center](https://help.pie.me/hc/en-us) or email
support@pie.me.
