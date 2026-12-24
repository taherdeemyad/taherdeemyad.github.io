---
layout: single
title: ""
permalink: /people/
author_profile: false
classes: wide
---

<style>

/* ========================================
   FACULTY SECTION
   ======================================== */

.rapid-faculty-section {
  max-width: 1500px;
  margin: 0 auto 60px;
}

.rapid-faculty-heading {
  margin-bottom: 25px;
  padding-bottom: 15px;
  border-bottom: 2px solid #dce3e9;
}

.rapid-faculty-grid {
  display: grid;
  grid-template-columns: 210px 270px minmax(0, 1fr);
  column-gap: 40px;
  align-items: start;
}

/* Professional links */

.rapid-faculty-links {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-self: start;
  gap: 30px;
  border-right: 1px solid #d5d5d5;
  padding: 20px 20px 30px 0;
  font-size: 18px;
  font-weight: 600;
}

.rapid-faculty-links a {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #16849b !important;
  text-decoration: underline !important;
}

.rapid-faculty-links a:hover {
  color: #17324d !important;
}

.rapid-faculty-links i {
  width: 28px;
  flex-shrink: 0;
  text-align: center;
  font-size: 28px;
}

/* Faculty photograph and information */

.rapid-faculty-profile img {
  display: block;
  width: 100%;
  border-radius: 4px;
}

.rapid-faculty-profile h2 {
  font-size: 21px;
  margin-top: 18px;
  margin-bottom: 10px;
  color: #222;
}

.rapid-faculty-profile p {
  font-size: 15px;
  line-height: 1.5;
  margin-bottom: 0;
}

/* Biography */

.rapid-faculty-bio {
  min-width: 0;
  padding-left: 60px;
  font-size: 16px;
  line-height: 1.5;
  text-align: justify;
  color: #333;
}

.rapid-faculty-bio h2 {
  font-size: 22px;
  margin-top: 0;
  padding-top: 0;
  color: #222;
}

.rapid-faculty-bio p {
  margin-bottom: 18px;
}

.rapid-faculty-bio p:last-child {
  margin-bottom: 0;
}

/* ========================================
   STUDENT AND ALUMNI SECTIONS
   ======================================== */

.rapid-students-section {
  max-width: 1500px;
  margin: 0 auto;
}

.rapid-people-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 35px 30px;
  max-width: 1500px;
  margin: 30px auto 50px;
}

.rapid-person {
  flex: 0 1 340px;
  text-align: center;
  min-width: 0;
  max-width: 100%;
}

.rapid-person img {
  width: 100%;
  max-width: 230px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center;
  border-radius: 4px;
  display: block;
  margin: 0 auto 14px;
}

.rapid-person h3 {
  font-size: 1.05em;
  color: #17324d;
  margin: 8px 0 5px;
  padding: 0;
  border: none;
  line-height: 1.3;
}

.rapid-person p {
  font-size: 0.85em;
  line-height: 1.5;
  color: #555;
  margin: 0;
}

.rapid-section-title {
  color: #17324d;
  max-width: 1500px;
  margin: 35px auto 20px;
  text-align: center;
}

.rapid-students-section hr {
  border: 0;
  border-top: 1px solid #dce3e9;
  margin: 45px auto;
}

/* ========================================
   RESPONSIVE LAYOUT
   ======================================== */

@media screen and (max-width: 1200px) {

  .rapid-faculty-grid {
    grid-template-columns: 190px 240px minmax(0, 1fr);
    column-gap: 25px;
  }

  .rapid-faculty-bio {
    padding-left: 10px;
  }

  .rapid-person {
    flex: 0 1 calc((100% - 60px) / 3);
  }
}

@media screen and (max-width: 900px) {

  .rapid-faculty-grid {
    grid-template-columns: 190px minmax(0, 270px);
    row-gap: 30px;
    justify-content: center;
  }

  .rapid-faculty-bio {
    grid-column: 1 / -1;
    padding-left: 0;
  }

  .rapid-person {
    flex: 0 1 calc((100% - 30px) / 2);
  }
}

