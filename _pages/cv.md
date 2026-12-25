---
layout: single
title: ""
permalink: /cv/
author_profile: false
classes: wide
---

<style>
.rapid-cv {
    max-width: 1400px;
    margin: 0 auto 50px;
    padding: 0 20px;
    text-align: center;
}

.rapid-cv h1 {
    font-size: 36px;
    color: #17324d;
    margin-bottom: 20px;
}

.rapid-cv h2 {
    font-size: 25px;
    color: #17324d;
    margin-bottom: 8px;
}

.rapid-cv p {
    font-size: 17px;
    line-height: 1.6;
    margin-bottom: 20px;
}

.cv-download {
    display: inline-block;
    background-color: #17324d;
    color: #ffffff !important;
    padding: 13px 25px;
    border-radius: 5px;
    text-decoration: none !important;
    font-size: 16px;
    font-weight: 600;
    margin: 15px 0 30px;
}

.cv-download:hover {
    background-color: #16849b;
}

.cv-preview {
    width: 100%;
    height: 1100px;
    border: 1px solid #dddddd;
    border-radius: 5px;
}

@media (max-width: 768px) {
    .cv-preview {
        height: 650px;
    }

    .rapid-cv h1 {
        font-size: 28px;
    }
}
</style>

<div class="rapid-cv">

    <h1>Curriculum Vitae</h1>

    <h2>Dr. Taher Deemyad</h2>

    <p>
        Assistant Professor of Mechanical Engineering<br>
        South Dakota Mines
    </p>

    <a class="cv-download"
       href="{{ '/files/Taher-Deemyad-CV.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer">
        <i class="fas fa-file-pdf"></i>
        Download Full Curriculum Vitae (PDF)
    </a>

    <iframe
        class="cv-preview"
        src="{{ '/files/Taher-Deemyad-CV.pdf' | relative_url }}"
        title="Curriculum Vitae of Dr. Taher Deemyad">
    </iframe>

</div>
