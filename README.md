# gifted.

_Less stress. More giving._

gifted is a gift planning app for Christmas. It keeps track of who you're buying for, what you've got in mind, what you've bought and what's wrapped, all against a budget. It's a full-stack TypeScript project.

> The code is private. The screenshots use made-up data.

![The gifted dashboard](screenshots/dashboard.png)

## What it does

- **Dashboard:** the budget at a glance, gifts bought and still to wrap, and a gentle nudge about who's still to shop for
- **People:** everyone on the list, with search, groups and a budget each
- **Each person's page:** their gifts with cover photos, moving from Idea → Purchased → Wrapped
- **Gift Board:** a column per person. Drag gifts to reorder them or move them to someone else, filter by group, or hide columns. An evenness checker compares what the kids are getting.
- **Settings:** budgets, evenness tolerances, and export or import a backup
- **Welcome setup:** a quick first-time walkthrough

Amounts are in New Zealand dollars.

## Tech

| | |
|---|---|
| Client | React, TypeScript, Vite, React Router, TanStack Query, Tailwind CSS, dnd-kit, lucide icons |
| Server | Node.js, Express |
| Database | SQLite through Knex, with migrations and a seed |
| Auth | None yet: everyone using a server shares one set of plans |
| Tests | Vitest, React Testing Library and Supertest (116 tests) |

## Screenshots

