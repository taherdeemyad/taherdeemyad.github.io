---
layout: single
title: ""
permalink: /
author_profile: false
classes: wide
description: "RAPID Lab at South Dakota Mines, directed by Dr. Taher Deemyad, focuses on robotics, autonomy, perception, and intelligent design."
---

<style>
.rapid-home {
    max-width: 1500px;
    margin: 20px auto 50px;
    padding: 0 20px;
}

.rapid-slideshow {
    position: relative;
    width: 100%;
    height: clamp(250px, 65vh, 750px);
    overflow: hidden;
    background: #ffffff;
    border-radius: 6px;
}

.rapid-slide {
    position: absolute;
    inset: 0;
    opacity: 0;
    transition: opacity 1.2s ease-in-out;
}

.rapid-slide.active {
    opacity: 1;
}

.rapid-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.rapid-prev,
.rapid-next {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0,0,0,0.35);
    color: white;
    border: none;
    padding: 14px 18px;
    font-size: 26px;
    cursor: pointer;
    z-index: 10;
    border-radius: 4px;
}

.rapid-prev {
    left: 15px;
}

.rapid-next {
    right: 15px;
}

.rapid-prev:hover,
.rapid-next:hover {
    background: rgba(0,0,0,0.7);
}

.rapid-dots {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 10px;
    z-index: 10;
}

.rapid-dot {
    width: 12px;
    height: 12px;
    padding: 0;
    border: none;
    border-radius: 50%;
    background: rgba(180,180,180,0.7);
    cursor: pointer;
}

.rapid-dot.active {
    background: white;
}

.rapid-slideshow button[hidden],
.rapid-dots[hidden] {
    display: none;
}

@media (max-width: 650px) {
    .rapid-home {
        padding: 0 10px;
    }

    .rapid-slideshow {
        height: 40vh;
    }

    .rapid-prev,
    .rapid-next {
        padding: 8px 12px;
        font-size: 20px;
    }
}

@media (prefers-reduced-motion: reduce) {
    .rapid-slide {
        transition: none;
    }
}
</style>

<div class="rapid-home">

    <div class="rapid-slideshow" id="rapidSlideshow">

        <button class="rapid-prev"
                aria-label="Previous image"
                hidden>&#10094;</button>

        <button class="rapid-next"
                aria-label="Next image"
                hidden>&#10095;</button>

        <div class="rapid-dots" hidden></div>

    </div>

</div>

<script>
(function () {

    const imageFiles = [
        {% assign home_images = site.static_files | sort: "path" %}
        {% for image in home_images %}
            {% if image.path contains '/images/home/' %}
                {% assign ext = image.extname | downcase %}
                {% if ext == '.jpg' or ext == '.jpeg' or ext == '.png' or ext == '.webp' %}
                    "{{ image.path | relative_url }}",
                {% endif %}
            {% endif %}
        {% endfor %}
    ];

    const slideshow = document.getElementById("rapidSlideshow");
    const dotsContainer = slideshow.querySelector(".rapid-dots");
    const prev = slideshow.querySelector(".rapid-prev");
    const next = slideshow.querySelector(".rapid-next");

    let current = 0;
    let timer;
    const slides = [];
    const dots = [];

    if (imageFiles.length === 0) return;

    imageFiles.forEach((file, index) => {

        const slide = document.createElement("div");
        slide.className = "rapid-slide";

        const image = document.createElement("img");
        image.src = file;
        image.alt = "RAPID Lab research photograph " + (index + 1);

        slide.appendChild(image);
        slideshow.appendChild(slide);
        slides.push(slide);

        const dot = document.createElement("button");
        dot.className = "rapid-dot";
        dot.setAttribute("aria-label", "Show image " + (index + 1));

        dot.addEventListener("click", function () {
            showSlide(index);
            restartTimer();
        });

        dotsContainer.appendChild(dot);
        dots.push(dot);

    });

    function showSlide(index) {

        current = (index + slides.length) % slides.length;

        slides.forEach((slide, i) => {
            slide.classList.toggle("active", i === current);
            slide.setAttribute("aria-hidden", i !== current);
        });

        dots.forEach((dot, i) => {
            dot.classList.toggle("active", i === current);
        });

    }

    function restartTimer() {

        clearInterval(timer);

        if (slides.length > 1 &&
            !window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
            timer = setInterval(function () {
                showSlide(current + 1);
            }, 5000);
        }

    }

    prev.addEventListener("click", function () {
        showSlide(current - 1);
        restartTimer();
    });

    next.addEventListener("click", function () {
        showSlide(current + 1);
        restartTimer();
    });

    showSlide(0);

    if (slides.length > 1) {
        prev.hidden = false;
        next.hidden = false;
        dotsContainer.hidden = false;
        restartTimer();
    }

})();
</script>
