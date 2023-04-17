This file describes the current translation process for the TypeScrip Website repository.

**Steps:**

1. Fork the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.
2. Clone your fork of the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.
3. Install the dependencies by running the `yarn` command.
4. Pull the source strings (in English) from the main website repository by running the `yarn pull-en` command.
5. Copy the files in English in the corresponding folder for tha language you are translating.<br>
E.g. [/packages/documentation/copy/en/reference/JSX.md](https://github.com/microsoft/TypeScript-website/blob/master/packages/documentation/copy/en/reference/JSX.md) becomes [/packages/documentation/copy/id/reference/JSX.md](https://github.com/microsoft/TypeScript-website/blob/master/packages/documentation/copy/id/reference/JSX.md) for Indonesian.
6. Translate the content of the copied file.
7. Commit and push your changes.
8. Create a pull-request against the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.

This projects aims to simplify steps 5 & 6 of the list above. 