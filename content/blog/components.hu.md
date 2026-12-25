+++
title = "Komponensek"
description = "Tájékoztató a Daisy használatával elérhető komponensekről."
date = "2025-04-25"
authors = ["Adrian Winterstein", "Seres Dániel"]

[taxonomies]
tags=['Documentation']
+++

A Daisy az alábbi [komponensek](https://keats.github.io/tera/#components) beszúrását támogatja, amelyek később a Zola által feldolgozásra kerülnek a markdown-fájlokkal együtt.

## Kitűzők

A téma különböző formátumú üzenetek megjelenítését teszi lehetővé. Ezeknél az ikon opcionális. A formátumok a következők lehetnek: információközlés, sikeres kimenetről tájékoztatás, figyelmeztetés, hibáról tájékoztatás. Ezek megjelenítve:

{% <badge_info icon={true}> %}Így néz ki az információközlés.{% </badge_info> %}
{% <badge_success icon={true}> %}Így néz ki a sikeres kimenetről tájékoztatás.{% </badge_success> %}
{% <badge_warning icon={true}> %}Így néz ki a figyelmeztetés.{% </badge_warning> %}
{% <badge_error icon={true}> %}Így néz ki a hibáról tájékoztatás.{% </badge_error> %}

Az egyes üzenetek markdownban a következő módon írhatók le:

```jinja
{% raw %}{% <badge_info icon={true}> %}Így néz ki az információközlés.{% </badge_info> %}
{% <badge_success icon={true}> %}Így néz ki a sikeres kimenetről tájékoztatás.{% </badge_success> %}
{% <badge_warning icon={true}> %}Így néz ki a figyelmeztetés.{% </badge_warning> %}
{% <badge_error icon={true}> %}Így néz ki a hibáról tájékoztatás.{% </badge_error> %}{% endraw %}
```

Ezeken túl a használatban lévő színséma színei is rendelkezésre állnak. A fenti címsorban található témaválasztó segítségével előnézetet kaphatsz a színekről. Egy adott színsémához a következő színek társulnak:

{% <badge_primary> %}Így néz ki egy szövegbuborék az elsődleges témaszínekkel.{% </badge_primary> %}
{% <badge_secondary> %}Így néz ki egy szövegbuborék a másodlagos témaszínekkel.{% </badge_secondary> %}
{% <badge_accent> %}Így néz ki a hangsúlyos színezésű szövegbuborék.{% </badge_accent> %}
{% <badge_neutral> %}Így néz ki a semleges színezésű szövegbuborék.{% </badge_neutral> %}

Az egyes üzenetek markdownban a következő módon írhatók le:

```jinja
{% raw %}{% <badge_primary> %}Így néz ki egy szövegbuborék az elsődleges témaszínekkel.{% </badge_primary> %}
{% <badge_secondary> %}Így néz ki egy szövegbuborék a másodlagos témaszínekkel.{% </badge_secondary> %}
{% <badge_accent> %}Így néz ki a hangsúlyos színezésű szövegbuborék.{% </badge_accent> %}
{% <badge_neutral> %}Így néz ki a semleges színezésű szövegbuborék.{% </badge_neutral> %}{% endraw %}
```
