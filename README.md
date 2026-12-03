# BUZZ FLOOR

Buzzer trivia with room codes, teams, elimination and blur-reveal picture rounds.
2-12 players, 10 rounds, most points wins.

## Run it on your computer (needs Node 18+)
    node server.js
Open http://localhost:3000

## Let friends join from ANY network

### Option A: Quick tunnel (2 minutes, free, no account) - good for tonight
1. Install cloudflared: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
2. Keep `node server.js` running, then in a second terminal:
       cloudflared tunnel --url http://localhost:3000
3. It prints a https://something.trycloudflare.com link. Send it to friends.
   The game runs from your computer, so keep it on while playing.

### Option B: Permanent link on Render (free, runs without your computer)
1. Put this folder on GitHub (node_modules is ignored automatically).
2. Go to https://render.com -> New -> Web Service -> pick your repo.
   It reads render.yaml, so just click Create.
3. After deploy you get https://buzz-floor-xxxx.onrender.com. Share it.
   Free tier sleeps after ~15 min idle; the first visit takes ~30-50s to wake up.
   Open the link yourself a minute before game night.

## Rules
- Even number of players: two random teams from the start.
- Odd number: Round 1 is free-for-all, lowest scorer is eliminated (they spectate),
  the rest split into two teams. Round 1 points carry over.
- 3 questions per round. Buzz (tap or SPACE), then type your answer.
- Points: 100 for an instant buzz, sliding to 60 at the end of the clock. Wrong: -25 and locked out.
- Picture questions start blurry and sharpen as time runs out.

## Add your own questions
Edit questions.js. Each game picks 10 of the 25 categories and 3 questions from each. Use `emoji: "🦒"` or `img: "https://..."` (or put a file in /public) for picture questions.

## Background music
public/bgm.mp3 loops in the background (starts on the first tap, since browsers block autoplay).
Players can mute it with the 🎵 button in the top-right corner. To change the song, replace public/bgm.mp3
with another MP3 of the same name (keep it under ~3 MB so it loads fast on phone data).

## Teams: random or pick, and team names
The host chooses **Random teams** or **Pick teams** in the lobby.
- Even number of players: a Team Setup screen appears before round 1.
- Odd number of players: Round 1 is a free-for-all, the lowest scorer is eliminated, then Team Setup appears for the rest.
- Random: teams are assigned for you (host can re-randomize). Pick: everyone taps to join a team; teams must be equal.
- Anyone on a team can tap their team's name to rename it. The host taps Start (or it auto-starts after 60 seconds and fills in anyone unpicked).
