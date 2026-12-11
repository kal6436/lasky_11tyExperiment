---
title: 8. Library of Sources
order: 8
---
Highly recommend reading from these publishers and authors, they were incredibly insightful into my own knowledge of this topic and just how easy it is to forget to include security with AI assistance. 

You can also find my entire source collection on Zotero [with this link](https://www.zotero.org/groups/6656794/vibevsfunction)

<div class="references">

{% for ref in reference -%}
- <a id="{{ ref.id }}"></a>{% if ref.authors != "" %}{{ ref.authors }}. {% endif %}[{{ ref.title }}]({{ ref.url }}).{% if ref.container != "" %} *{{ ref.container }}*.{% endif %}{% if ref.publisher != "" %} {{ ref.publisher }}.{% endif %}{% if ref.published != "" %} {{ ref.published }}.{% endif %}{% if ref.accessed != "" and ref.catalog != true %} Accessed {{ ref.accessed }}.{% endif %}
{% endfor %}

</div>