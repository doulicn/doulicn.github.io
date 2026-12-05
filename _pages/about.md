---
permalink: /
title: "Dou Li"
layout: splash
author_profile: false
classes: wide
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<section class="home-hero">
  <div class="home-hero__copy">
    <p class="home-eyebrow">Academic Website</p>
    <h1>Dou Li</h1>
    <p class="home-lead">Postdoctoral Scholar </p>
     <p class="home-lead"> Department of Atmospheric and Oceanic Sciences, University of California, Los Angeles. </p>
    <div class="home-actions">
      <a class="btn btn--primary" href="#projects">Featured Research</a>
      <a class="btn btn--inverse" href="{{ base_path }}/publications/">Publications</a>
      <a class="btn btn--inverse" href="#contact">Contact</a>
    </div>
    <ul class="home-links">
      {% if site.author.googlescholar %}<li><a href="{{ site.author.googlescholar }}">Google Scholar</a></li>{% endif %}
      {% if site.author.orcid %}<li><a href="{{ site.author.orcid }}">ORCID</a></li>{% endif %}
      {% if site.author.researchgate %}<li><a href="{{ site.author.researchgate }}">ResearchGate</a></li>{% endif %}
      <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
    </ul>
  </div>
  <div class="home-hero__image">
    <img src="{{ base_path }}/images/LD.png" alt="Portrait of Dou Li">
  </div>
</section>

<section class="home-section" id="bio">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Bio</p>
    <h2>About</h2>
  </div>
  <div class="home-card">
    <ol class="timeline">
    <li class="timeline__item">
      <div class="timeline__logo"><img src="{{ base_path }}/images/logos/ucla.png" alt="UCLA logo"></div>
      <div class="timeline__body">
        <h3>Postdoctoral Scholar</h3>
        <p class="timeline__org">Department of Atmospheric and Oceanic Sciences, University of California, Los Angeles, CA, USA</p>
      </div>
      <div class="timeline__meta">
        <p class="timeline__date">Mar 2025 &ndash; present</p>
        <p class="timeline__advisor"><span>Advisor</span>Prof. Daniele Bianchi</p>
      </div>
    </li>
    <li class="timeline__item">
      <div class="timeline__logo"><img src="{{ base_path }}/images/logos/bu.png" alt="Boston University logo"></div>
      <div class="timeline__body">
        <h3>Postdoctoral Associate</h3>
        <p class="timeline__org">Department of Earth &amp; Environment, Boston University, Boston, MA, USA</p>
      </div>
      <div class="timeline__meta">
        <p class="timeline__date">Jul 2022 &ndash; Feb 2025</p>
        <p class="timeline__advisor"><span>Advisor</span>Prof. Xiaozhou Ruan</p>
      </div>
    </li>
    <li class="timeline__item">
      <div class="timeline__logo"><img src="{{ base_path }}/images/logos/hkust.png" alt="HKUST logo"></div>
      <div class="timeline__body">
        <h3>Ph.D. in Marine Environmental Science</h3>
        <p class="timeline__org">The Hong Kong University of Science and Technology (HKUST), Hong Kong SAR, China</p>
        <p class="timeline__detail">Thesis: <i>Biophysical Dynamics on the Hypoxia Formation and Variability in the Pearl River Estuary: Observational and Modeling Studies</i></p>
      </div>
      <div class="timeline__meta">
        <p class="timeline__date">Aug 2017 &ndash; Jun 2022</p>
        <p class="timeline__advisor"><span>Advisor</span>Prof. Jianping Gan</p>
      </div>
    </li>
    <li class="timeline__item">
      <div class="timeline__logo"><img src="{{ base_path }}/images/logos/sysu.png" alt="Sun Yat-sen University logo"></div>
      <div class="timeline__body">
        <h3>B.S. in Marine Science</h3>
        <p class="timeline__org">Sun Yat-sen University (SYSU), Guangzhou, China</p>
      </div>
      <div class="timeline__meta">
        <p class="timeline__date">Sep 2013 &ndash; Jul 2017</p>
      </div>
    </li>
    </ol>
  </div>
