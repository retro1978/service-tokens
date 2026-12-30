# Service tokens

A simple token machine for a car service centre reception. It runs in any phone browser, including Safari on an iPhone. No app, no account and no server.

**Try it:** https://retro1978.github.io/service-tokens/

## How it works

1. Type the car plate.
2. Choose the advisor from the list (six offices, A to F).
3. Tap **Generate token**. A big number shows up, like **C1 · AD 12345**, for the customer to take a photo of.
4. Tap **Send on Teams** or **Email advisor** to tell the advisor. The message is already written, so you just press send.

Each office has its own letter, so its tokens go A1, A2, A3 and the next office's go B1, B2. Numbers never clash between advisors, and every count starts again from 1 each day. Six columns at the top show who is waiting for which advisor.

## Moving a car to another office

Tap a token on the board, choose the new office and tap **Move car**. On a PC you can also drag the token into the other column with the mouse.

The car gets a new number at the end of the new office's line. For example, A1 moved to office C becomes C3 if C1 and C2 are already waiting. The old number stays crossed out with "moved to C3", and the new ticket shows "Moved from A1", with Teams and email buttons for the new advisor.

## Setup

Open **Offices and advisors** at the bottom. Type each advisor's name and work email (the one used for Teams and Outlook) and tap **Save**.

## Good to know

- Everything is saved in the browser on that one phone. Other phones don't see the list.
- It doesn't save in Private Browsing.
- Nothing is sent anywhere. The Teams and email buttons only open those apps with the message filled in.

## License

MIT
