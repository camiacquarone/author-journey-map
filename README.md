# Journey Atlas

An interactive globe that maps the journeys of Latin American writers and intellectuals, event by event. Choose a person under **Routes** and press ▶ to watch an arrow follow their life through the timeline.

The first traveller is **Ángel Rama** (1926–1983). His 197 events come from Carina Blixen and Álvaro Barros-Lémez, *Cronología y bibliografía de Ángel Rama* (Montevideo: Arca, 1986). The two empty slots, "Second traveller" and "Third traveller", are waiting for classmates to fill them in.

## Viewing the map

**Live site:** https://camiacquarone.github.io/author-journey-map/. It updates a minute or two after changes are merged.

The whole site is one file, `index.html`, so there is nothing to install. To try out your own changes, download or clone the repository and double-click `index.html` to open it in your browser. You need an internet connection because the map library loads from the web.

## Adding your traveller

All the data lives in `index.html`, inside the `<script>` near the bottom of the file. Search for these names to find each part.

**1. Places: `const PLACES = {`**

Each place has a short key, a name, and coordinates as **[longitude, latitude]**. Longitude comes first, which is the opposite of Google Maps. Many cities are already in the list, so reuse their keys. Put any new places at the end of the list, under a comment with your name, so they don't clash with places added by others:

```js
  // --- added by Sofía ---
  sant:   { name: "Santiago de Compostela, España", coords: [-8.5448, 42.8782] },
```

Optional fields: `image: "images/yourfile.jpg"`, `credit: "Photo: …"`, and `info: "A paragraph shown on hover."`

**2. Events: a new list, modelled on `const RAMA_EVENTS = [`**

Create your own list right after `RAMA_EVENTS` ends (after its closing `];`). Each event is one row, in this order:

```js
const MISTRAL_EVENTS = [
  // [year, start, end, title, summary, venue, place, stay, transport, from, to]
  [1889, "1889-04-07", "", "Nacimiento", "Nace en Vicuña, Chile.", "Vicuña", "vic", "nac"],
  [1922, "1922-06", "", "Viaje a México", "Viaja invitada por Vasconcelos.", "Ciudad de México", "cdmx", "pro", "barco", "scl", "cdmx"],
];
```

| Field | What to write |
|---|---|
| `year` | A number, for example `1955` |
| `start`, `end` | `"1955"`, `"1955-07"` or `"1955-07-14"`. Use `""` for `end` when it's the same as `start` |
| `title` | A short heading |
| `summary` | One or two sentences |
| `venue` | The specific place, for example `"Universidad de Chile, Santiago"` |
| `place` | A key from `PLACES`, which is where the dot goes on the map |
| `stay` | `nac` birth, `res` residence, `vis` short visit, `pro` long stay, `tra` transit, `int` hospital stay, `mue` death, or `""` |
| `transport` | `"avión"`, `"barco"` or `""`. You can leave this off |
| `from`, `to` | Keys from `PLACES` for a journey, which draws a line on the map. Leave these off when there was no trip |

Keep the rows in date order, because the ▶ player follows them in that order.

**3. Connect your list: `const JOURNEYS = [`**

Replace one of the empty traveller slots with your person and your list:

```js
  { id: "mistral", person: "Gabriela Mistral", color: "var(--route-2)", events: MISTRAL_EVENTS },
```

Open `index.html` in your browser to check your work. If the map comes up blank, a comma or quote is probably missing. Press `Cmd+Option+J` (Mac) or `Ctrl+Shift+J` (Windows) to open the browser console, where you'll see the line with the error.

## Sending your changes

We use pull requests, so nobody overwrites anyone else's work. You need a free GitHub account.

**No invitation? Use a fork.** On https://github.com/camiacquarone/author-journey-map, click **Fork** (top right). This makes your own copy of the project. Edit `index.html` in your fork, either with the pencil icon on github.com or by cloning your fork and following the steps below. Then click **Contribute → Open pull request** to send your changes back.

**If you were invited as a collaborator:**

1. Accept the invitation from your email, then clone the repository:
   ```
   git clone https://github.com/camiacquarone/author-journey-map.git
   cd author-journey-map
   ```
2. Make a branch for your work:
   ```
   git checkout -b add-mistral
   ```
3. Edit `index.html`, then save your changes and upload them:
   ```
   git add index.html images/
   git commit -m "Add Gabriela Mistral's journey"
   git push -u origin add-mistral
   ```
4. On GitHub, click **Compare & pull request**. Someone checks the pull request and then merges it.
5. Before starting more work, get everyone else's latest changes:
   ```
   git checkout main
   git pull
   ```

If you'd rather not use the command line, GitHub Desktop (desktop.github.com) does the same steps with buttons. You can also edit `index.html` directly on github.com: click the pencil icon, and when you save, choose "Create a new branch".
