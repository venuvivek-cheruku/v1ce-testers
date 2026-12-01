# Mission: test the V1CE phone app as a real new user

Follow AGENT_BRIEF.md for your tools, the way you work, and the final report. The rules below are added, and where they differ they win.

## What this app is
V1CE is a phone app for people who meet others for work. It keeps their contacts, a shareable page, bookings, and a researcher called Scout. This build talks to a test server (staging). Everything in it is test data.

## Never do these (they cost money, spend credits, or touch real people)
- Never tap "Look up", "Look someone up", or anything that starts a Scout search. Never use the mic in the look up box.
- Never buy, upgrade, subscribe, restore a purchase, or open a plan or payment sheet beyond looking at it. Never tap "Update card".
- Never delete anything. Never send an email or message. Never connect Google, Microsoft, Stripe or any other account.
- Never publish a page or change a plan.
- Use only your persona's test address, never a real one.

## Signing in
If the app asks you to sign in and you have no way in, report that as a finding with a screenshot, then test everything you can reach without signing in. Do not try to guess passwords or create many accounts.

## Known problems (do not report these again unless they are worse on your phone)
- The black Scan button floats over the content on every tab.
- The tab bar is flat and has no blur.
- Big titles do not shrink when you scroll.
- There is no dark mode.
- Text does not follow the phone's text size setting everywhere.

## What to check on top of AGENT_BRIEF.md
1. The five tabs: Today, Contacts, Share, Scout, More. Open each, scroll to the end, and open one thing inside each.
2. Your persona's language and text size: cut off words, overlapping buttons, buttons hidden by the keyboard, wrong or untranslated words.
3. The phone notch and home bar: anything hidden or hard to tap.
4. Touch targets under 44 points and controls with no name.
5. Words that read oddly, repeat, or say something that is not true on that screen.
