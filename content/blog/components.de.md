+++
title = "Components"
description = "Informationen über die vom Daisy-Theme unterstützten Components."
date = "2025-03-30"
authors = ["Adrian Winterstein"]

[taxonomies]
tags=['Documentation']
+++

Das Daisy-Theme enthält einige [Components](https://keats.github.io/tera/#components), die in den Markdown-Dateien für Zola verwendet werden können.

## Badges

Die folgenden Badges für Info-, Erfolgs-, Warnungs- oder Fehlermeldungen mit optionalem Icon existieren im Theme:

{% <badge_info icon={true}> %}Das ist ein Info-Text.{% </badge_info> %}
{% <badge_success icon={true}> %}Das ist ein Erfolgs-Text.{% </badge_success> %}
{% <badge_warning icon={true}> %}Das ist ein Warnungs-Text.{% </badge_warning> %}
{% <badge_error icon={true}> %}Das ist ein Fehler-Text.{% </badge_error> %}

So können sie im Markdown verwendet werden:

```jinja
{% raw %}{% <badge_info icon={true}> %}Das ist ein Info-Text.{% </badge_info> %}
{% <badge_success icon={true}> %}Das ist ein Erfolgs-Text.{% </badge_success> %}
{% <badge_warning icon={true}> %}Das ist ein Warnungs-Text.{% </badge_warning> %}
{% <badge_error icon={true}> %}Das ist ein Fehler-Text.{% </badge_error> %}{% endraw %}
```

Zusätzlich gibt es noch Badges in den Hauptfarben des jeweils gewählten Farbschemas:

{% <badge_primary> %}Das ist eine Badge mit der primären Farbe des Farbschemas.{% </badge_primary> %}
{% <badge_secondary> %}Das ist eine Badge mit der sekundären Farbe des Farbschemas.{% </badge_secondary> %}
{% <badge_accent> %}Das ist eine Badge mit der Akzentfarbe des Farbschemas.{% </badge_accent> %}
{% <badge_neutral> %}Das ist eine Badge mit der neutralen Farbe des Farbschemas.{% </badge_neutral> %}

So können sie im Markdown verwendet werden:

```jinja
{% raw %}{% <badge_primary> %}Das ist eine Badge mit der primären Farbe des Farbschemas.{% </badge_primary> %}
{% <badge_secondary> %}Das ist eine Badge mit der sekundären Farbe des Farbschemas.{% </badge_secondary> %}
{% <badge_accent> %}Das ist eine Badge mit der Akzentfarbe des Farbschemas.{% </badge_accent> %}
{% <badge_neutral> %}Das ist eine Badge mit der neutralen Farbe des Farbschemas.{% </badge_neutral> %}{% endraw %}
```
