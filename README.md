# coffee-scanner-core

Coffee Scanner lets you photograph a coffee label to see the coffee's community rating, review it and save it to your profile.

The API sends the photo to the Anthropic API, which reads the label and returns the coffee's details. If the coffee isn't in the database yet, you check the details and add it.

## Stack

- **Web app:** React, TypeScript, installable as a PWA
- **API:** Node.js, Express, TypeScript, with Zod to check AI output
- **Data:** PostgreSQL for data, AWS S3 for label photos
- **Sign-in:** Google, needed only to review and save coffees

## Architecture

See [docs/architecture](docs/architecture/README.md) for the C4 diagrams, how a scan works and key decisions.
