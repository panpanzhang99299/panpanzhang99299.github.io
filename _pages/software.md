---
title: "Software"
permalink: /software/
author_profile: true
---

<style>
.software-page {
  --software-accent: #011F5B;
  --software-rule: rgba(1, 31, 91, .16);
  line-height: 1.7;
}
.software-page section + section { margin-top: 2.75rem; }
.software-page p { margin: 0 0 1rem; }
.software-page h2 {
  margin: 0 0 1rem;
  padding-bottom: .5rem;
  border-bottom: 1px solid var(--software-rule);
  color: var(--software-accent);
  font-size: 1.35em;
  line-height: 1.35;
}
.software-page h3 {
  margin: 1.75rem 0 1rem;
  color: var(--software-accent);
  font-size: 1.1em;
  line-height: 1.4;
}
.software-page .software-badges {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .45rem;
  margin-bottom: 1.25rem;
}
.software-page .software-badges a { display: inline-flex; }
.software-page .software-badges img {
  display: block;
  max-width: 100%;
  height: auto;
}
.software-page .software-award {
  margin: 1.25rem 0;
  padding-left: 1rem;
  border-left: 3px solid var(--software-rule);
}
.software-page .software-references {
  margin: 0;
  padding-left: 1.4em;
}
.software-page .software-references li {
  margin-bottom: 1rem;
  padding-left: .15em;
  overflow-wrap: anywhere;
}
.software-page .software-note {
  display: block;
  margin-top: .3rem;
  font-size: .95em;
}
.software-page a { overflow-wrap: anywhere; }
@media (max-width: 600px) {
  .software-page .software-award { padding-left: .75rem; }
}
</style>

<div class="software-page">

<section aria-labelledby="wdnet-heading">
<h2 id="wdnet-heading">wdnet</h2>

<!-- badges: start -->
<div class="software-badges" aria-label="Package status and related publication">
  <a href="https://github.com/Yelie-Yuan/wdnet/actions"><img src="https://github.com/Yelie-Yuan/wdnet/workflows/R-CMD-check/badge.svg" alt="wdnet R-CMD-check status" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=wdnet"><img src="https://www.r-pkg.org/badges/version-last-release/wdnet" alt="wdnet CRAN release" loading="lazy"></a>
  <a href="https://cran.r-project.org/web/checks/check_results_wdnet.html"><img src="https://badges.cranchecks.info/summary/wdnet.svg" alt="wdnet CRAN check results" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=wdnet"><img src="https://cranlogs.r-pkg.org/badges/grand-total/wdnet" alt="wdnet total CRAN downloads" loading="lazy"></a>
  <a href="https://doi.org/10.6339/23-JDS1110"><img src="https://img.shields.io/badge/JDS-10.6339%2F23--JDS1110-brightgreen" alt="Journal of Data Science software paper" loading="lazy"></a>
</div>
<!-- badges: end -->

<p><strong>wdnet</strong> is an R package for weighted and directed network analysis. The package is publicly available on <a href="https://cran.r-project.org/web/packages/wdnet/index.html">CRAN</a>, with source code on <a href="https://github.com/Yelie-Yuan/wdnet">GitHub</a>.</p>

<p class="software-award"><strong>Software recognition:</strong> wdnet received an honorable mention in the 2023 <a href="https://community.amstat.org/jointscsg-section/awards/john-m-chambers">John M. Chambers Statistical Software Award</a>, presented by the ASA Section on Statistical Computing.</p>

<h3>References</h3>
<ol class="software-references">
  <li>Yuan, Y., Yan, J. and <strong>Zhang, P.</strong> (2021). Assortativity measures for weighted and directed networks. <em>Journal of Complex Networks</em>, <strong>9</strong>(2), cnab017. <a href="https://doi.org/10.1093/comnet/cnab017">DOI</a></li>
  <li><strong>Zhang, P.</strong>, Wang, T. and Yan, J. (2022). PageRank centrality and algorithms for weighted, directed networks. <em>Physica A: Statistical Mechanics and its Applications</em>, <strong>586</strong>, 126438. <a href="https://doi.org/10.1016/j.physa.2021.126438">DOI</a></li>
  <li>Wang, T., Yan, J., Yuan, Y. and <strong>Zhang, P.</strong> (2022). Generating directed networks with predetermined assortativity measures. <em>Statistics and Computing</em>, <strong>32</strong>(5), 91. <a href="https://doi.org/10.1007/s11222-022-10161-8">DOI</a><span class="software-note"><em>Equal contribution.</em></span></li>
  <li>Yuan, Y., Wang, T., Yan, J. and <strong>Zhang, P.</strong> (2023). Generating general preferential attachment networks with R package wdnet. <em>Journal of Data Science</em>, <strong>21</strong>(3), 538–556. <a href="https://doi.org/10.6339/23-JDS1110">DOI</a></li>
  <li>Yuan, Y., Yan, J. and <strong>Zhang, P.</strong> (2024). A strength and sparsity preserving algorithm for generating weighted, directed networks with predetermined assortativity. <em>Physica A: Statistical Mechanics and its Applications</em>, <strong>638</strong>, 129634. <a href="https://doi.org/10.1016/j.physa.2024.129634">DOI</a></li>
