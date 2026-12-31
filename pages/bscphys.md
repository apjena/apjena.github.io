--- 
layout: page
title: BSc Physics (H) 
bootstrap: true
permalink: /bscphys/
subtitle: "Colleges under Utkal University" 
feature-img: "assets/img/pexels/computer.jpeg"
tags: [phy, utkal]
---
{% comment %}
* This will become a table of contents (this text will be scrapped).
{:toc}
{% endcomment %}


{% assign groupnames = site.bscphys | group_by: 'group' | sort: 'name' %}
{% for group in groupnames %}

{% comment %}
<hr>
<div class="dropdown">
  <button class="dropbtn">{{ group.name | default: "Uncategorized" | capitalize }}</button>
  <div class="dropdown-content">
    {% for class in group.items %}
      <a href="{{ class.url | relative_url }}">{{ class.title }}</a>
    {% endfor %}
  </div>
</div>
{% endcomment %}

<details name="sem">
  <summary>
    <h3>
      <svg width="400" height="60" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="gradient-{{ forloop.index }}">
            <stop offset="0%" stop-color="#ffffff" />
            <stop offset="100%" stop-color="#000000" />
          </linearGradient>
          <mask id="mask-{{ forloop.index }}">
            <rect x="0" y="0" width="250" height="60" fill="url(#gradient-{{ forloop.index }})" />
          </mask>
        </defs>
        <rect x="0" y="0" width="250" height="60" fill="red" mask="url(#mask-{{ forloop.index }})" />
        <text fill="#ffffff" font-size="30" font-family="Optima" x="10" y="30">{{ group.name | default: "Uncategorized" | capitalize }}</text>
      </svg>
    </h3>
  </summary>
  <ol class="fa-ul">
    {% for class in group.items %}
      <li>
        <span class="fa-li"><i class="fa-solid fa-book"></i></span>
        <a href="{{ class.url | relative_url }}">{{ class.title }}</a>
        {% if class.subtitle %} - {{ class.subtitle }} {% endif %}
      </li>
    {% endfor %}
  </ol>
</details>

{% endfor %}

---

{% assign groupnames = site.bscphys | group_by: 'group' | sort: 'name' %}
{% for group in groupnames %}

<details name="sem" class="sem-accordion">
  <summary class="sem-banner">
    {{ group.name | default: "Uncategorized" | capitalize }}
  </summary>
  <ol class="fa-ul">
    {% for class in group.items %}
      <li>
        <span class="fa-li"><i class="fa-solid fa-book"></i></span>
        <a href="{{ class.url | relative_url }}">{{ class.title }}</a>
        {% if class.subtitle %} - {{ class.subtitle }} {% endif %}
      </li>
    {% endfor %}
  </ol>
</details>

{% endfor %}

---

<style>
.sem-accordion {
  margin-bottom: 0.85rem;
  border: 1px solid #e2e8f0;
  border-left: 5px solid #b91c1c; /* Deep academic red accent */
  border-radius: 6px;
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.04);
  overflow: hidden;
  transition: box-shadow 0.2s ease;
}

.sem-accordion:hover {
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}

