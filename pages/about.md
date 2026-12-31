---
layout: page
title: "Waves of Thoughts" #About
permalink: /about/
feature-img: "assets/img/pexels/travel.jpeg"
tags: [core]
---
<marquee behavior="scroll" direction="left" scrollamount="3" onmouseover="this.stop()" onmouseout="this.start()">
  The page is maintained by A. P. Jena,serving **some** of the educational needs of **some** students!
</marquee>

<div class="marquee-container">
  <span class="marquee-text">
    The page is maintained by A.P.J, serving <strong>some</strong> of the educational needs of <strong>some</strong> students!
  </span>
</div>

This webpage delivers curated resources in a focused, distraction-free space. Built for a select group of learners, it prioritizes ease of use and clear information over unnecessary technical complexity.

This webpage is designed to deliver curated content in a controlled, streamlined, and user-friendly manner for a select audience, prioritizing simplicity and convenience over technical complexity.

<details markdown="1">
<summary>Jekyll, Type on strap theme alternatives planned!</summary>

### Quarto based!
* Template from the home [page](https://quarto.org/docs/output-formats/html-themes.html).
* Quarto academic minimally designed template by [**Dr Ganghe**](https://drganghe.github.io/quarto-academic-website-template/).
* So does this [link](https://drganghe.github.io/quarto-academic-site-examples.html) from his own site examples.
* A clean looking site of [Maxjerdee](https://github.com/maxjerdee/personal-website).
* Another guide by Sham Shanny [here](https://samanthacsik.github.io/RLadiesSB-quarto-websites/).
* Another slightly heavy Francis site example [here](https://mickael.canouil.fr/).

### On general look out:
* _Quarto private repo to public gh pages using github_.

</details>

# All the Pages

<ul class="fa-ul" >
{% for item in site.html_pages %}
  <li>
    <span><i class="fa-solid fa-feather"></i></span><a href="{{ site.baseurl }}{{ item.url }}"> {{ item.title }}</a> {% if item.author %}by {{ item.author }} {% endif %}
  </li>
{% endfor %}
</ul>


# All the Posts... Available in home, though.
{% for item in site.posts %}
* [{{ item.title }}]({{ site.baseurl }}{{ item.url }})
 {% if item.author %} by {{ item.author }}{% endif %}{% endfor %}

---

##### Technical Details:

* Thinking of switching to _Quarto_- not for **R**, but for Jupyter, Python, and other tools, etc. Takes a little time to set up.   
* Type on Strap is based on Type Theme, a free and open-source theme for  [Jekyll](http://jekyllrb.com/), licensed under the MIT License.
* This site utilizes the efforts of [Type on Strap](https://github.com/sylhare/Type-on-Strap) theme on GitHub platform.
* After trying one of the most popular free blogging platforms, I realized that different methods suit different needs and levels of convenience.
After trying one of the free and most popular platforms for blogging, realised that different methods are suitable for different needs for convenience. Mere possibility is not always the absolute requirement.



 
