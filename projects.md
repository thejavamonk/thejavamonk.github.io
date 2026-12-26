---
layout: default
title: Projects
description: "Research projects by Praveen Kumar on improving mathematical reasoning in large language models, using retrieval-augmented generation (RAG) and multi-agent collaboration."
permalink: /projects/
---

<div class="site-section site-section-last">
	<div class="wrapper"> 
		<header class="post-header">
			<h1>{{ page.title }}</h1>
		</header>
			<ul class="project-list">
	          {% for project in site.categories['project'] %} 
	          {% include project.html heading="h2" %}
	          {% endfor %}
	        </ul>
    </div>
</div>
