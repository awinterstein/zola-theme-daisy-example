+++
title = "Components"
description = "Information about the components supported by the Daisy theme."
date = "2025-03-30"
authors = ["Adrian Winterstein"]

[taxonomies]
tags=['Documentation']
+++

The Daisy theme adds certain [components](https://keats.github.io/tera/#components) that you can use in the markdown files of your website.

## Badges


The following badges with optional icon for info, success, warning and error messages exist in the theme:

{% <badge_info icon={true}> %}This is an info text.{% </badge_info> %}
{% <badge_success icon={true}> %}This is a success text.{% </badge_success> %}
{% <badge_warning icon={true}> %}This is a warning text.{% </badge_warning> %}
{% <badge_error icon={true}> %}This is an error text.{% </badge_error> %}

This is how they can be used in the markdown:

```jinja
{% raw %}{% <badge_info icon={true}> %}This is an info text.{% </badge_info> %}
{% <badge_success icon={true}> %}This is a success text.{% </badge_success> %}
{% <badge_warning icon={true}> %}This is a warning text.{% </badge_warning> %}
{% <badge_error icon={true}> %}This is an error text.{% </badge_error> %}{% endraw %}
```

Additionally, there are badges with the main colors of the selected color scheme:

{% <badge_primary> %}This is a badge with the primary theme color.{% </badge_primary> %}
{% <badge_secondary> %}This is a badge with the secondary theme color.{% </badge_secondary> %}
{% <badge_accent> %}This is a badge with the accent theme color.{% </badge_accent> %}
{% <badge_neutral> %}This is a badge with the neutral theme color.{% </badge_neutral> %}

This is how they can be used in the markdown:

```jinja
{% raw %}{% <badge_primary> %}This is a badge with the primary theme color.{% </badge_primary> %}
{% <badge_secondary> %}This is a badge with the secondary theme color.{% </badge_secondary> %}
{% <badge_accent> %}This is a badge with the accent theme color.{% </badge_accent> %}
{% <badge_neutral> %}This is a badge with the neutral theme color.{% </badge_neutral> %}{% endraw %}
```