.sem-banner {
  background-color: #f8fafc;
  color: #1e293b;
  font-family: system-ui, -apple-system, sans-serif;
  font-size: 1.25rem;
  font-weight: 600;
  padding: 0.9rem 1.2rem;
  cursor: pointer;
  list-style: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.sem-banner::-webkit-details-marker {
  display: none;
}

/* Course count pill + rotating chevron */
.sem-meta {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.85rem;
  color: #64748b;
  font-weight: 500;
}

.sem-chevron {
  transition: transform 0.2s ease;
  font-size: 0.8rem;
}

.sem-accordion[open] .sem-chevron {
  transform: rotate(90deg);
}

/* Styled course list inside */
.sem-list {
  margin: 0;
  padding: 1rem 1.5rem 1rem 2.5rem;
  border-top: 1px solid #e2e8f0;
  background-color: #ffffff;
}

.sem-list li {
  padding: 0.45rem 0;
  line-height: 1.5;
  color: #334155;
}

.sem-list a {
  color: #b91c1c;
  font-weight: 600;
  text-decoration: none;
}

.sem-list a:hover {
  text-decoration: underline;
}
</style>

{% assign groupnames = site.bscphys | group_by: 'group' | sort: 'name' %}
{% for group in groupnames %}
<details name="sem" class="sem-accordion">
  <summary class="sem-banner">
    <span>{{ group.name | default: "Uncategorized" | capitalize }}</span>
    <span class="sem-meta">
      <span>{{ group.items.size }} {% if group.items.size == 1 %}course{% else %}courses{% endif %}</span>
      <span class="sem-chevron">▶</span>
    </span>
  </summary>
  <ol class="fa-ul sem-list">
    {% for class in group.items %}
      <li>
        <span class="fa-li"><i class="fa-solid fa-book"></i></span>
        <a href="{{ class.url | relative_url }}">{{ class.title }}</a>
        {% if class.subtitle %} <span style="color: #64748b;">— {{ class.subtitle }}</span> {% endif %}
      </li>
    {% endfor %}
  </ol>
</details>
{% endfor %}


---

### QUESTION BANK

<div class="accordion">
  
<details name="sem">
  <summary>GE, Minor or MDC</summary>
  <ul>
    <li><a href="https://rancoll.blogspot.com/2026/01/ge-cbcs.html" target="_blank">GE (CBCS)</a></li>
    <li><a href="https://rancoll.blogspot.com/2026/02/ge-practical.html" target ="_blank">GE Practical (CBCS)</a></li>
    <li><a href="https://rancoll.blogspot.com/2026/02/minors.html" target="_blank">MINORS (NEP)</a></li>
    <li><a href="https://rancoll.blogspot.com/2026/02/minor-2-practical.html">MINORS PRACTICAL</a></li>
    <li><a href="https://rancoll.blogspot.com/2026/01/mdc-nano-phy.html" target="_blank">MDC (NANO PHYSICS-NEP)</a></li>
    <li><a href="https://rancoll.blogspot.com/2026/02/dse-1-classical-dynamics.html" target="_blank">CBCS DES 1 Classical Dynamics</a></li>
  </ul>
</details>

<details name="sem">
  <summary>Semester 1</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2025/05/paper-1.html" target="_blank">Paper 1 (Mathematical Physics-I: Calculus &amp; Vectors)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-1-pract.html" target="_blank">Paper 1 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2025/05/paper2.html" target="_blank">Paper 2 (Mechanics) </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-2-practical.html" target="_blank">Paper 2 Practical </a></li>
  </ol>
</details>

<details name="sem">
  <summary>Semester 2</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-3.html" target="_blank">Paper 3 (Electricity and Magnetism)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-3-practical.html" target="_blank">Paper 3 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-4.html" target="_blank">Paper 4 (Mathematical Physics-II: Fourier Series, Polynomials, PDE)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-4-practical.html" target="_blank">Paper 4 Practical </a></li>
  </ol>
</details>

<details name="sem">
  <summary>Semester 3</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-5.html" target="_blank">Paper 5 (Waves and Optics)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-5-practical.html" target="_blank">Paper 5 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-6.html" target="_blank">Paper 6 (Mathematical Physics-III: Complex Analysis, Integral transforms, Laplace T.)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-6-practical.html" target="_blank">Paper 6 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-7.html" target="_blank">Paper 7 (Thermal Physics)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-7-practical.html" target="_blank">Paper 7 Practical </a></li>
  </ol>

</details>

<details name="sem">
  <summary>Semester 4</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-8.html" target="_blank">Paper 8 (Analog Systems)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-8-practical.html" target="_blank">Paper 8 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-9.html" target="_blank">Paper 9 (Basic Instrumentation)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-9-practical.html" target="_blank">Paper 9 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-10.html" target="_blank">Paper 10 (Nuclear and Particle Physics)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-10-practical.html" target="_blank">Paper 10 Practical </a></li>
  </ol>
</details>

<details name="sem">
  <summary>Semester 5</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-11.html" target="_blank">Paper 11(Digital Systems)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-11-practical.html" target="_blank">Paper 11 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-12.html" target="_blank">Paper 12 (Quantum Mechanics and Applications)</a> </li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-12-practical.html" target="_blank">Paper 12 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-13.html" target="_blank">Paper 13 (Solid State Physics)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-13-practical.html" target="_blank">Paper 13 Practical </a></li>
  </ol>
</details>

<details name="sem">
  <summary>Semester 6</summary>
  <ol>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-14.html" target="_blank">Paper 14 (Electromagnetic Theory)</a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-14-practical.html" target="_blank">Paper 14 Practical </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/01/paper-15.html" target="_blank">Paper 15 (Statistical Mechanics) </a></li>
    <li> <a href="https://rancoll.blogspot.com/2026/02/paper-15-practical.html" target="_blank">Paper15 Practical </a></li>
  </ol>
</details>

</div> <!--accordion-->


---
### Physics Papers (Comparison of NEP 2020 with CBCS 2019)
Model Curriculum for Three/Four Year Degree Course (With Multiple Entry /Exit Option) Based 
on NEP-2020 for Physics by Odisha State Higher Education Council, Bhubaneswar, 
Government of Odisha provides the following subjects:

| CBCS 2019 MODEL | NEP 2020 MODEL |
| :--- | :--- |
| **Semester** | **I** |
| Core course-I Mathematical Physics-I | Core course-I Mathematical Physics-I |
| Core course-II Mechanics | Core course-II Mechanics |
| **Semester** | **II** |
| Core course-III Electricity and Magnetism | Core course-III Electricity and Magnetism |
| Core course-IV Waves and Optics | Core IV - Mathematical Physics-II |
| **Semester** | **III** |
| Core course-V Mathematical Physics-II | Core V- Waves and Optics |
| Core course-VI Thermal Physics | Core VI- Mathematical Physics-III |
| Core course-VII Analog Systems and Applications | Core VII- Thermal Physics |
| **Semester** | **IV** |
| Core course-VIII Mathematical Physics III | Core VIII- Analog Systems |
| Core course-IX Elements of Modern Physics | Core IX- Basic Instrumentation |
| Core course-X Digital Systems and Applications | Core X- Nuclear and Particle Physics |
| **Semester** | **V** |
| Core course-XI Quantum Mechanics & Applications | Core XI- Digital Systems |
| Core course-XII Solid State Physics | Core XII- Quantum Mechanics and Applications |
| Discipline Specific Elective -1 | Core XIII- Solid State Physics |
| Discipline Specific Elective -2 | |
| **Semester** | **VI** |
| Core course-XIII Electro-magnetic Theory | Core XIV- Electromagnetic Theory |
| Core course-XIV Statistical Mechanics | Core XV- Statistical Mechanics |
| Discipline Specific Elective 3 | |
| Discipline Specific Elective -4 / PROJECT | |
| **Semester** | **VII (4th Yr)** |
| -- | Core XVI-  Mathematical Methods in Physics |
| -- | Core XVII-  Classical Mechanics |
| -- | Core XVIII-  QUANTUM MECHANICS |
| -- | Core XIX-  LABORATORY: COMPUTATIONAL PHYSICS |
| **Semester** | **VIII (4th Yr)** |
| -- | Core XX-  Classical Electrodynamics |
| -- | Core XXI-  QUANTUM MECHANICS-II |
| -- | Core XXII-  Electronics |
| -- | Core XXIII-  Laboratory: Optics and Modern Physics Lab |
{: .table-striped}


---

## National Education Policy(NEP) 2020
<details markdown="1">
<summary>National Education Policy(NEP) 2020</summary>

The implementation of NEP 2020 introduced a significant paradigm shift in Education sector, most notably through the establishment of the **Four-Year Undergraduate Programme (FYUP)**. Key features of the new system include **flexible multiple entry and exit points**, an updated credit architecture, and a strong emphasis on interdisciplinary studies and vocational skills, moving away from the previous prescriptive model.

Utkal University offers for its affiliated Colleges, **Single Major (Honours) Two Minor Scheme** in lieu of the earler existing **Honours** curriculum. Effective from the **2024–25** academic session, Utkal University has implemented the **National Education Policy (NEP) 2020** for all undergraduate degree courses. Under the new structure, every paper culminates in a final examination worth a total of **100 marks**. This final exam weightage is 50% for subjects with a practical component and 60% for purely non-practical (theory) subjects, to the gradesheet. Previously known  **Honours Core Papers** are now officially referred to as **Major Papers**. Despite changes in examination question patterns and paper redistribution, the core syllabus content of relevant subjects remains consistent with the corresponding new major papers. 

Utkal University has adopted  Single Major (Honours) Two Minor Scheme for its affiliated colleges in place of the Honours stream. The **Physics Single Major two Minors (Chemistry & Math)** will have the following Paper structure as per the regulations of OSHEC.

|Semester: | I  | II | III | IV  | V  | VI |
|----------|----|----|-----|-----|----|----|
|Major-I-Paper-| 1 & 2 | 3 & 4 | 5, 6, & 7 | 8, 9, & 10 | 11, 12, & 13 | 14 & 15 |
|Minor-I-Paper-| 1     | ---   | 2         | ----       | 3            | ---     |
|Minor-II-Paper-| ---  | 1     | ---       | 2          | ---          | 3       |
|Multi Disciplinary | MDC1 | MDC2 | MDC3 | -- | -- | -- |
|AEC | 1 (ODIA) | 2 (ENGLISH) |  |  |  |  |
|SEC | --       | 1           | -- | -- | 2  | 3  |
|VAC | 1 (ES & DM) | -- | 2 | -- | 3 | 4 |
|CES | --- | --- | --- | Paper 1 | --- | --- |
{: .table-striped}

* Community Engagement & Service(CES)/ Fieldwork/ Internship.
* Papers with 4 credits each: Major(15×4), Minor(6×4), AEC(2×4) & CES(1×4) = 96.
* Papers with 3 credits each: MDC(3×3), SEC(3×3) & VAC(4×3) = 30.

### Distribution of Marks
**Every paper has full marks 100 irrespective of credit in a course/ Paper**. In the structured grading system all papers are initially worth a nominal 100 marks, but the components are weighted differently when contributing to the final grade. **The Semester end Theory examination shall be for 100 marks of three hours duration**. However, the weightage shall be 50 or 60 for papers with or without Practical component, respectively. The weightage breakdown provided is as follows:

| Course Type | Without Practical | With Practical |
|-------------|-------------------|----------------|
| Semester end Theory(100) | 60(weighted)| 50(weighted)|
| Continuous evaluation or sessional marks = | 20 | 10 |
|_Attendance(5) Above 95%, 85%-94%, 75%-84%_ | _=(5/4/3_ | _=(5/4/3_ |
|_+Surprise Test/Quiz_ | _+10_ | _+5_ |
|_+Assignment/Presentation_ | _+5)_ | _+nil)_ |
| Mid Semester Theory mark | 20 | 10 |
| Semester end Practical marks | -- | 20 |
| Mid Semester Practical marks | -- | 10 |
| Total Maximum Marks | **100** | **100** |
{: .table-striped}

</details>

--------

## CBCS Model syllabus 2019
<details markdown="1">
<summary>CBCS Model syllabus 2019</summary>

Prior to the adoption of the National Education Policy (NEP) 2020, Utkal University implemented the Model Syllabus 2019 as prescribed by DHE, Odisha. This system served as the standardized educational framework for undergraduate programs across the state prior to the current reforms. The DHE, Odisha, had developed the 2019 syllabus to standardize undergraduate education across the state's universities and colleges. This system typically operated under a **CBCS (Choice Based Credit System)** framework and a semester-based structure, which was the prevailing system nationwide before the holistic restructuring mandated by NEP 2020.

The structure of the three-year B.Sc. Physics Honours program at Utkal University, under the 2019 DHE, Odisha CBCS model syllabus, was divided into six semesters with specific course types: Core Courses (CC), Ability Enhancement Compulsory Courses (AECC), Skill Enhancement Courses (SEC), and Discipline Specific Elective (DSE) courses. 

### The structure of the curriculum was as follows:

|Course Type, Credits (Theory + Practical + Tutorial) | Course Name |
|-----------------------------------------------------|-------------|
| **Semester 1**       | **Tot. Cr. :24, Marks: 400** |
| AECC I | English/ MIL Communication/ Environmental Science | 
| Core-I (4+2+0) | Mathematical Physics-I : (Calculus &amp; Vectors) |
| Core-II (4+2+0)| Mechanics |
| GE-I (4+2+0) or (5+0+1) | GE-1.1 (Chemistry or Mathematics) |
| **Semester II** |  **Tot. Cr. :24, Marks: 400** |
| AECC-II (2+0+0) | Environmental Science/ English/ MIL Communication |
| Core-III (4+2+0)| Electricity and Magnetism |
| Core-IV (4+2+0) | Waves and Optics |
| GE-II (4+2+0) or (5+0+1) | GE-2.1 (Mathematics or Chemistry) |
| **Semester III** | **Tot. Cr. :28, Marks: 500** |
| Core-V (4+2+0) | Mathematical Physics-II : (Fourier series,  Polynomials & PDE) |
| Core-VI (4+2+0) | Thermal Physics |
| Core-VII (4+2+0) | Analog Systems and Applications |
| SEC-I (2+0+0) | Skill Enhancement Course-I (from Physics) | 
| GE-III (4+2+0) or (5+0+1) | GE-1.2 (Chemistry or Mathematics) |
| **Semester IV** | **Tot. Cr. :28, Marks: 500** |
| Core-VIII (4+2+0) |Mathematical Physics-III (Complex Analysis & Integral transforms) |
| Core-IX (4+2+0) | Elements of Modern Physics|
| Core-X (4+2+0) | Digital Systems and Applications|
| SEC-II (2+0+0) | Skill Enhancement Course-II (from Physics) |
| GE-IV (4+2+0) or (5+0+1) | GE-2.2 (Mathematics or Chemistry) |
| **Semester V** | **Tot. Cr. :24, Marks: 400** |
| Core-XI (4+2+0) | Quantum Mechanics and Applications |
| Core-XII (4+2+0) | Solid State Physics |
| DSE-I (5+0+1) | Classical Dynamics |
| DSE-II (5+0+1) | Nuclearand and Particle Physics |
| **Semester VI** | **Tot. Cr. :24, Marks: 400** |
| Core-XIII (4+2+0) |  Electromagnetic Theory |
| Core-XIV (4+2+0) | Statistical Mechanics |
| DSE-III (5+0+1) | Nano Materials and Applications |
| DSE-IV (6) or (4+2+0) | Project or Basic Instrumentation |
{: .table-striped}

* Total Core Papers =14, DSE = 4, Credit =148, Marks = 2600.
* Credits for Core Courses, Generic Electives & DSE 4:: Theory + Practical:: 4+2.
* Credits for Discipline Specific Electives (DSE) 1,2 & 3::Theory + Tutorial:: 5+1 (i.e., no practical).
* Credits for Ability Enhancement Cumpolsory Courses (AECC), Skill Enhancement Cumpolsory Course (SECC) :: Credit 4.
* For Credit 6, Total marks 100:

| Course type | mid | end | Practical | Teaching hours |
|-------------|-----|-----|-----------|----------------|
|Without Practical | 20 | 80 |-- | 50 Theory +10 Tutorial |
|With Practical| 15|60|25|40 Theory +20 Tutorial|
{: .table-striped}

</details>

