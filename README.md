# Dealer Noticeboard

A static noticeboard for dealers, hosted on GitHub Pages.

## Set up
1. Create a new GitHub repo (public, or private if your plan allows Pages on private repos).
2. Upload `index.html` and `notes.json` to the root of the `main` branch.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Your board will be at `https://<your-username>.github.io/<repo-name>/`.

## Update notes
Open `https://<your-username>.github.io/<repo-name>/#edit`, add or remove notes, tap **Copy notes.json**,
then click **Open notes.json on GitHub**, paste, and commit. Dealers see the change within a minute or two.

You can also edit `notes.json` directly. Categories: `low`, `out`, `back`, `info`.

Anyone can open the `#edit` view, but it can't save anything. Only people with write access to the repo can change the board.