@media screen and (max-width: 600px) {

  .rapid-faculty-grid {
    grid-template-columns: 1fr;
    row-gap: 25px;
  }

  .rapid-faculty-links {
    border-right: none;
    padding-right: 0;
    gap: 15px;
  }

  .rapid-faculty-profile {
    max-width: 270px;
    margin: 0 auto;
  }

  .rapid-faculty-bio {
    grid-column: auto;
    text-align: left;
  }

  .rapid-people-grid {
    gap: 25px 15px;
  }

  .rapid-person {
    flex: 0 1 calc((100% - 15px) / 2);
  }

  .rapid-person h3 {
    font-size: 0.95em;
  }
}

</style>

<!-- ========================================
     FACULTY & LAB DIRECTOR
     ======================================== -->

<div class="rapid-faculty-section" markdown="0">

<h1 class="rapid-faculty-heading">Faculty &amp; Lab Director</h1>

<div class="rapid-faculty-grid">

<!-- LEFT COLUMN: PROFESSIONAL LINKS -->

<div class="rapid-faculty-links">

{% if site.author.email %}
<a href="mailto:{{ site.author.email }}">
<i class="fas fa-envelope"></i> Email
</a>
{% endif %}

<a href="{{ site.author.googlescholar }}">
<i class="fas fa-graduation-cap"></i> Google Scholar
</a>

<a href="{{ site.author.orcid }}">
<i class="fab fa-orcid"></i> ORCID
</a>

<a href="{{ site.author.researchgate }}">
<i class="fab fa-researchgate"></i> ResearchGate
</a>

<a href="https://www.linkedin.com/in/taher-deemyad-09938376/">
<i class="fab fa-linkedin"></i> LinkedIn
</a>

<a href="https://github.com/taherdeemyad">
<i class="fab fa-github"></i> GitHub
</a>

<a href="/cv/">
<i class="fas fa-file-alt"></i> Curriculum Vitae
</a>

</div>

<!-- MIDDLE COLUMN: FACULTY PROFILE -->

<div class="rapid-faculty-profile">

<img src="/images/Taher-deemyad.jpg"
     alt="Dr. Taher Deemyad">

<h2>Taher Deemyad, Ph.D.</h2>

<p>
Assistant Professor<br>
Department of Mechanical Engineering<br>
Director of RAPID Lab<br>
South Dakota Mines
</p>

</div>

<!-- RIGHT COLUMN: BIOGRAPHY -->

<div class="rapid-faculty-bio">

<h2>Biography</h2>

<p>
Dr. Taher Deemyad is an Assistant Professor of Mechanical Engineering at South Dakota Mines and the founding director of the Robotics, Autonomy, Perception, and Intelligent Design (RAPID) Laboratory. He received his Ph.D. in Mechanical Engineering from Idaho State University, specializing in robotics and autonomous systems. Prior to joining South Dakota Mines, he served as a Visiting Assistant Professor and subsequently as an Assistant Professor at Idaho State University, where he directed the ISU Robotics Lab.
</p>

<p>
His research lies at the intersection of robotics, intelligent mechanical design, autonomous systems, and artificial intelligence, with an emphasis on developing adaptive robotic systems capable of operating in complex and uncertain environments. His research integrates mechanism design, kinematics and dynamics, sensing, control, computational modeling, and machine learning to advance robotic mobility, manipulation, perception, and human–robot interaction.
</p>

<p>
His work spans autonomous ground and aerial robotic systems, reconfigurable and adaptive mechanisms, industrial and agricultural automation, and assistive and rehabilitation robotics, including intelligent prosthetic technologies.
</p>

<p>
Dr. Deemyad's research is supported by the National Science Foundation (NSF). His scholarly contributions include peer-reviewed journal and conference publications and published and pending patent applications. He is actively engaged in interdisciplinary research, industry collaboration, and the mentorship of graduate and undergraduate researchers.
</p>

</div>

</div>

</div>

<!-- ========================================
     STUDENTS AND ALUMNI
     ======================================== -->

<div class="rapid-students-section" markdown="0">

<hr>

<!-- GRADUATE STUDENTS -->

<h1 class="rapid-section-title">Graduate Students</h1>

<div class="rapid-people-grid">

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Semonti Banik" loading="lazy">
<h3>Semonti Banik (M.S.)</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Semonti.Banik@mines.sdsmt.edu</a></p>
</div>

