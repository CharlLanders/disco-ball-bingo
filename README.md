# Disco Ball Bingo

A one page party bingo game played with a real bingo cage of disco balls.
The host rolls a ball and taps its colour. Everyone else covers one ball of that colour on their own 5 by 5 board.

## Putting it on GitHub Pages

1. Create a new repository and add `index.html` to the root.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
3. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

## Playing

1. Open the page on the phone that will be the caller and tap **Host a game**. Put it somewhere the group can see the QR code.
2. Players scan the QR code (or open the page and type the 5 letter code), add their name and join.
3. Pick **A line** or **Full board**, tick **I want to play too** if the host is playing, then **Start round**.
4. Roll a ball from the cage and tap that colour on the caller screen. Players cover one ball of that colour per roll. Mis-tap? **Undo last roll** takes it back.
5. Finishers are ranked as they complete. With 10 players the first gets 10 points, the second 9, and so on. Points add up across rounds.

## How it works

There is no server to run. The host's phone is the game, and the players' phones connect straight to it
(WebRTC through [PeerJS](https://peerjs.com), the same approach as Third Party). PeerJS's free public service only introduces the phones to each other.
The host also checks every win against the rolls before awarding points.

* If the host reloads the page, **Resume your game** picks the round back up and players reconnect on their own.
* Players that lose signal rejoin automatically and keep their covered balls.
* The host needs to keep the page open. It asks the phone to keep the screen awake.
* Everyone needs an internet connection. If a player on mobile data cannot connect, put them on the venue wifi.

## Files

* `index.html` is the whole game. PeerJS and the QR code library load from jsDelivr.