</section>

<section class="home-section" id="research">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Research</p>
    <h2>Research Overview</h2>
  </div>
  <div class="home-grid home-grid--two">
    <div class="home-card">
      <h3>Research Focus</h3>
      <p>My research investigates how ocean physical processes, from basin-scale circulation to mesoscale and submesoscale eddies and fronts, regulate biogeochemical cycling in coastal and open-ocean systems. By integrating regional ocean modeling (ROMS) with observations, I seek to understand the physical–biogeochemical mechanisms underlying estuarine–shelf ecosystem dynamics, particularly eutrophication and hypoxia, coastal upwelling, and the biological carbon pump, and to assess the effectiveness of marine carbon dioxide removal strategies such as ocean iron fertilization.</p>
    </div>
    <div class="home-card">
      <h3>Areas of Interest</h3>
      <ul class="home-list home-list--bulleted">
        <li>Coupled physical&ndash;biogeochemical controls on estuarine and shelf ecosystems: eutrophication, hypoxia, and shellfish aquaculture as a mitigation strategy</li>
        <li>Mesoscale and submesoscale dynamics and their biogeochemical impacts in coastal upwelling systems</li>
        <li>Ecosystem and carbon-export responses to ocean iron fertilization and other marine carbon dioxide removal (mCDR) approaches</li>
        <li>Physical&ndash;biogeochemical modeling (ROMS coupled with BEC, MARBL and NPZD models) integrated with observations and machine learning</li>
      </ul>
    </div>
  </div>
</section>

