# Marem — WordPress theme

A custom WordPress theme built for the Marem website. The design started as a static Tilda export; the theme turns it into a proper WordPress site with editable content.

![WordPress](https://img.shields.io/badge/WordPress-theme-21759B?style=flat-square&logo=wordpress&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=flat-square&logo=php&logoColor=white)

## What's inside

- Three custom post types: **Team**, **Media**, **Multimedia**
- Three include files that render those post types: `includs/members.php`, `includs/media.php`, `includs/mults.php`
- Navigation built with native WordPress menus and registered in `functions.php`
- JS and favicon enqueued from `functions.php`
- Page templates: `custom-page.php`, `category.php`, `page.php`, `single.php`, `404.php`, `search.php`
- CSS inherited from the original Tilda export and kept as-is

## Install

1. Copy the folder to `wp-content/themes/marem`
2. Activate it under **Appearance → Themes**
3. Create the Team / Media / Multimedia entries and assign the menu under **Appearance → Menus**

## Structure

```
header.php / footer.php    shared layout
functions.php              menus, enqueues, post types
includs/                   renderers for custom post types
css/                       Tilda-exported styles + theme styles
images/                    theme assets
```

## Notes

- The Tilda CSS is intentionally left untouched to keep the original design pixel-identical