</ol>
</section>

<section aria-labelledby="ionet-heading">
<h2 id="ionet-heading">ionet</h2>

<!-- badges: start -->
<div class="software-badges" aria-label="ionet package status">
  <a href="https://github.com/Carol-seven/ionet/actions/workflows/R-CMD-check.yaml"><img src="https://github.com/Carol-seven/ionet/actions/workflows/R-CMD-check.yaml/badge.svg" alt="ionet R-CMD-check status" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=ionet"><img src="https://www.r-pkg.org/badges/version-last-release/ionet" alt="ionet CRAN release" loading="lazy"></a>
  <a href="https://cran.r-project.org/web/checks/check_results_ionet.html"><img src="https://badges.cranchecks.info/summary/ionet.svg" alt="ionet CRAN check results" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=ionet"><img src="https://cranlogs.r-pkg.org/badges/grand-total/ionet" alt="ionet total CRAN downloads" loading="lazy"></a>
</div>
<!-- badges: end -->

<p><strong>ionet</strong> is an R package for analyzing networks constructed from input-output tables. It includes a betweenness centrality measure that incorporates node-specific auxiliary information, along with shortest-path tools and example input-output datasets.</p>

<p>The package is publicly available on <a href="https://cran.r-project.org/package=ionet">CRAN</a>, with source code on <a href="https://github.com/Carol-seven/ionet">GitHub</a>.</p>

<h3>References</h3>
<ol class="software-references">
  <li>Xiao, S., Yan, J. and <strong>Zhang, P.</strong> (2022). Incorporating auxiliary information in betweenness measure for input-output networks. <em>Physica A: Statistical Mechanics and its Applications</em>, <strong>607</strong>, 128200. <a href="https://doi.org/10.1016/j.physa.2022.128200">DOI</a></li>
</ol>
</section>

<section aria-labelledby="grasps-heading">
<h2 id="grasps-heading">grasps</h2>

<!-- badges: start -->
<div class="software-badges" aria-label="grasps package status">
  <a href="https://github.com/Carol-seven/grasps/actions/workflows/R-CMD-check.yaml"><img src="https://github.com/Carol-seven/grasps/actions/workflows/R-CMD-check.yaml/badge.svg" alt="grasps R-CMD-check status" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=grasps"><img src="https://www.r-pkg.org/badges/version-last-release/grasps" alt="grasps CRAN release" loading="lazy"></a>
  <a href="https://cran.r-project.org/web/checks/check_results_grasps.html"><img src="https://badges.cranchecks.info/summary/grasps.svg" alt="grasps CRAN check results" loading="lazy"></a>
  <a href="https://cran.r-project.org/package=grasps"><img src="https://cranlogs.r-pkg.org/badges/grand-total/grasps" alt="grasps total CRAN downloads" loading="lazy"></a>
</div>
<!-- badges: end -->

<p><strong>grasps</strong> (Groupwise Regularized Adaptive Sparse Precision Solution) is an R package for estimating sparse precision matrices in Gaussian graphical models. It combines element-wise and group-wise regularization to support high-dimensional network inference with known group structure.</p>

<p>The package supports lasso, adaptive lasso, and non-convex penalties, including SCAD and MCP, with ADMM-based optimization. It is publicly available on <a href="https://cran.r-project.org/package=grasps">CRAN</a>, with source code on <a href="https://github.com/Carol-seven/grasps">GitHub</a> and tutorials on the <a href="https://shiying-xiao.com/grasps/">package website</a>.</p>

</section>

</div>

