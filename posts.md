---
layout: page
title: Posts
permalink: /posts/
---

<div class="home">

    <p>These are my non-link posts</p>

    <ul class="archive-list">
        {% for post in site.categories['post'] %}
        <li>
            <span class="time">{{ post.date | date: "%Y-%m-%d" }}</span>
            <span class="title">
                <a class="archive-link" href="{{ post.url | prepend: site.baseurl }}">{% if post.link %}&#8594;{% else %}&#9734;{% endif %} {{ post.title }}</a>
            </span>
            <span class="time mobile"><br/>({{ post.date | date: "%b %-d, %Y" }})</span>
        </li>
        {% endfor %}
    </ul>

</div>
