---
name: October CMS design rules
description: October CMS design edit rules. Use when editing October CMS source from Design Mode or for design changes in that stack.
trigger: manual
---
# October CMS: Design Mode edit rules

October CMS theme. Pages, layouts and partials are .htm files: an INI settings section, an optional PHP section and the Twig markup, separated by ==.
Edit only the markup section for design changes; keep the settings (url, layout) and PHP sections intact.
Partials are used with {% partial "name" %}. Plugin components render their own default partials: override them in the theme partials folder.
