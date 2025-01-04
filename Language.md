Définit dans quelles langues les contenus peuvent être traduits.

## Propriétés

* **IsDefault.** Il y a toujours une et une seule langue par défaut dans le CMS.
  * Pourquoi ❓
  * À quoi cela sert-il❓
* **Locale.** La _CultureInfo_ de la langue. Unique🗝️

## Questions ❓

### ✅ Pourquoi définir des langues, plutôt que de spécifier une _CultureInfo_ quand on enregistre une traduction de contenu ?

Si on peut définir des langues, on peut donc supprimer des langues ou changer la _CultureInfo_ d'une langue, ce qui permet de mettre à jour toutes les traductions de contenus en une seule opération.