<section class="home-section" id="projects">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Featured Projects</p>
    <h2>Current Research at UCLA</h2>
  </div>

  <article class="project" id="iron-fertilization">
    <div class="project__header">
      <p class="project__tag">Marine carbon dioxide removal · ExOIS project</p>
      <h3>Ocean iron fertilization: how circulation and ecosystem state set carbon removal</h3>
    </div>
    <div class="home-grid project__body">
      <div class="home-card">
        <p>Ocean iron fertilization (OIF) adds iron to iron-limited surface waters to stimulate phytoplankton growth and draw down CO<sub>2</sub>. How much carbon a release actually removes depends on the eddies and fronts that stretch the fertilized patch and on the ecosystem state the patch encounters. As part of the <a href="https://oceaniron.org">Exploring Ocean Iron Solutions (ExOIS)</a> program, this project uses nested ROMS&ndash;BEC physical&ndash;biogeochemical models at 12-, 4- and 1-km horizontal resolution to simulate iron releases in the subarctic eastern North Pacific near Ocean Station Papa. The goal is to quantify how circulation and background ecosystem conditions control the efficiency of OIF.</p>
        <p>An ensemble of 18 releases, varying in timing, location and resolution, shows that:</p>
        <ul class="home-list home-list--bulleted">
          <li>The same 53.6-t iron addition yields 0.4&ndash;7.8&times;10<sup>4</sup> t C of extra CO<sub>2</sub> uptake within two months, a range of about 20 times.</li>
          <li>Release timing and location matter more than model resolution. Finer resolution increases patch filamentation but does not systematically change the carbon response.</li>
          <li>Uptake is highest when the patch spreads over a large, phytoplankton-rich water mass (R = 0.79 with background phytoplankton carbon).</li>
          <li>Iron and carbon budgets are dominated by large, opposing biological uptake and regeneration fluxes, which far exceed physical redistribution. Monitoring must therefore follow the patch adaptively.</li>
        </ul>
        <p class="project__refs"><b>Li, D.</b><sup>*</sup>, Bianchi, D., Damien, P., et al. Background conditions and patch dispersion shape the responses to iron fertilization in the subarctic eastern North Pacific. <i>Geophysical Research Letters</i> (under review).<br>
        Buesseler, K. O., &hellip; <b>Li, D.</b>, &hellip; (2026). The case for ocean iron fertilization field trials. <i>Dialogues on Climate Change</i>. <a href="https://doi.org/10.1177/29768659261420631">doi:10.1177/29768659261420631</a></p>
      </div>
    </div>
    <div class="project__figures project__figures--row">
      <figure class="home-figure" style="--ar: 0.993;">
        <a href="{{ base_path }}/images/research/oif-domain-patch.jpg"><img src="{{ base_path }}/images/research/oif-domain-patch.jpg" alt="Nested model domains over surface nitrate, distributions of vorticity, strain and vertical velocity, and fertilized-patch occurrence at 1, 4 and 12 km resolution"></a>
        <figcaption>Nested 12/4/1-km domains over summer surface nitrate. Finer resolution produces sharper submesoscale fronts and a more filamented fertilized patch.</figcaption>
      </figure>
      <figure class="home-figure" style="--ar: 1.472;">
        <a href="{{ base_path }}/images/research/oif-response-timeseries.jpg"><img src="{{ base_path }}/images/research/oif-response-timeseries.jpg" alt="Time series of patch area, iron, nitrate and chlorophyll anomalies, and cumulative POC export and CO2 uptake after a June release"></a>
        <figcaption>Response to a June release: patch growth, iron and nitrate drawdown, the chlorophyll bloom, and cumulative POC export and CO<sub>2</sub> uptake.</figcaption>
      </figure>
    </div>
  </article>

  <article class="project" id="explicit-poc">
    <div class="project__header">
      <p class="project__tag">Biological carbon pump · Ocean deoxygenation</p>
      <h3>Explicit particulate organic carbon: lateral transport and seabed resuspension</h3>
    </div>
    <div class="home-grid project__body">
      <div class="home-card">
        <p>Most ocean biogeochemical models treat sinking particulate organic carbon (POC) <i>implicitly</i>: particles are remineralized in the same water column and time step in which they form. They cannot be carried sideways by currents, subducted, or resuspended from the seabed. This project implements free and ballast-protected (mineral-associated) POC as <i>prognostic tracers</i> in a 12-km Pacific configuration of ROMS&ndash;MARBL. The tracers are advected, mixed and sunk with a monotone semi-Lagrangian scheme, and a benthic POC pool allows bottom stress to resuspend deposited material. Twin experiments with transport or resuspension switched off isolate each process, to quantify how particle transport and seabed resuspension shape carbon export, burial and coastal hypoxia across the Pacific and in the California Current System.</p>
      </div>
    </div>
    <div class="project__figures project__figures--stack">
      <figure class="home-figure home-figure--wide">
        <a href="{{ base_path }}/images/research/poc-scheme-domain.jpg"><img src="{{ base_path }}/images/research/poc-scheme-domain.jpg" alt="Schematic of explicit free and mineral POC pools with deposition, resuspension, benthic processing and burial, and maps of the 12-km Pacific model domain and the California Current System region"></a>
        <figcaption>(a) Explicit free and mineral (ballast-protected) POC in ROMS&ndash;MARBL. Both pools sink, are advected and mixed, and are remineralized in the water column. At the seabed, deposited POC forms a benthic inventory that bottom stress can resuspend, or that is processed and partly buried. (b) The 12-km Pacific domain with the K2, OSP and HOT time-series stations. (c) The California Current System analysis region.</figcaption>
      </figure>
    </div>
  </article>
</section>


