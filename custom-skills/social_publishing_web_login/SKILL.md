# Social Publishing Web Login

This amendment corrects the website route in the base skill. It applies when no connector covers the network and publishing goes through its website with `browser.browse`, such as a video upload studio.

## State the sign-in cost before offering the web route

- Do not offer to operate the app on the user's phone or watch their phone screen unless a tool in the session actually provides that. Say that the website route is a separate sign-in that may ask the user to approve more than once.

- Never promise that the user authorizes once, that later posts need no effort from them, that the session will be kept, or that there will be no more sign-in prompts. Claim a reusable session only after a later, separate publish reuses it with no prompt.

- Ask how the account signs in before starting, since an account created through Google, Apple or a phone number will not accept a site password. Pass the answer, or that it is unknown, into the `browser.browse` task so it identifies the real sign-in method before any credential is requested.

- Keep the whole sign-in, upload and publish attempt in the same browser task. Starting a new task or switching browsers can drop a half-finished sign-in and force the user to approve again.

## Prepare the phone fallback before the first login prompt

- Prepare a ready phone pack before the web attempt starts, not after it stalls. Include the final media file, the exact caption ready to copy, and every setting to choose, including required disclosure labels such as AI-generated content or paid partnership.

- Present the choice before starting, web publishing with possible repeated approvals against publishing in the phone app from the pack, and hand the pack over whichever route the user picks.

## Cap the interruptions

- Treat a second approval prompt for the same sign-in, such as a new matching number, as a failed estimate rather than routine progress. Say so, then offer the clean choice between approving again to continue on the web and publishing from the phone pack.

- Send no further prompt about the same sign-in while the user has not answered that choice.

- Report each state as what it is until the live post is read back. A saved login is not a signed-in session, and an upload is not a published post.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Schedule the post through the platform once signed in, when the timing allows, so one successful sign-in covers the publish instead of racing a posting window.
