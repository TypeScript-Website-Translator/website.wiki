This file describes the current translation process for the TypeScript Website repository.

## Steps

1. Fork the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.
2. Clone your fork of the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.
3. Install the dependencies by running the `yarn` command.
4. Pull the source strings (in English) from the main website repository by running the `yarn pull-en` command.
5. Copy the files in English in the corresponding folder for tha language you are translating.<br>
E.g. [/packages/documentation/copy/en/reference/JSX.md](https://github.com/microsoft/TypeScript-website/blob/master/packages/documentation/copy/en/reference/JSX.md) becomes [/packages/documentation/copy/id/reference/JSX.md](https://github.com/microsoft/TypeScript-website/blob/master/packages/documentation/copy/id/reference/JSX.md) for Indonesian.
6. Translate the content of the copied file.
7. Commit and push your changes.
8. Create a pull-request against the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.

## Shortcomings

- New files must be copied in the right place when being translated<br>
_It's easy to copy the new file in the wrong place, and not see it until you get your PR rejected._
- When translating a file, it's easy to break it<br>
_Either by omitting a quote or coma or omitting to escape that needs to be._
- There is no easy way to keep the translation in sync with the sources<br>
_You aren't notified when a string changes in the sources, when new strings are added and need to be translated._
- You can't (or at least don't want to) submit a file that is only halfway translated<br>
_This leads to people giving up on translation (since the file ios too bid to translate at once), or big PRs that are hard to review_
- It's hard to stay consistent throughout the handbook and use the same translation everytime<br>
_Unless every translator is carefull and checks what words the other translators have already used, which is rarely the case_
- There is no easy way to see what's left to translate or what priority is it<br>
_You have to manually check the translated file, see if there are empty lines, or lines still in English; have to find the readme's explaining what files to translate in priority; hard to see the progress in the translation_
- It's hard to add new languages, find translators and maintainers<br>
- It's hard to collaborate<br>
_You can't edit the PRs of other ppl, even if it's to fix a typo in a single word, you have to request changes everytime, adding some back and forth_

## Goal of this project

This projects aims to simplify steps 5 & 6 of the list above and some of the shortcomings mentionned previously.