<section class="home-section" id="previous-projects">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Previous Projects</p>
    <h2>Earlier Research</h2>
  </div>

  <article class="project" id="eddies-upwelling">
    <div class="project__header">
      <p class="project__tag">Boston University · NSF OCE-2343008 · 2022&ndash;2025</p>
      <h3>Physical and biological impacts of eddies in coastal upwelling systems</h3>
    </div>
    <div class="home-grid project__body">
      <div class="home-card">
        <p>Wind-driven coastal upwelling is classically explained by surface Ekman transport, yet mesoscale eddies play a fundamental role in regulating circulation, nutrient distributions, and primary production. This project investigates the physical and biogeochemical mechanisms through which eddies shape coastal upwelling systems, integrating theoretical frameworks, process-oriented numerical simulations, Lagrangian particle tracking, and regional biogeochemical modeling.</p>
        <p>By combining an Eulerian-mean theoretical framework with Lagrangian float tracking, this research reveals how the interplay between Eulerian-mean and eddy-induced circulations regulates the pathways of bottom water reaching the surface over sloping topography, with the relative importance of these circulations governed by the slope Burger number. Passive-tracer experiments further quantify the relative contributions of residual advection and eddy stirring to nutrient supply across different upwelling regimes. Extending these mechanistic insights to the California Current System, carbon budget analyses demonstrate how eddies redistribute biological productivity, enhancing offshore primary production through both stimulation of local production and offshore transport of coastal phytoplankton, while suppressing nearshore production. Together, this project advances our mechanistic understanding of physical–biogeochemical coupling in coastal upwelling systems and highlights the importance of resolving eddy-driven processes in predicting marine ecosystem productivity and carbon cycling.</p>
        <p class="project__refs"><b>Li, D.</b><sup>*</sup>, &amp; Ruan, X. (2024). On the pathways of wind-driven coastal upwelling: Nonlinear momentum flux and baroclinic instability. <i>Journal of Physical Oceanography</i>, 54(1), 63&ndash;79. <a href="https://doi.org/10.1175/JPO-D-23-0098.1">doi:10.1175/JPO-D-23-0098.1</a><br>
        <b>Li, D.</b>, Wei, H., &amp; Ruan, X.<sup>*</sup> (2025). The importance of eddy stirring in wind-driven coastal upwelling. <i>Journal of Physical Oceanography</i>, 55(1), 29&ndash;42. <a href="https://doi.org/10.1175/JPO-D-24-0066.1">doi:10.1175/JPO-D-24-0066.1</a><br>
        <b>Li, D.</b>, Ruan, X.<sup>*</sup>, Pham, A., Damien, P., &amp; Bianchi, D. (2025). Role of eddies in primary production in the California Current System. <i>Geophysical Research Letters</i>, 52(19), e2025GL118614. <a href="https://doi.org/10.1029/2025GL118614">doi:10.1029/2025GL118614</a></p>
      </div>
    </div>
    <div class="project__figures project__figures--row">
      <figure class="home-figure" style="--ar: 1.016;">
        <a href="{{ base_path }}/images/research/research-eddy.jpg"><img src="{{ base_path }}/images/research/research-eddy.jpg" alt="Simulated submesoscale eddy field in a wind-driven coastal upwelling system"></a>
        <figcaption>Submesoscale eddies and fronts generated by wind-driven coastal upwelling.</figcaption>
      </figure>
      <figure class="home-figure" style="--ar: 0.911;">
        <a href="{{ base_path }}/images/research/upwelling-3d-box.jpg"><img src="{{ base_path }}/images/research/upwelling-3d-box.jpg" alt="Three-dimensional view of a wind-driven coastal upwelling simulation over a sloping shelf, with isopycnals outcropping near the coast"></a>
        <figcaption>Cross-shore structure of the same upwelling simulation, with isopycnals and passive tracer outcropping near the coast as upwelled water is stirred offshore by eddies.</figcaption>
      </figure>
      <figure class="home-figure" style="--ar: 0.958;">
        <a href="{{ base_path }}/images/research/research-npp.jpg"><img src="{{ base_path }}/images/research/research-npp.jpg" alt="Eddy-driven changes in primary production and global correlation map"></a>
        <figcaption>Eddy-driven changes in phytoplankton carbon and primary production in the California Current System and across the global ocean.</figcaption>
      </figure>
    </div>
  </article>

  <article class="project" id="coastal-hypoxia">
    <div class="project__header">
      <p class="project__tag">HKUST · OCEAN-HK, Hong Kong RGC Theme-based Research Scheme · 2017&ndash;2022</p>
      <h3>Dynamics and mitigation of coastal hypoxia in the Pearl River Estuary</h3>
    </div>
    <div class="home-grid project__body">
      <div class="home-card">
        <p>Driven by excess nutrient loading and exacerbated by warming-induced stratification, hypoxia (dissolved oxygen below 2 mg L<sup>&minus;1</sup>) has intensified in the coastal transition zone off the Pearl River Estuary. Earlier studies focused on the cycling of excess nutrients and organic matter but largely overlooked the role of the dynamic circulation. As part of the <a href="https://ocean.hkust.edu.hk/">OCEAN-HK</a> project (T21-602/16-R, PI: Jianping Gan), this project investigates the coupled physical&ndash;biological drivers of hypoxia and evaluates strategies for its mitigation. It integrates data from 14 cruises with a ROMS-based physical&ndash;biogeochemical model whose nitrogen-based ecosystem module was extended to include riverine particulate and dissolved organic matter and the filter feeding of cultured oysters.</p>
        <p>This observational&ndash;modeling framework identifies vortex-induced convergence, prolonged residence time and the accumulation of nutrients and organic matter as key drivers of hypoxia formation. It also quantifies how organic matter from the subsurface chlorophyll maximum and from riverine and marine sources contributes to oxygen depletion. Scenario simulations predict how hypoxia responds to variable forcing and climate change, and identify shellfish aquaculture as a promising complement to nutrient reduction. The observations and simulations are integrated into <a href="https://ocean.hkust.edu.hk:8443/SiteMapApi/new/index.jsp">WavyOcean</a>, a &ldquo;dynamic digital mirror&rdquo; of the Guangdong&ndash;Hong Kong&ndash;Macau Greater Bay Area that supports both research and policymaking.</p>
        <p class="project__refs"><b>Li, D.</b>, Gan, J.<sup>*</sup>, Hui, R., Liu, Z., Yu, L., Lu, Z., &amp; Dai, M. (2020). Vortex and biogeochemical dynamics for the hypoxia formation within the coastal transition zone off the Pearl River Estuary. <i>JGR: Oceans</i>, 125(8), e2020JC016178. <a href="https://doi.org/10.1029/2020JC016178">doi:10.1029/2020JC016178</a> (issue cover)<br>
        <b>Li, D.</b>, Gan, J.<sup>*</sup>, Hui, C., Yu, L., Liu, Z., Lu, Z., et al. (2021). Spatiotemporal development and dissipation of hypoxia induced by variable wind-driven shelf circulation off the Pearl River Estuary. <i>JGR: Oceans</i>, 126(2), e2020JC016700. <a href="https://doi.org/10.1029/2020JC016700">doi:10.1029/2020JC016700</a><br>
        <b>Li, D.</b>, Gan, J.<sup>*</sup>, Lu, Z., Cheng, W., Kung, H., &amp; Li, J. (2023). Hypoxia formation triggered by the organic matter from subsurface chlorophyll maximum in a large estuary&ndash;shelf system. <i>Water Research</i>, 240, 120063. <a href="https://doi.org/10.1016/j.watres.2023.120063">doi:10.1016/j.watres.2023.120063</a><br>
        Yu, L., Gan, J.<sup>*</sup>, Dai, M., Hui, C. R., Lu, Z., &amp; <b>Li, D.</b> (2021). Modeling the role of riverine organic matter in hypoxia formation within the coastal transition zone off the Pearl River Estuary. <i>Limnology and Oceanography</i>, 66(2), 452&ndash;468. <a href="https://doi.org/10.1002/lno.11616">doi:10.1002/lno.11616</a><br>
        Yu, L., Gan, J.<sup>*</sup>, <b>Li, D.</b>, Cheng, W., Zhang, Y., Kung, H., Hui, C., &amp; Chen, Z. (2025). Shellfish aquaculture complements nutrient reduction in mitigating climate-exacerbated coastal hypoxia. <i>Environmental Science &amp; Technology</i>, 59(35), 18687&ndash;18695. <a href="https://doi.org/10.1021/acs.est.5c06682">doi:10.1021/acs.est.5c06682</a></p>
      </div>
    </div>
    <div class="project__figures project__figures--row">
      <figure class="home-figure" style="--ar: 1.684;">
        <a href="{{ base_path }}/images/research/research-hypoxia.png"><img src="{{ base_path }}/images/research/research-hypoxia.png" alt="Schematic of hypoxia formation in the Pearl River Estuary coastal transition zone"></a>
        <figcaption>Hypoxia formation in the Pearl River Estuary coastal transition zone, driven by wind, currents, and biogeochemical cycling.</figcaption>
      </figure>
      <figure class="home-figure" style="--ar: 2.468;">
        <a href="{{ base_path }}/images/research/hypoxia-wind-3d.jpg"><img src="{{ base_path }}/images/research/hypoxia-wind-3d.jpg" alt="Bottom dissolved oxygen and hypoxic zones off the Pearl River Estuary under upwelling- and downwelling-favorable winds, with surface salinity and currents"></a>
        <figcaption>Bottom oxygen and hypoxic zones under (a) upwelling-favorable and (b) downwelling-favorable winds, with surface salinity and currents: variable wind-driven shelf circulation shifts where hypoxia develops and dissipates.</figcaption>
      </figure>
    </div>
  </article>
