# React Components

`nbb-stats/react` provides optional presentation components for normalized NBB-Stats data. They never instantiate the client and never make network requests.

## Install and import

React 18 or newer is an optional peer dependency:

```sh
npm install nbb-stats react
```

Import components and the packaged stylesheet separately:

```tsx
import {
  CupBracket,
  GameCard,
  GameList,
  ProgressiveGameList,
  StandingsBarChart,
  StandingsHistoryChart,
  StandingsPanel,
  StandingsTable,
} from "nbb-stats/react";

import "nbb-stats/react/styles.css";
```

The stylesheet is listed as a package side effect, so bundlers retain it when imported.

## Client boundaries in React frameworks

Several components use state and effects. In React Server Component frameworks such as Next.js App Router, import them through a Client Component:

```tsx
"use client";

export {
  CupBracket,
  ProgressiveGameList,
  StandingsHistoryChart,
  StandingsPanel,
} from "nbb-stats/react";
```

Fetch the data in server code, then pass serializable models into that client boundary.

## Localization

Every component with interface copy accepts:

```ts
type NbbLocale = "en" | "nl";
```

English is the default:

```tsx
<ProgressiveGameList games={games} locale="nl" />
```

Localization changes component labels and uses `en-GB` or `nl-NL` date formatting. Game times are rendered in `Europe/Amsterdam`. Team and competition names remain the source-provided content.

## Team and game links

The game components accept resolver callbacks instead of depending on a router:

```tsx
<ProgressiveGameList
  games={games}
  gameHref={(game) => `/games/${game.season}/${game.id}`}
  teamHref={(team, game) =>
    `/teams/${game?.season}/${team.clubId}/${team.id}`
  }
/>
```

Return `undefined` to render a non-link element. This works with plain anchors in Next.js, Remix, React Router, and other frameworks without a framework dependency in NBB-Stats.

## `GameCard`

```tsx
<GameCard
  game={game}
  locale="en"
  gameHref={(value) => `/games/${value.id}`}
  teamHref={(team) => `/teams/${team.id}`}
/>
```

Props:

| Prop | Type | Default | Purpose |
| --- | --- | --- | --- |
| `game` | `NbbGame` | required | Normalized game to display |
| `locale` | `"en" \| "nl"` | `"en"` | UI labels and date formatting |
| `gameHref` | `(game) => string \| undefined` | unset | Makes the card link to game details |
| `teamHref` | `(team, game?) => string \| undefined` | unset | Makes each team link independently |

The card displays:

- date and final/upcoming state;
- team logos or generated initials;
- score or scheduled time;
- venue and city;
- a detail arrow when a game URL exists.

## `GameList`

```tsx
<GameList
  games={games}
  empty={<p>The schedule is not available yet.</p>}
/>
```

`GameListProps` extends the card props with:

| Prop | Type | Purpose |
| --- | --- | --- |
| `games` | `NbbGame[]` | ordered list to render |
| `empty` | `ReactNode?` | custom empty state |

Without `empty`, the component uses localized default text.

## `ProgressiveGameList`

```tsx
<ProgressiveGameList
  games={games}
  initialCount={3}
  nextCount={7}
  locale="nl"
/>
```

Props extend `GameListProps`:

| Prop | Type | Default | Purpose |
| --- | --- | --- | --- |
| `initialCount` | `number` | `3` | first number of visible games |
| `nextCount` | `number` | `7` | second visibility step before all |

The control progresses from the initial subset, to the second subset, to all games, then back to the initial subset. The visible count resets when the games array changes.

Sort `games` before passing it; the component preserves the supplied order.

## Standings components

All three standings components share `StandingsProps`:

```ts
type StandingsProps = {
  standings: NbbStandings;
  locale?: "en" | "nl";
  highlightTeamId?: number;
  teamHref?: (
    entry: NbbStandingEntry,
    standings: NbbStandings,
  ) => string | undefined;
};
```

### `StandingsTable`

```tsx
<StandingsTable
  standings={standings}
  highlightTeamId={251}
  teamHref={(entry) => `/teams/${entry.teamId}`}
/>
```

Columns include position, team, games played, W-L-D, competition points, points for, points against, and difference. Optional records render as a dash.

### `StandingsBarChart`

```tsx
<StandingsBarChart
  standings={standings}
  highlightTeamId={251}
/>
```

