---
title: "Research Team"
permalink: /people/
author_profile: true
---

<style>
.research-team { --team-accent: #087f83; }
.research-team .team-intro { max-width: 65ch; margin-bottom: 2rem; }
.research-team .team-section { margin-top: 2.5rem; }
.research-team .team-section > h2 { margin-bottom: 1.5rem; }
.research-team .team-member {
  display: grid;
  grid-template-columns: 120px minmax(0, 1fr);
  gap: 1.5rem;
  padding-bottom: 2rem;
  margin-bottom: 2rem;
  border-bottom: 1px solid rgba(128, 128, 128, .25);
}
.research-team .team-member:last-child { border-bottom: 0; margin-bottom: 0; }
.research-team .team-photo { display: block; width: 120px; height: auto; border-radius: 10px; }
.research-team .team-body { min-width: 0; }
.research-team .team-body h3 { margin: 0 0 .25rem; color: var(--team-accent); }
.research-team .team-role { margin: 0 0 .75rem; font-weight: 600; }
.research-team .team-body p { margin-top: 0; margin-bottom: .75rem; }
.research-team .team-work { margin-top: 1.25rem; }
.research-team .team-work h4 { margin: 0 0 .75rem; font-size: 1em; }
.research-team .team-work ol { margin: 0; padding-left: 1.25rem; }
.research-team .team-work li { margin-bottom: .9rem; overflow-wrap: anywhere; }
.research-team .team-award { display: block; margin-top: .3rem; }
@media (max-width: 600px) {
  .research-team .team-member { grid-template-columns: 1fr; gap: 1rem; }
  .research-team .team-photo { width: 100px; }
}
</style>

<div class="research-team">
<p class="team-intro">I am fortunate to mentor and collaborate with talented students and trainees. Meet our current team and former students, and explore the research and software we have developed together.</p>

<section class="team-section" aria-labelledby="current-students">
<h2 id="current-students">Current Students</h2>
<article class="team-member">
<img class="team-photo" src="{{ '/images/ZongyueTeng.jpeg' | relative_url }}" alt="Zongyue Teng" width="120" loading="lazy">
<div class="team-body">
<h3>Zongyue Teng</h3>
<p class="team-role">Ph.D. student · Expected 2029</p>
<p>Department of Biostatistics, Vanderbilt University Medical Center.</p>
<p><strong>Co-advisor:</strong> Dr. <a href="https://www.vumc.org/biostatistics/person/dandan-liu">Dandan Liu</a>.</p>
<p>Previously an M.S. student in the department (2026); continued in the Ph.D. program.</p>
<div class="team-work"><h4>Selected publications and software</h4>
<ol>
      <li><strong>Teng, Z.</strong>, Yan, J., Liu, D. and <strong>Zhang, P.</strong> (2026+). 
      When does the silhouette score work? A comprehensive study in network clustering (under review). 
      <span class="team-award"><strong><em>(Second place for the 2026
      <a href="https://community.amstat.org/tsig/events/papercompetition">Clifford Spiegelman Student Paper Competition</a>)</em></strong></span></li>

      <li><strong>Teng, Z.</strong>, Liu, D. and <strong>Zhang, P.</strong> (2026). 
      SIGNET: Signed Network Spectral Clustering Algorithm. R package version 0.0.0.9. 
      <a href="https://github.com/zongyue-teng/SIGNET"><strong>GitHub</strong></a></li>
    </ol>
</div>
</div>
</article>

<article class="team-member">
<img class="team-photo" src="{{ '/images/NuoHu.jpg' | relative_url }}" alt="Nuo (Amber) Hu" width="120" loading="lazy">
<div class="team-body">
<h3>Nuo (Amber) Hu</h3>
<p class="team-role">M.S. student · Expected 2027</p>
<p>Department of Biostatistics, Vanderbilt University Medical Center.</p>
</div>
</article>
</section>

<section class="team-section" aria-labelledby="former-masters">
<h2 id="former-masters">Former Master's Students</h2>
<article class="team-member">
<img class="team-photo" src="{{ '/images/YiqingPan.jpg' | relative_url }}" alt="Yiqing Pan" width="120" loading="lazy">
<div class="team-body">
<h3>Yiqing Pan</h3>
<p class="team-role">M.S. · 2026</p>
<p>Department of Biostatistics, Vanderbilt University Medical Center.</p>
<p><strong>First placement:</strong> Ph.D. student in Epidemiology and Biostatistics, Indiana University (Bloomington).</p>
<div class="team-work"><h4>Selected publications and software</h4>
<ol>
      <li><strong>Pan, Y.</strong>, Xie, S. X., Jefferson, A. L. and <strong>Zhang, P.</strong> (2026+). 
      Statistical and deep learning methods for missing covariates: A comparative review with applications to Alzheimer’s disease research (under review).</li>

      <li><strong>Pan, Y.</strong> and <strong>Zhang, P.</strong> (2026). 
      DLimpute: Deep Learning Methods for Missing Data Imputation. R package version 0.0.0.9. 
      <a href="https://github.com/paayq/DLimpute"><strong>GitHub</strong></a></li>
    </ol>
</div>
</div>
</article>
</section>

<section class="team-section" aria-labelledby="collaborative-mentorship">
<h2 id="collaborative-mentorship">Former Ph.D. Students (Collaborative Mentorship)</h2>
<article class="team-member">
<img class="team-photo" src="{{ '/images/YelieYuan.jpg' | relative_url }}" alt="Yelie Yuan" width="120" loading="lazy">
<div class="team-body">
<h3>Yelie Yuan</h3>
<p class="team-role">Ph.D. · 2023</p>
<p>Department of Statistics, University of Connecticut.</p>
<p><strong>Advisor:</strong> Dr. <a href="https://statistics.uconn.edu/person/jun-yan/">Jun Yan</a>.</p>
<p><strong>Dissertation:</strong> On assortativity of weighted directed networks.</p>
<div class="team-work"><h4>Selected publications and software</h4>
<ol>
      <li><strong>Yuan, Y.</strong>, Yan, J. and <strong>Zhang, P.</strong> (2021). 
      Assortativity measures for weighted and directed networks. 
      <em>Journal of Complex Networks</em>, <strong>9</strong>(2), cnab017. 
      <a href="https://doi.org/10.1093/comnet/cnab017"><strong>DOI</strong></a></li>

      <li>Wang, T., Yan, J., <strong>Yuan, Y.</strong> and <strong>Zhang, P.</strong> (2022). 
      Generating directed networks with predetermined assortativity measures. 
      <em>Statistics and Computing</em>, <strong>32</strong>(5), 91. 
      <a href="https://doi.org/10.1007/s11222-022-10161-8"><strong>DOI</strong></a> 
      <span class="team-award"><strong><em>(Equal contribution)</em></strong></span></li>

      <li><strong>Yuan, Y.</strong>, Wang, T., Yan, J. and <strong>Zhang, P.</strong> (2023). 
      Generating general preferential attachment networks with R package wdnet. 
      <em>Journal of Data Science</em>, <strong>21</strong>(3), 538–556. 
      <a href="https://doi.org/10.6339/23-JDS1110"><strong>DOI</strong></a></li>

      <li><strong>Yuan, Y.</strong>, Yan, J. and <strong>Zhang, P.</strong> (2024). 
      A strength and sparsity preserving algorithm for generating weighted, directed networks with predetermined assortativity. 
      <em>Physica A: Statistical Mechanics and its Applications</em>, <strong>638</strong>, 129634. 
      <a href="https://doi.org/10.1016/j.physa.2024.129634"><strong>DOI</strong></a></li>

      <li><strong>Yuan, Y.</strong>, Wang, T., Yan, J. and <strong>Zhang, P.</strong> (2024). 
      wdnet: Weighted and Directed Network. R package version 1.2.3. 
      <a href="https://cran.r-project.org/web/packages/wdnet/index.html"><strong>CRAN</strong></a> 
      <span class="team-award"><strong><em>(Honorable mention for the 2023 
      <a href="https://community.amstat.org/jointscsg-section/awards/john-m-chambers">John M. Chambers Statistical Software Award</a>)</em></strong></span></li>
    </ol>
</div>
</div>
</article>

<article class="team-member">
<img class="team-photo" src="{{ '/images/SydneyLouit.jpg' | relative_url }}" alt="Sydney Louit" width="120" loading="lazy">
<div class="team-body">
<h3>Sydney Louit</h3>
<p class="team-role">Ph.D. · 2025</p>
<p>Department of Statistics, University of Connecticut.</p>
<p><strong>Advisor:</strong> Dr. <a href="https://statistics.uconn.edu/person/jun-yan/">Jun Yan</a>.</p>
<p><strong>Dissertation:</strong> Covariate-assisted stochastic block models: Feature selection and latent factors.</p>
<div class="team-work"><h4>Selected publications and software</h4>
<ol>
      <li><strong>Louit, S.</strong>, Clark, E. A., Gelbard, A. H., Vivek, N., Yan, J. and <strong>Zhang, P.</strong> (2025). 
      CALFSBM: A covariate-assisted latent factor stochastic block model. 
      <em>Physica A: Statistical Mechanics and its Applications</em>, <strong>667</strong>, 130536. 
      <a href="https://doi.org/10.1016/j.physa.2025.130536"><strong>DOI</strong></a> 
      <span class="team-award"><strong><em>(Winner of the 2025 JSM student paper award from the ASA sections on SPES and Q&P)</em></strong></span></li>
    </ol>
</div>
</div>
</article>
</section>
</div>
