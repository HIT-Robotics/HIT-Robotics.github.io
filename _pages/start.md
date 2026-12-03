---
layout: splash
permalink: /
hidden: true
classes: home-page
header:
  overlay_color: "rgb(0, 40, 150)"
  overlay_image: 
  show_overlay_excerpt: false
video_path: /assets/videos/intro_1.mp4
excerpt: >
  Das Zentrum für Robotik an der Hochschule Heilbronn ist eine interdisziplinäre Einrichtung, die sich der Forschung, Lehre und praxisnahen Entwicklung innovativer Lösungen im Bereich der Robotik widmet. <br />
  Im Fokus stehen moderne Technologien wie kollaborierende Robotersysteme (Cobots), künstliche Intelligenz in der Robotik sowie die klassische Industrierobotik. Studierende erhalten die Möglichkeit, in modernen Laboren praxisnahe Erfahrungen zu sammeln und an aktuellen Forschungsprojekten mitzuwirken – von der Konzeption über die Programmierung bis hin zur Umsetzung realer Anwendungen.
feature_row:
  - image_path: /assets/images/pks.png
    alt: "PKS"
    title: |
      Parallelkinematische Systeme
    excerpt: "Parallelkinematische Systeme bilden einen zentralen Forschungsschwerpunkt unseres Labors. Wir entwickeln und analysieren innovative Parallelroboter für industrielle und wissenschaftliche Anwendungen. Dabei beschäftigen wir uns mit der Berechnung und Optimierung von Arbeitsräumen, um Leistungsfähigkeit und Einsatzmöglichkeiten neuer Roboterkonzepte frühzeitig bewerten zu können. Mithilfe moderner Multibody-Simulationen untersuchen wir das dynamische Verhalten, die Kinematik und die Belastungen komplexer Mechanismen bereits in der Entwurfsphase. Darüber hinaus erforschen wir neuartige robotische Architekturen und entwickeln Methoden zur Integration parallelkinematischer Systeme in ROS 2. Ziel ist die nahtlose Einbindung von Parallelrobotern in moderne Software-Ökosysteme für Simulation, Steuerung und autonome Anwendungen."
  - image_path: /assets/images/embodied_ai.jpg
    alt: "embodied AI"
    title: |
      Embodied AI
    excerpt: "Embodied AI verbindet moderne Verfahren der Künstlichen Intelligenz mit der physischen Interaktion von Robotern in realen Umgebungen. In unserem Labor erforschen wir Vision-Language-Action-Modelle (VLAs) und deren Einsatz für adaptive und intuitiv programmierbare Robotersysteme. Ein weiterer Schwerpunkt liegt auf der Entwicklung intelligenter Kollaborationskonzepte für Cobots, die sicher und effizient mit Menschen zusammenarbeiten. Darüber hinaus entwickeln wir leistungsfähige Roboterhände für anspruchsvolle Greif- und Manipulationsaufgaben. Im Bereich der Batteriemontage forschen wir an KI-gestützten Pick-and-Place- sowie Peg-in-Hole-Verfahren zur automatisierten Bestückung von Akkupacks. Ziel ist die Steigerung von Flexibilität, Robustheit und Autonomie in modernen Produktions- und Montageprozessen."  
---

<section class="home-intro" aria-label="Einführung und Video">
  <div class="home-intro__text">
    {{ page.excerpt | markdownify }}
  </div>
  {% assign video_file = site.static_files | where: "path", page.video_path | first %}
  {% if video_file %}
  <div class="home-intro__video">
    <video autoplay muted playsinline loop controls preload="metadata">
      <source src="{{ page.video_path | relative_url }}" type="video/mp4">
      Dein Browser unterstützt das Videoelement nicht.
    </video>
  </div>
  {% else %}
  <div class="home-intro__video-placeholder" role="img" aria-label="Video-Platzhalter im Format 16:9">
    <span class="home-intro__play" aria-hidden="true"></span>
    <span>Video-Platzhalter</span>
  </div>
  {% endif %}
</section>

<section class="home-topics" aria-label="Forschungsthemen">
  {% include feature_row %}
</section>
