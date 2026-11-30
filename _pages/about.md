---
permalink: /
title: "Chandravardhan Singh Raghaw, Ph.D."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<figure class="home-banner">
  <img src="{{ site.baseurl }}/images/banner-iisc.jpg" alt="Main Building, Indian Institute of Science, Bengaluru" width="1600" height="1063" fetchpriority="high">
  <figcaption>Main Building, Indian Institute of Science, Bengaluru</figcaption>
</figure>

<p class="lead-role">Postdoctoral Researcher &middot; Indian Institute of Science (IISc), Bengaluru</p>
<p class="lead-badges"><span>Multimodal AI</span><span>Medical Imaging</span><span>Vision-Language Models</span><span>Clinical NLP</span></p>

I am a Postdoctoral Researcher at the [AI Centre of Excellence in Healthcare (TANUH)](https://www.tanuh.ai/), Indian Institute of Science (IISc), Bengaluru, working with [Prof. Phaneendra K. Yalavarthy](https://cds.iisc.ac.in/faculty/yalavarthy/).

My research focuses on developing multimodal artificial intelligence systems for medical image understanding, clinical report generation, and healthcare foundation models. I am particularly interested in vision-language learning, clinical knowledge integration, retrieval-augmented generation, and trustworthy AI for medical applications.

I received my Ph.D. in Computer Science and Engineering from the Indian Institute of Technology Indore, where I worked under the supervision of [Dr. Nagendra Kumar](https://sites.google.com/view/nagendrak/). My dissertation, *"Advancing Computer-Aided Medical Diagnosis: Synthesizing Global Context and Local Precision for Pathological Image Analysis of Diverse Imaging Modalities"*, was defended in August 2026.

<div class="statbar" aria-label="Research at a glance">
  <div class="stat"><b>12</b><span>published papers<br><small>7 as first author</small></span></div>
  <div class="stat"><b>1</b><span>CORE A* conference<br><small>EMNLP 2026</small></span></div>
  <div class="stat"><b>10</b><span>Q1 journal articles</span></div>
  <div class="stat"><b>15</b><span>manuscripts under review</span></div>
</div>

Research themes
======

My work sits at one intersection — **multimodal AI for healthcare** — and the themes below are facets of it: learning to align medical images with clinical language, using that alignment to write and verify reports, building the foundation models that make this possible, and keeping every step clinically trustworthy.

<div class="themes">
  <div class="theme">
    <h3><span class="theme__n">1</span> Medical Vision-Language Models</h3>
    <p>Aligning medical images with clinical narratives through multimodal representation learning.</p>
    <ul><li>Vision-language pretraining</li><li>Cross-modal contrastive learning</li><li>Disease-aware alignment</li><li>Clinical knowledge integration</li><li>Multimodal large language models</li></ul>
  </div>
  <div class="theme">
    <h3><span class="theme__n">2</span> Automated Medical Report Generation</h3>
    <p>Clinically reliable report-generation systems across imaging modalities.</p>
    <ul><li>Chest X-ray report generation</li><li>Brain CT report generation</li><li>Abdominal CT report generation</li><li>Ultrasound report generation</li><li>Report evaluation and hallucination reduction</li></ul>
  </div>
  <div class="theme">
    <h3><span class="theme__n">3</span> Medical Foundation Models</h3>
    <p>Developing and evaluating foundation models for medical image understanding.</p>
    <ul><li>Indian brain foundation models (IndiNeuroFM)</li><li>Self-supervised learning</li><li>Joint embedding predictive architectures</li><li>Multimodal foundation models</li><li>Domain adaptation and generalization</li></ul>
  </div>
  <div class="theme">
    <h3><span class="theme__n">4</span> Medical Image Analysis</h3>
    <p>Efficient architectures for classification, segmentation and disease detection.</p>
    <ul><li>Medical image segmentation</li><li>Disease classification</li><li>Transformer-based architectures</li><li>State-space models (Mamba)</li><li>Explainable AI</li></ul>
  </div>
  <div class="theme theme--wide">
    <h3><span class="theme__n">5</span> Clinical Knowledge and Trustworthy AI</h3>
    <p>Grounding models in clinical knowledge and making their outputs verifiable.</p>
    <ul><li>Retrieval-augmented generation</li><li>Knowledge graphs</li><li>Clinical reasoning</li><li>Explainability</li><li>Clinical consistency and hallucination assessment</li></ul>
  </div>
</div>

Selected publications
======

{% include pub-slider.html %}

<p class="see-all">Full list, with filters by type, on the <a href="{{ site.baseurl }}/publications/">Publications</a> page.</p>

News
======
<ul class="news-list">
  <li><time>Nov 2026</time><span>Appointed Principal Investigator (12 Nov 2026) of the ICMR-NINE study <b>Building an Intelligence Layer for Cancer Registry Data of ICMR-NINE Using Foundation Models</b>, in collaboration with ICMR-NINE and the National Cancer Registry Programme (NCRP; MoU dated 07 Oct 2026). Co-I: Dr. Saravanan Vijayakumar (ICMR-NINE). Duration: 12 months. Funding: TANUH Foundation.
    <details>
      <summary>Study details</summary>
      <p><b>Purpose.</b> India's richest cancer dataset is under-used: the NCRP's 48 PBCRs and 362 HBCRs hold decades of records, kept as static files. Analysis is slow and piecemeal, since each question needs its own model and schema. The data are also hard to model: formats differ across sites, staging is often missing, and many registries are small. Foundation models fit these conditions, but need adapting and validating for oncology (survival structure, calibration, fairness).</p>
      <p><b>Aims.</b></p>
      <ol>
        <li><b>Model:</b> use/develop foundation models grounded in registry data to answer trend and projection questions at population and hospital level.</li>
        <li><b>Insight:</b> reason over the data on cancer incidence, treatment and outcomes, including geographical variation.</li>
        <li><b>Platform:</b> build an intelligence layer: a searchable, customisable dashboard with role-based API access.</li>
      </ol>
      <p>Model tasks: imputation of missing fields (stage, follow-up, vital status) with calibrated uncertainty; case-count prediction; PBCR&ndash;HBCR bridging.</p>
      <p><b>Methods.</b> Retrospective, observational, secondary analysis of existing PBCR and HBCR records held by ICMR-NINE under the NCRP. No participants are recruited; records only. Registries, record count and years will be set out in an addendum once ICMR-NINE shares the data and the team profiles it. NCRP variables are de-identified at ICMR-NINE before transfer.</p>
      <ul>
        <li><b>Phase 1, prepare the data:</b> bring records from different registries into one common format and check for gaps.</li>
        <li><b>Phase 2, build the models:</b> train AI models to learn patterns in the registry data.</li>
        <li><b>Phase 3, test and share:</b> check accuracy and fairness on registries the models have not seen, then release through dashboards.</li>
      </ul>
      <p>Metrics: macro-F1, fairness gaps, etc.</p>
      <p><b>Expected impact.</b></p>
      <ul>
        <li><b>Fills gaps in records:</b> estimates missing details such as cancer stage and follow-up. Estimates are clearly marked and original records are never changed.</li>
        <li><b>Quicker answers:</b> one tool to answer questions on cancer cases, trends and survival.</li>
        <li><b>Better planning:</b> shows how cancer differs across regions and over time, to guide cancer-control programmes.</li>
        <li><b>Easy access:</b> simple dashboards for health planners and researchers, shared with ICMR-NINE's approval.</li>
        <li><b>Low risk:</b> uses only anonymised data and shows only summary numbers. It does not benefit individual patients directly; the benefit is to public health.</li>
      </ul>
    </details>
  </span></li>
  <li><time>2026</time><span>Keynote/Invited Speaker at the 9th International Conference on <i>Emerging Technologies in Computer Engineering: Responsible AI and Green Digital Infrastructure for Sustainable FinTech and Smart Societies</i> (ICETCE-2026).</span></li>
  <li><time>Oct 2026</time><span>Participated in the <b>CBR AI Conclave for Healthy Brain Aging</b>, organised by the Centre for Brain Research, IISc Bengaluru, 26&ndash;27 October 2026, J N Tata Auditorium, IISc.</span></li>
  <li><time>Oct 2026</time><span><b>CliQ-RRG</b>, our clinical-knowledge guided, QA-style radiology report generator, accepted at <i>Findings of EMNLP 2026</i>.</span></li>
  <li><time>Aug 2026</time><span>Successfully defended my Ph.D. in Computer Science and Engineering at IIT Indore.</span></li>
  <li><time>Aug 2026</time><span><b>H-SemiS</b>, hierarchical semi- and self-supervised learning for knee osteoarthritis grading, published in <i>Expert Systems with Applications</i>.</span></li>
  <li><time>Jul 2026</time><span>Joined the AI Centre of Excellence in Healthcare (TANUH), IISc Bengaluru, as a Postdoctoral Researcher, working on Indian brain foundation models.</span></li>
  <li><time>Feb 2026</time><span>Received the Best Research Presentation and Best Poster Presentation awards at Symposium 4.0, Dept. of CSE, IIT Indore.</span></li>
  <li><time>Jan 2026</time><span>Best Poster Presentation at the Research and Industrial Conclave (RIC 2026), IIT Indore.</span></li>
  <li><time>Dec 2025</time><span><b>T-MPEDNet</b>, for liver and tumor segmentation in CT, published in <i>Biomedical Signal Processing and Control</i>.</span></li>
  <li><time>Jul 2025</time><span>Best Presentation Award at the IEEE CIS Summer School on Generative AI, IIT Indore.</span></li>
</ul>

Contact
======
<div class="contact-block">
  <p class="contact-line"><i class="fas fa-fw fa-envelope"></i> chandravardhan.raghaw [at] tanuh.ai</p>
  <p class="contact-line"><i class="fas fa-fw fa-map-marker-alt"></i> AI Centre of Excellence in Healthcare (TANUH), Indian Institute of Science, Bengaluru 560012, India</p>
  <p class="contact-note">I am happy to discuss collaborations on medical vision-language models and datasets, reviewing requests, and student projects.</p>
</div>

<blockquote class="motto" lang="hi">
  <p class="motto__hi">“जितना बड़ा संघर्ष होगा, जीत उतनी ही शानदार होगी”</p>
  <p class="motto__en" lang="en">“The larger the struggle, the more glorious the victory.”</p>
  <footer>— Swami Vivekananda</footer>
</blockquote>