<div class="rapid-person">
<img src="/images/Hanieh%20Bazargani.jpg" alt="Hanieh Bazargani" loading="lazy">
<h3>Khadijeh (Hanieh) Bazargani (M.S.)</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Khadijeh.Bazargani@mines.sdsmt.edu</a></p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Gabriel Oluwatobi Ladipo" loading="lazy">
<h3>Gabriel Oluwatobi Ladipo (M.S.)</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Gabriel.Ladipo@mines.sdsmt.edu</a></p>
</div>

</div>
<hr>

<!-- UNDERGRADUATE RESEARCHERS -->

<h1 class="rapid-section-title">Undergraduate Researchers</h1>

<div class="rapid-people-grid">

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Preston Quinn" loading="lazy">
<h3>Preston Quinn</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Preston.Quinn@mines.sdsmt.edu</a></p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Natalie Thayer" loading="lazy">
<h3>Natalie Thayer</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Natalie.Thayer@mines.sdsmt.edu</a></p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Carrie Schubert" loading="lazy">
<h3>Carrie Schubert</h3>
<p>Email: <a href="mailto:EMAIL_ADDRESS">Carrie.Schubert@mines.sdsmt.edu</a></p>
</div>

</div>

<hr>

<!-- GRADUATE ALUMNI AND FORMER RESEARCHERS -->

<h1 class="rapid-section-title">Graduate Alumni &amp; Former Researchers</h1>

<div class="rapid-people-grid">

<div class="rapid-person">
<img src="/images/Kyler%20Bingham.png" alt="Kyler Bingham" loading="lazy">
<h3>Kyler Bingham, M.S.</h3>
<p>
Former Graduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Sara%20Sourani%20Yancheshmeh.jpg" alt="Sara Sourani Yancheshmeh" loading="lazy">
<h3>Sara Sourani Yancheshmeh, M.S.</h3>
<p>
Former Graduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Amir%20Hafezi.png" alt="Amir Hafezi" loading="lazy">
<h3>Amir Hafezi, M.S.</h3>
<p>
Former Graduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Safal%20Lama.jpg" alt="Safal Lama" loading="lazy">
<h3>Safal Lama, M.S.</h3>
<p>
Former Graduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Shaibal%20Das.jpg" alt="Shaibal Das" loading="lazy">
<h3>Shaibal Das</h3>
<p>
Former Graduate Researcher<br>
Idaho State University
</p>
</div>

</div>

<hr>

<!-- UNDERGRADUATE ALUMNI -->

<h1 class="rapid-section-title">Undergraduate Alumni</h1>

<div class="rapid-people-grid">

<div class="rapid-person">
<img src="/images/James%20Glencoe.jpg" alt="James Glencoe" loading="lazy">
<h3>James Glencoe</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Michael%20Ladipo.jpg" alt="Michael Ladipo" loading="lazy">
<h3>Michael Ladipo</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Dinesh Khanal" loading="lazy">
<h3>Dinesh Khanal</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Christopher Zakrevski" loading="lazy">
<h3>Christopher Zakrevski</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Payton%20Walker.JPG" alt="Payton Walker" loading="lazy">
<h3>Payton Walker</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Juan%20Cortez%20Lopez.JPG" alt="Juan Cortez Lopez" loading="lazy">
<h3>Juan Cortez Lopez</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/bio-photo.jpg" alt="Mark Oak" loading="lazy">
<h3>Mark Oak</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Matthew%20Berry.jpg" alt="Matthew Berry" loading="lazy">
<h3>Matthew Berry</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Jacob%20Lemrick.png" alt="Jacob Lemrick" loading="lazy">
<h3>Jacob Lemrick</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Wesley%20Thomas.jpg" alt="Wesley Thomas" loading="lazy">
<h3>Wesley Thomas</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

<div class="rapid-person">
<img src="/images/Parker%20Wegrowski.jpg" alt="Parker Wegrowski" loading="lazy">
<h3>Parker Wegrowski</h3>
<p>
Former Undergraduate Researcher<br>
Idaho State University
</p>
</div>

</div>

</div>
