# Coffee Scanner architecture

Users photograph a coffee label to see its community rating, review it and save it to their profile.

These diagrams follow the [C4 model](https://c4model.com). The source is [`coffee-scanner.dsl`](./coffee-scanner.dsl). When the architecture changes, update the DSL and this file in the same pull request.

**Colors:** green is the user, blue is part of Coffee Scanner, gray is an outside system.

## Level 1: Context

```mermaid
flowchart TB
    user["<b>Coffee Drinker</b><br/>[Person]<br/>Scans, reviews and saves coffees"]
    scanner["<b>Coffee Scanner</b><br/>[Software System]<br/>Identifies coffees from label photos and shows ratings and reviews"]
    google["<b>Google Sign-In</b><br/>[External System]<br/>Confirms who the user is"]
    anthropic["<b>Anthropic API</b><br/>[External System]<br/>Reads label photos and returns structured coffee details"]

    user -->|"Scans labels, reviews and<br/>saves coffees using<br/>[HTTPS]"| scanner
    scanner -->|"Signs the user in with<br/>[OpenID Connect]"| google
    scanner -->|"Sends label photo to, gets<br/>coffee details from<br/>[JSON/HTTPS]"| anthropic

    classDef person fill:#1b6e3c,stroke:#0f4525,color:#ffffff
    classDef internal fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#6b6b6b,stroke:#4a4a4a,color:#ffffff
    class user person
    class scanner internal
    class google,anthropic external
```

## Level 2: Containers

```mermaid
flowchart TB
    user["<b>Coffee Drinker</b><br/>[Person]"]

    subgraph scanner["Coffee Scanner"]
        web["<b>Web App</b><br/>[React, TypeScript]<br/>Takes photos, shows coffees, reviews and profile. PWA."]
        api["<b>API</b><br/>[Node.js, Express, TypeScript]<br/>Handles scans, search, reviews and profiles. Checks AI output with Zod."]
        db[("<b>Database</b><br/>[PostgreSQL]<br/>Users, coffees, reviews,<br/>saved coffees")]
        photos["<b>Photo Storage</b><br/>[AWS S3]<br/>Label photos"]
    end

    google["<b>Google Sign-In</b><br/>[External System]"]
    anthropic["<b>Anthropic API</b><br/>[External System]"]

    user -->|"Scans labels, reviews and<br/>saves coffees using<br/>[HTTPS]"| web
    web -->|"Sends photos and<br/>requests data from<br/>[JSON/HTTPS]"| api
    web -->|"Signs the user in with<br/>[OpenID Connect]"| google
    api -->|"Reads from and writes to<br/>[SQL]"| db
    api -->|"Saves and loads<br/>label photos in<br/>[HTTPS]"| photos
    api -->|"Sends label photo to, gets<br/>coffee details from<br/>[JSON/HTTPS]"| anthropic

    classDef person fill:#1b6e3c,stroke:#0f4525,color:#ffffff
    classDef internal fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#6b6b6b,stroke:#4a4a4a,color:#ffffff
    class user person
    style scanner fill:none,stroke:#1168bd
    class web,api,db,photos internal
    class google,anthropic external
```

## How a scan works

1. The user takes a photo of a label, and the web app sends it to the API.
2. The API saves the photo and sends it to the Anthropic API with the expected format.
3. The API checks the returned JSON with Zod.
4. The API looks for the coffee in the database.
5. If it's found, the user sees its rating and reviews. If not, the user checks the scanned details and adds it as a new coffee.

## Decisions

- **One user role.** There are no admins or other roles.
- **Scanning needs no account.** Saving and reviewing need Google sign-in, which is the only sign-in method.
- **Only the API calls Anthropic,** so the key never reaches the browser.
- **Label photos are stored** in AWS S3.
- **The database starts empty.** Users add coffees by scanning them.
- **The web app is built with React.**
