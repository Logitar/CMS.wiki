ℹ️ Defines languages in which content can be translated (a content translation is called a "content locale").

## ⚙️ Properties

| Name      | Type    | Cardinality | Description                                                                                                     |
| --------- | ------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| IsDefault | Boolean | 1..1        | 🗝️ (true) 🚧                                                                                                    |
| Locale    | Locale  | 1..1        | 🗝️ 🚧 [CultureInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=net-9.0) |

## ❔ Questions

### ✅ Why define languages, instead of specifying a _CultureInfo_ when a content locale is saved?

If we can define languages, we can delete them or change their _CultureInfo_, which updates all associated content locales in a single operation.

### 🚧 Where is there always at least one language in the CMS?

❓

### 🚧 Which purposes does the default language serves?

❓

### 🚧 What happens to content locales when their associated language is deleted?

❓

## 🌐 Endpoints

| Status | Method | URL                            | Description                      |
| ------ | ------ | ------------------------------ | -------------------------------- |
| 🚧     | DELETE | /api/languages/{id}            | Deletes a language.              |
| 🚧     | GET    | /api/languages                 | Searches languages.              |
| 🚧     | GET    | /api/languages/default         | Reads the default language.      |
| 🚧     | GET    | /api/languages/locale:{locale} | Reads a language by locale code. |
| 🚧     | GET    | /api/languages/{id}            | Reads a language by ID.          |
| 🚧     | PATCH  | /api/languages/{id}            | Updates a language.              |
| 🚧     | PATCH  | /api/languages/{id}/default    | Sets the default language.       |
| 🚧     | POST   | /api/languages                 | Creates a new language.          |
| 🚧     | PUT    | /api/languages/{id}            | Creates or replaces a language.  |
