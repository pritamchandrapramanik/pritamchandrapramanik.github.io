

---

layout: default

title: Wall

permalink: /wall/

nav: true

nav_order: 5

---

<style>

.wall-container {

    max-width: 750px;

    margin: 25px auto;

}

.wall-post {

    background: #ffffff;

    border-radius: 12px;

    padding: 20px;

    margin-bottom: 25px;

    box-shadow: 0 2px 8px rgba(0,0,0,0.12);

}

.wall-header {

    display: flex;

    align-items: center;

    gap: 12px;

    margin-bottom: 15px;

}

.wall-avatar {

    width: 50px;

    height: 50px;

    border-radius: 50%;

    object-fit: cover;

}

.wall-name {

    font-size: 17px;

    font-weight: 700;

}

.wall-date, .wall-location {

    color: #666666;

    font-size: 13px;

}

.wall-gallery {

    display: grid;

    grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));

    gap: 8px;

    margin-top: 15px;

}

.wall-gallery figure {

    margin: 0;

}

.wall-gallery img {

    width: 100%;

    border-radius: 6px;

    display: block;

}

.wall-gallery figcaption {

    font-size: 13px;

    text-align: center;

    color: #666666;

    padding: 5px;

}

</style>

<div class="wall-container">

{% assign posts = site.wall | sort: "date" | reverse %}

{% for post in posts %}

<article class="wall-post">

    <div class="wall-header">

        <img class="wall-avatar"

             src="{{ '/assets/img/profile.jpg' | relative_url }}"

             alt="Profile photograph">

        <div>

            <div class="wall-name">

                Pritam Chandra Pramanik

            </div>

            <div class="wall-date">

                {{ post.date | date: "%d %B %Y" }}

            </div>

            {% if post.location and post.location != "" %}

            <div class="wall-location">

                📍 {{ post.location }}

            </div>

            {% endif %}

        </div>

    </div>

    <div class="wall-content">

        {{ post.content | markdownify }}

    </div>

    {% if post.photos and post.photos.size > 0 %}

    <div class="wall-gallery">

        {% for photo in post.photos %}

        <figure>

            <a href="{{ photo.image | relative_url }}"

               target="_blank" rel="noopener">

                <img src="{{ photo.image | relative_url }}"

                     alt="{{ photo.caption | default: 'Post photograph' | escape }}"

                     loading="lazy">

            </a>

            {% if photo.caption %}

            <figcaption>{{ photo.caption }}</figcaption>

            {% endif %}

        </figure>

        {% endfor %}

    </div>

    {% endif %}

</article>

{% endfor %}

</div>
