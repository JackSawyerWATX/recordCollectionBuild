# Record Collection Build

A small JavaScript starter project for storing and updating a record collection.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Security](#security)
- [How to Contribute?](#how-to-contribute)
- [What's Next?](#whats-next)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

## About

This project keeps a small collection of albums in a JavaScript object. Each record is keyed by an ID and can include an album title, artist, and list of tracks. The `updateRecords` function updates a record's properties.

## Features

- Stores album records in an in-memory JavaScript object.
- Deletes a property when `updateRecords` receives an empty string as its value.
- Sets album properties such as `albumTitle` or `artist`.
- Adds a track to a record's `tracks` array, creating the array if needed.
- Logs the initial collection when the script runs.

## Tech Stack

- JavaScript
- Node.js (optional, for running the script from a terminal)

## Architecture

The application is currently a single file, [script.js](./script.js). It defines the `recordCollection` object and the `updateRecords(records, id, prop, value)` function. The data exists only in memory; updates are not saved to a file or database.

`updateRecords` expects `id` to identify a record already present in the provided object. For the `tracks` property, a non-empty value is appended to the array. For other properties, a non-empty value replaces or sets the property. Passing an empty string deletes the specified property.

## Project Structure

```text
recordCollectionBuild/
├── README.md
└── script.js
```

## Getting Started

No package installation is required.

1. Open `script.js` in a JavaScript editor.
2. To print the initial collection with Node.js, run:

   ```sh
   node script.js
   ```

3. To try an update, call `updateRecords` in the same JavaScript runtime after the function and collection have been defined. For example:

   ```js
   updateRecords(recordCollection, 2548, 'tracks', 'Wanted Dead or Alive');
   ```

The function returns the updated records object.

## Configuration

Edit the `recordCollection` object in `script.js` to add or change records. Each record uses its ID as the key and may contain `albumTitle`, `artist`, and `tracks` properties.

## Security

This script operates on local, in-memory sample data. It does not currently make network requests, handle credentials, or persist data.

## How to Contribute?

Contributions can be made by editing `script.js` or improving this documentation. Keep changes focused, and verify any behavior changes by running the script and checking the resulting collection.

## What's Next?

Possible future improvements include exporting the function for reuse, adding input validation, and saving collection changes between runs.

## License

No license is currently specified.

## Acknowledgements

Built with plain JavaScript and no external dependencies.

## Author

Jack Sawyer