</section>

{% comment %}
<section class="home-section" id="publications">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Publications</p>
    <h2>Selected Work</h2>
  </div>
  <div class="home-card home-card--spaced">
    {% assign selected_publications = site.publications | sort: "date" | reverse %}
    {% for post in selected_publications limit:3 %}
      <article class="publication-preview">
        <p class="publication-preview__meta">{{ post.date | date: "%Y" }}{% if post.venue %} · {{ post.venue }}{% endif %}</p>
        <h3><a href="{% if post.link %}{{ post.link }}{% else %}{{ base_path }}{{ post.url }}{% endif %}">{{ post.title }}</a></h3>
        {% if post.excerpt %}<p>{{ post.excerpt }}</p>{% endif %}
      </article>
    {% endfor %}
    <p class="home-section__link"><a href="{{ base_path }}/publications/">Browse the full publications list</a></p>
  </div>
</section>
{% endcomment %}

<section class="home-section" id="cv">
  <div class="home-section__header">
    <p class="home-section__eyebrow">CV</p>
    <h2>Curriculum Vitae</h2>
  </div>
  <div class="home-grid home-grid--two">
    <div class="home-card">
      <h3>At a Glance</h3>
      <ul class="home-list">
        <li>Affiliation: University of California, Los Angeles</li>
        <li>Email: <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></li>
        <li>Profiles: Google Scholar, ORCID, and ResearchGate</li>
      </ul>
    </div>
    <div class="home-card">
      <h3>Full CV</h3>
      <p>Employment, education, publications, talks, teaching, and awards in one place, with a downloadable PDF.</p>
      <p><a class="btn btn--primary" href="{{ base_path }}/cv/">Open CV Page</a></p>
    </div>
  </div>
</section>

<section class="home-section" id="contact">
  <div class="home-section__header">
    <p class="home-section__eyebrow">Contact</p>
    <h2>Get In Touch</h2>
  </div>
  <div class="home-card">
    <p>The most direct way to reach me is by email at <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>.</p>
    <p>Academic profiles:
      {% if site.author.googlescholar %}<a href="{{ site.author.googlescholar }}">Google Scholar</a>{% endif %}
      {% if site.author.orcid %} · <a href="{{ site.author.orcid }}">ORCID</a>{% endif %}
      {% if site.author.researchgate %} · <a href="{{ site.author.researchgate }}">ResearchGate</a>{% endif %}
      · <a href="https://github.com/{{ site.author.github }}">GitHub</a>
    </p>
  </div>
</section>
