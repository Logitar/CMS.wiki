Définit dans quelles langues les contenus peuvent être traduits.

## ⚙️ Propriétés

| Name | Type | Cardinality | Description |
| --- | --- | --- | --- |
| IsDefault | Boolean | 1..1 | 🗝️ (true) 🚧 |
| Locale | Locale | 1..1 | 🗝️ 🚧 [CultureInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=net-9.0) |

## ❔ Questions

### ✅ Pourquoi définir des langues, plutôt que de spécifier une _CultureInfo_ quand on enregistre une traduction de contenu ?

Si on peut définir des langues, on peut donc supprimer des langues ou changer la _CultureInfo_ d'une langue, ce qui permet de mettre à jour toutes les traductions de contenus en une seule opération.

### 🚧 Pourquoi y a-t-il toujours au moins une langue dans le CMS ?

❓

### 🚧 À quoi sert le concept de langue par défaut ?

❓
