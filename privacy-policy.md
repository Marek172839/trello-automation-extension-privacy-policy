# Privacy Policy – Quick Automation for Trello

*Last updated: 16 December 2026 · applies to version 2.1.0 and later*

**Quick Automation for Trello** ("the extension") is a browser extension for Google Chrome
that makes Trello's own card buttons faster to use. This page explains what data the
extension handles.

**In short: the extension does not collect, sell or transmit any personal data.
The little it stores (your settings and a few counters) stays in your browser.**

## What the extension does

- When you open a card on trello.com, it opens Trello's own **Automation** menu
  (your card buttons) and places it next to the card.
- It lets you run those card buttons with keyboard shortcuts (**Alt+1 … Alt+9**, **Alt+0**)
  and shows small numbers on the buttons and a short confirmation after a button runs.
- It works only with the Trello page that is already open in your browser. It looks at the
  page only as much as it needs to find the Automation menu and its buttons (for example a
  button's name, to show "Ran …"). It does not use the Trello API, has no access to your
  Trello password or account, and does not collect or store the contents of your boards
  or cards.

## Data stored in your browser

| What | Where | Why |
|---|---|---|
| Your settings: open the menu automatically, reopen it, keyboard shortcuts, numbers on buttons, menu position, debug log | `chrome.storage.sync` | To remember your choices. If you use Chrome Sync, Chrome keeps these settings in sync between your own browsers through your Google account, as it does for other extensions. |
| Last status: whether the Automation menu was found, when, and the extension version | `chrome.storage.local` | To show "Working" or "Problem" in the extension's popup. |
| Usage counters: how many times the Automation menu was opened for you and how many card buttons were run by keyboard | `chrome.storage.local` | Shown in the extension's popup. |
| Install date and whether you dismissed the "What's new" note or the rating request | `chrome.storage.local` | To show those notes at most once. |

None of this includes card or board contents, names of people, or anything you type.
It is never sent anywhere.

## Data the extension does not collect

- No personal information, no Trello content (boards, cards, comments, attachments),
  no browsing history, no cookies, no analytics and no tracking.
- Keyboard: the extension only reacts to its own shortcuts (Alt + a number) on trello.com.
  It does not record or store what you type.
- Network: the extension makes no network requests of its own and loads no remote code.
  Links in the popup and on the welcome page (rating, feedback, help) open ordinary web
  pages only when you click them.

## Permissions

- **storage** – to save the settings and counters described above.
- **Access to `https://trello.com/*`** – to find the Automation menu on Trello pages and
  place it next to the open card. The extension does not run on any other website.

## Sharing

No data is sold, shared with or transferred to third parties. The use of information
complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including the Limited Use requirements.

## Deleting your data

Removing the extension from Chrome deletes the data it stored in that browser.

## Changes to this policy

If this policy changes, the new version will be published on this page with a new date.

## Contact

Questions or concerns: use the **Support** tab on the extension's
[Chrome Web Store page](https://chromewebstore.google.com/detail/jjljjnbbilfocjhapepdngejehhioopn/support).

---

Quick Automation for Trello is not affiliated with, endorsed or sponsored by Trello or
Atlassian. Trello is a trademark of Atlassian.