Displays a proportional horizontal points bar for every entry. The highest non-negative points total defines 100%.

### `StandingsPanel`

```tsx
<StandingsPanel
  standings={standings}
  locale="nl"
  highlightTeamId={251}
/>
```

Renders `StandingsTable` and `StandingsBarChart` together in the responsive panel layout.

## `StandingsHistoryChart`

The history chart animates prepared position snapshots:

```tsx
<StandingsHistoryChart
  history={{
    dates: ["2026-09-13", "2026-09-20", "2026-09-27"],
    series: [
      {
        name: "Punch MSE 1",
        teamId: 251,
        positions: [4, 2, 1],
      },
      {
        name: "DAS MSE 1",
        teamId: 1709,
        positions: [1, 1, 2],
      },
    ],
  }}
  highlightTeamId={251}
  frameDurationMs={650}
  locale="en"
/>
```

Props:

| Prop | Type | Default | Purpose |
| --- | --- | --- | --- |
| `history` | `NbbStandingsHistory` | required | dates and parallel position arrays |
| `locale` | `NbbLocale` | `"en"` | control labels |
| `highlightTeamId` | `number?` | unset | emphasizes one series |
| `frameDurationMs` | `number` | `650` | animation delay between frames |

Features:

- play, pause, reset, and range controls;
- one frame per supplied date;
- SVG tooltips for team, date, and position;
- hover-to-emphasize chart series;
- responsive SVG view box;
- automatic chart height based on team count.

The client does not scrape the source HTML graph. Use `standingsWithHistory()` to create these snapshots from cached JSON, or pass data prepared by your own pipeline.

## `CupBracket`

Prepare stages with `cupTournament()`, `groupCupStages()`, or construct `NbbCupStage[]` directly:

```tsx
<CupBracket
  stages={stages}
  teamId={251}
  locale="nl"
  gameHref={(game) => `/games/${game.id}`}
  teamHref={(team) => `/teams/${team.id}`}
/>
```

Props:

| Prop | Type | Default | Purpose |
| --- | --- | --- | --- |
| `stages` | `NbbCupStage[]` | required | ordered stage data |
| `teamId` | `number?` | unset | highlights a team and selects its first stage |
| `locale` | `NbbLocale` | `"en"` | labels and stage names |
| `gameHref` | `(game) => string \| undefined` | unset | game links |
| `teamHref` | `(team, game?) => string \| undefined` | unset | team links |

The component:

- displays stage buttons instead of a sideways-scrolling full bracket;
- provides previous/next stage navigation;
- shows every game in the selected stage;
- combines repeated games between the same teams into one tie;
- sums scores across multi-leg ties;
- marks a winner only after every game in the tie is complete;
- keeps stages after the highlighted team's elimination visible.

Known stage keys receive English and Dutch labels. Unknown stage names use the source name.

## Styling and dark mode

The included CSS follows either dark-mode selector:

```html
<html class="dark">
```

```html
<html data-theme="dark">
```

Override variables in application CSS after importing the package stylesheet:

```css
:root {
  --nbb-accent: #c72e0c;
  --nbb-radius: 0.5rem;
  --nbb-card: #ffffff;
}

[data-theme="dark"] {
  --nbb-accent: #f0522d;
  --nbb-card: #17110f;
}
```

Available variables:

| Variable | Role |
| --- | --- |
| `--nbb-bg` | surrounding/background color token |
| `--nbb-card` | component surface |
| `--nbb-ink` | primary text and strong UI color |
| `--nbb-muted` | secondary text |
| `--nbb-soft` | muted surface |
| `--nbb-border` | borders and grid lines |
| `--nbb-accent` | selected and highlighted elements |
| `--nbb-accent-contrast` | text on the accent |
| `--nbb-radius` | component corner radius |
| `--nbb-shadow` | hover/elevation shadow |

The component layouts avoid internal scrolling containers. Responsive rules reduce wide standings columns and adapt cards for narrow screens.

## Data flow recommendation

```mermaid
flowchart LR
    A[Server route or loader] -->|NBBStats + shared cache| B[Normalized data]
    B -->|serialize props| C[React client boundary]
    C --> D[nbb-stats/react]
```

This keeps all upstream traffic policy on the server while preserving interactive charts, progressive lists, and brackets in the browser.
