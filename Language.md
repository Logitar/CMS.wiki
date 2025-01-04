ℹ️ Defines languages in which content can be translated (a content translation is called a "content locale").

## ⚙️ Properties

| Name      | Type    | Cardinality | Description                                                                                                     |
| --------- | ------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| IsDefault | Boolean | 1..1        | 🗝️ (true) 🚧                                                                                                    |
| Locale    | Locale  | 1..1        | 🗝️ 🚧 [CultureInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=net-9.0) |

## ❔ Questions

### ✅ Why define languages, instead of specifying a _CultureInfo_ when a content locale is saved?

If we can define languages, we can delete them or change their _CultureInfo_, which updates all associated content locales in a single operation.

### 🚧 Why is there always at least one language in the CMS?

❓

### 🚧 Which purposes does the default language serves?

❓

### 🚧 What happens to content locales when their associated language is deleted?

❓

## 🌐 Endpoints

| Status | Method | URL                            | Description                      |
| ------ | ------ | ------------------------------ | -------------------------------- |
| 0%     | DELETE | /api/languages/{id}            | Deletes a language.              |
| 75%     | GET    | /api/languages                 | Searches languages.              |
| 75%     | GET    | /api/languages/default         | Reads the default language.      |
| 75%     | GET    | /api/languages/locale:{locale} | Reads a language by locale code. |
| 75%     | GET    | /api/languages/{id}            | Reads a language by ID.          |
| 75%     | PATCH  | /api/languages/{id}            | Updates a language.              |
| 75%     | PATCH  | /api/languages/{id}/default    | Sets the default language.       |
| 75%     | POST   | /api/languages                 | Creates a new language.          |
| 75%     | PUT    | /api/languages/{id}            | Creates or replaces a language.  |
