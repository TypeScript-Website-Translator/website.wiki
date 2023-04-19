The application consists of 4 main screens:

## 1. The "Folder Selector" screen

- The "Folder Selector" screen is displayed as soon as the user lands on the website.
- The user is invited to pick a folder on his local machine to continue. The folder should be the cloned fork of the [TypeScript-Website-Localizations](https://github.com/microsoft/TypeScript-Website-Localizations) repo.
- The selected folder is searched for well known translation files. If they cannot be found, the folder is considered as invalid, a warning is shown, and the user has to select a different folder.
- The user cannot proceed any further unless a valid folder is chosen.

![image](https://user-images.githubusercontent.com/17651422/233121883-5d75a3a5-9d21-4525-beb1-83a22cf44156.png)
_Not quite what I have in mind but close enough._

## 2. The "Dashboard" screen

- Allows to see the different files of the selected folder.
- Allows to see the translation progress of said files.
- Allows to see the priority of said files.
- Selecting a file opens it inside of the string editor ("Editor" screen).

![image](https://user-images.githubusercontent.com/17651422/233121315-2d4422ef-fc2c-495d-91e9-fe61f51dc240.png)

## 3. The "Editor" screen

- Allows to see the translated and untranslated strings in a file.
- Allows to add or edit the translation of that file.
- Shows progress of the translation of that file.
- Shows similar sources strings and corresponding translations.
- Shows the words in the glossary appearing in the source string and their translation.
- Possibility to pick a different file to edit from within the breadcrumbs.
- Possibility to go back to the dashboard.

![image](https://user-images.githubusercontent.com/17651422/233121135-20e37a3f-9dee-4d4d-a169-688e878f894d.png)

## 4. The "Glossary Editor" screen

- The glossary is shared accross all files and is also avaiable in limited read-only mode in the string editor ("Editor" screen).
- Allows to view the words in the glossary, the source and its translation.
- Allows to add new entries to the glossary.
- Allows to remove entries from the glossary.
- Allows to edit existing entries in the glossary.

![image](https://user-images.githubusercontent.com/17651422/233121716-7e83147e-e42b-4db9-a825-8d54bc2b1b2d.png)
_This is the old Transifex UI, so can't take a screenshot of the full page, but that's what it used to look like._