| People | A person's gifts |
|---|---|
| ![People](screenshots/people.png) | ![A person's gifts](screenshots/person.png) |

| Gift Board | Settings |
|---|---|
| ![Gift Board](screenshots/board.png) | ![Settings](screenshots/settings.png) |

| Welcome setup | On a phone |
|---|---|
| ![Welcome setup](screenshots/welcome.png) | ![Dashboard on a phone](screenshots/phone-dashboard.png) ![A person's gifts on a phone](screenshots/phone-person.png) |

## How it's built

| Folder | What's in it |
|---|---|
| `client/` | The React app: a page per screen, components, the state store, API calls and pure logic (budget, stats, evenness) |
| `server/` | Express routes, request validation, Knex migrations, seeds and database functions |
| `models/` | Types shared by the app and the server (`Gift`, `Recipient`, `Settings`) |
| `shared/` | Logic both sides run: the gift ordering and status rules, so the screen and the database agree |

The app updates the screen as soon as something changes, then saves the change to the server in the background. If a save fails, a banner offers to reload what's saved.

### How a change flows through the app

Here's what happens when you mark a gift as Wrapped. Dotted lines show what happens when something goes wrong.

```mermaid
flowchart TD
  subgraph Browser["Browser (Vite, port 5173)"]
    Page["Page or component<br/>e.g. mark a gift wrapped"]
    Action["useGifted() action<br/>GiftedStore"]
    Reducer["Reducer<br/>screen updates now"]
    Queue["Save queue<br/>one request at a time"]
    Banner["Save failed banner<br/>offers 'Reload my plans'"]
    Client["API client<br/>superagent, /api/v1"]
  end

  subgraph Server["Server (Express, port 3000)"]
    Express["Express<br/>server.ts mounts routes"]
    Route["Route and validation<br/>routes/gifts.ts, validate.ts"]
    Errors["Error handler<br/>400, 409 or 500 as JSON"]
    Db["Database function<br/>Knex, server/db/gifts.ts"]
    Sqlite[("SQLite<br/>dev.sqlite3")]
  end

  Page --> Action
  Action --> Reducer
  Action --> Queue
  Queue -.-> Banner
  Queue --> Client
  Client -- "HTTP request, JSON body" --> Express
  Express --> Route
  Route -.-> Errors
  Route --> Db
  Db --> Sqlite
```

1. **The screen updates first.** The action passes the change to the reducer, so the page changes straight away, before anything reaches the server.
2. **Then the change is saved.** The same action adds a save to a queue that sends one request at a time, in order, so a quick run of changes can't reach the server out of order. In this example the API client sends `PATCH /api/v1/gifts/:id/status`.
3. **The server checks it and stores it.** Express routes the request, `validate.ts` checks the body, and a Knex function in `server/db/` writes it to SQLite. The rules in `shared/giftRules.ts` run on both sides, so the screen and the database agree on order and status.
4. **If a save fails**, a banner offers "Reload my plans", which fetches the saved copy from the server.

When the app first opens, `GiftedProvider` loads everything once with `GET /api/v1/plans`. After that, every change follows the flow above.


### Database

The migrations in `server/db/migrations/` create three tables in SQLite:

```mermaid
erDiagram
  RECIPIENTS ||--o{ GIFTS : "has (cascade delete)"
  RECIPIENTS {
    string id PK "app-made UUID"
    string name "required"
    string occasion "required"
    decimal budget "null = no limit"
    string group_name
    text notes
    timestamp created_at
    timestamp updated_at
  }
  GIFTS {
    string id PK "app-made UUID"
    string recipient_id FK "required"
    string name "required"
    decimal estimated_price "default 0"
    decimal actual_price "set when bought"
    text url
    text image_url "link or photo"
    text notes
    enum status "idea, purchased, wrapped"
    integer position "place in column"
    timestamp created_at
    timestamp updated_at
  }
  SETTINGS {
    integer id PK "always 1"
    string occasion "required"
    decimal overall_budget "default 0"
    integer dollar_tolerance "default 20"
    integer count_tolerance "default 1"
    enum compare "planned or spent"
    timestamp created_at
    timestamp updated_at
  }
```

- **Every gift belongs to one person.** Deleting a person deletes their gifts, and a gift can't be saved for someone who isn't on the list.
- **Settings is a single row** with `id` 1, because there's no login yet and everyone shares one set of settings.
- **Column names are snake_case.** `server/db/` converts them to the app's camelCase. Two are renamed because the app's names are reserved words in SQL: `group` is stored as `group_name`, and `order` as `position`.
- **Ids are text,** because the app makes its own UUIDs. That way a new person or gift shows up before the server replies.
- **Each person's gifts load quickly in order,** thanks to an index on (`recipient_id`, `position`).

### Gift status

Every gift moves between three statuses:

```mermaid
stateDiagram-v2
  [*] --> Idea: New gift
  Idea --> Purchased: Mark purchased (asks the price)
  Purchased --> Wrapped: Mark wrapped
  Wrapped --> Purchased: Unwrap
  Purchased --> Idea: Back to idea (clears the price)
  Idea --> [*]: Delete
  Purchased --> [*]: Delete
  Wrapped --> [*]: Delete
```

- **Price rules:** the rules are in `withStatus()` in `shared/giftRules.ts`, and the app and the server both use them.
  - Going back to Idea clears `actualPrice`.
  - Moving to Purchased or Wrapped uses the price given, otherwise the price already recorded, otherwise the estimate.
- **Buttons and the edit panel:** the buttons on a gift card only follow the arrows above. The edit panel and the API can set any status directly, including Idea straight to Wrapped.

### Person status

Nothing stores a person's status badge. It's worked out from their gifts each time the page draws. `statusFor()` in `RecipientProgressCard.tsx` runs these checks in order and stops at the first "yes":

```mermaid
flowchart TD
  A{"Spent more than budget?"} -- yes --> Over["Over budget"]
  A -- no --> B{"Planned more than budget?"}
  B -- yes --> Risk["At risk"]
  B -- no --> C{"Every gift wrapped?"}
  C -- yes --> Done["All wrapped"]
  C -- no --> D{"No gifts at all?"}
  D -- yes --> Empty["No gifts yet"]
  D -- no --> Progress["In progress"]
```

- **Spent** is the actual prices of Purchased and Wrapped gifts. **Planned** is Spent plus the estimates for gifts still at Idea. Both are worked out in `client/lib/budget.ts`.
- **Budget warnings come first.** A person whose gifts are all wrapped but who went over budget shows "Over budget".
- **A person with no budget** can't fail the first two checks.
- **"All wrapped" needs at least one gift.** A person with no gifts shows "No gifts yet" instead.


### Front-end state

- **The plans** (`recipients`, `gifts`, `settings`) live in one `useReducer` store. Components never change them directly: they call actions, which update the reducer and then queue a save.
- **The server copy** is loaded once with TanStack Query (key `['plans']`). "Reload my plans" refetches it and starts the store again from what the server has.
- **Worked-out values** such as budget totals, badges and the evenness check are recalculated from the plans on every render, never stored.
- **Screen state** such as open panels, form drafts and search text is ordinary component state. The browser's local storage only remembers that the welcome setup was seen.

Here's an update, from the click to the save:

```mermaid
sequenceDiagram
  participant Card as Gift card
  participant Store as GiftedStore
  participant Queue as Save queue
  participant API as Express API
  Card->>Store: setGiftStatus(id, "wrapped")
  Store->>Store: Reducer updates the screen
  Store->>Queue: Add the save
  Queue->>API: PATCH /api/v1/gifts/:id/status
  alt Saved
    API-->>Queue: 200 with the gift
  else Failed
    API-->>Queue: Error
    Queue-->>Store: saveFailed = true, so the banner shows
  end
```

### API

Everything is under `/api/v1`. Bodies are JSON in both directions. There's no login yet, so the API doesn't check who's calling.

#### Data shapes

These are the types in `models/`, and every response uses them.

```ts
Recipient {
  id: string
  name: string
  occasion: string
  budget: number | null
  group?: string
  notes?: string
}

Gift {
  id: string
  name: string
  recipientId: string
  estimatedPrice: number
  actualPrice: number | null
  status: 'idea' | 'purchased' | 'wrapped'
  order: number
  url?: string
  imageUrl?: string
  notes?: string
}

Settings {
  occasion: string
  overallBudget: number
  evenness: {
    dollarTolerance: number
    countTolerance: number
    compare: 'planned' | 'spent'
  }
}
```

#### Endpoints

| Method and path | Body | Success |
|---|---|---|
| `GET /plans` | none | 200 `{ recipients, gifts, settings }` |
| `PUT /plans` | `{ recipients, gifts, settings? }`, where every person and gift has an `id` | 200 with everything after the replace |
| `POST /recipients` | `name` and `occasion` required. `budget`, `group`, `notes` and `id` optional | 201 with the Recipient and a `Location` header |
| `PATCH /recipients/:id` | any recipient fields | 200 with the Recipient, or 404 |
| `DELETE /recipients/:id` | none | 204 (their gifts are deleted too), or 404 |
| `POST /gifts` | `name` and `recipientId` required. `estimatedPrice`, `actualPrice`, `status`, `url`, `imageUrl`, `notes` and `id` optional | 201 with the Gift and a `Location` header |
| `PATCH /gifts/:id` | any gift fields | 200 with the Gift, or 404 |
| `PATCH /gifts/:id/status` | `{ status, actualPrice? }` | 200 with the Gift, or 404 |
| `POST /gifts/:id/move` | `{ recipientId, index? }` | 204, or 404 |
| `GET /settings` | none | 200 with the Settings |
| `PATCH /settings` | any settings fields | 200 with the Settings |

#### Rules

The checks live in `server/routes/validate.ts`.

- **Partial updates:** a PATCH changes only the fields you send, including the fields inside `evenness`.
- **IDs:** the app usually sends its own `id` (a UUID). If there isn't one, the server makes one.
- **Text:** spaces at either end are trimmed, and required text can't be empty. The app sends `''` to clear an optional text field.
- **Money:** a number of 0 or more. `budget` and `actualPrice` can also be `null`.
- **New gifts:** start as an `idea` unless a status is sent, and go to the end of that person's column.
- **Status changes:** `idea` clears `actualPrice`. `purchased` and `wrapped` use the price sent, otherwise the gift's existing actual price, otherwise its estimate.
- **Moving gifts:** `index` is a whole number for the gift's place in the column. Leave it out to put the gift at the end. Both columns are renumbered.
- **Replacing everything:** `PUT /plans` happens in a single transaction. Any missing settings fall back to the defaults.
- **Size limit:** request bodies can be up to 10 MB, because uploaded cover photos travel as text.

#### Errors

Errors come back as `{ message }`, except a 404, which has no body.

| Status | When |
|---|---|
| 400 | The body didn't pass the checks (e.g. "name is required"), or `recipientId` isn't someone on the list |
| 404 | No person or gift has that id |
| 409 | That id is already used |
| 413 | The body is over 10 MB (usually a photo) |
| 500 | Anything else ("Something went wrong") |

