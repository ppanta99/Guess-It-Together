# Guess It Together
A self-contained, mobile-friendly online picture guessing party game for exactly 2 or 4 players. No accounts, API keys, external image services or packages required. 120 local illustrated cards, 7 categories, private 6-digit rooms, server-authoritative turns and time limits, chat, scores, rematches and an invite link. Pictures are emoji illustrations (including rebus clues for films), not celebrity photographs. People cards are professions. Spoken guesses can be awarded by the clue giver. In-game voice/video calling is not included.

## Play locally
Install Node.js 18 or later. Open a terminal in this folder, then run `npm start`. Visit http://localhost:3000 in two browser tabs and create/join a room. For different devices on your own Wi-Fi, use your computer's LAN IP and port 3000 (firewall permitting). For people in different countries, use a public host as below.

## Host free on Render
1. Create a GitHub account/repository (private is fine) and upload the contents of this folder to the repository root, including `public/cards`.
2. At https://dashboard.render.com/ create a **Web Service** and connect the repository. Choose Node, **Free** instance type, build command `npm install --ignore-scripts`, start command `npm start`. Alternatively use the included render.yaml as a Blueprint and confirm Free instance type.
3. After successful deployment, open the public HTTPS `onrender.com` address shown in the dashboard. Share it with friends, create a room, and send the six-digit invitation code or link.
4. Free Render instances can sleep after 15 minutes without requests; first load may take around a minute. Rooms are stored in memory and are lost when the process stops or restarts. No payment or perpetual hosting guarantee is made. See https://render.com/docs/free.

## Game rules
Choose 2 or 4 players, category, 30/60/90 seconds and winning score of 5/10/15. Each round a different person sees the picture; others see only its category. The first accepted typed guess earns a point. The clue giver may award a point for a spoken or alternative answer or pass. After time expires or an answer is accepted, everyone sees the answer. The host or clue giver starts the next round. When a player hits the target, or the selected deck is exhausted, the highest score wins (ties are shared). Use another app for voice if desired. Room codes are intended for private casual play, not high-security authentication. Player session tokens protect actions and picture delivery; determined players could inspect the publicly served illustration collection. No database or permanent personal data storage; expired rooms are removed after two hours of inactivity. A player cannot be replaced once the game starts; restart a new room if someone leaves permanently. 

## Tests
Run `npm test`. Tests exercise the real HTTP server with simulated 2- and 4-player sessions, hidden information, scoring, role enforcement, room capacity, rematches and local assets.

## Picture credits
Rendered emoji images use the Noto Color Emoji font by Google and contributors. The font is not distributed here. See https://github.com/googlefonts/noto-emoji and its licenses (emoji image assets: Apache 2.0; font: SIL Open Font License 1.1). The cards are rendered text output, provided as illustrations. 
