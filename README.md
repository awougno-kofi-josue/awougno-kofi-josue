<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:0284C7&height=210&section=header&text=AWOUGNO%20KOFI%20YOSUA&fontSize=36&fontColor=FFFFFF&fontAlignY=38&desc=Applied%20Mathematics%20Researcher%20%7C%20Full-Stack%20Developer%20%7C%20Data%20Scientist&descSize=16&descAlignY=60&animation=fadeIn" width="100%" alt="Header Banner" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=1000&color=0284C7&center=true&vCenter=true&width=780&lines=MS+in+Mathematics+%40+COMSATS+University+Islamabad;Fluid+Mechanics+%7C+Mathematical+Epidemiology+%7C+Numerical+Analysis;Full-Stack+Engineering+%3A+FastAPI%2C+Laravel%2C+React%2C+PostgreSQL%2C+MySQL;Data+Science+%26+Analytics+%3A+Python%2C+SQL%2C+Scikit-Learn%2C+Deep+Learning" alt="Animated Subtitle" />
</div>

<p align="center">
  <a href="https://kofi-portfolio.pages.dev/"><img src="https://img.shields.io/badge/Portfolio-kofi--portfolio.pages.dev-0F172A?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://chezmoitogo.tech/"><img src="https://img.shields.io/badge/ChezmoiTogo-chezmoitogo.tech-1E3A8A?style=for-the-badge" alt="ChezmoiTogo" /></a>
  <a href="mailto:kofiyosuaawougno@gmail.com"><img src="https://img.shields.io/badge/Email-kofiyosuaawougno%40gmail.com-0284C7?style=for-the-badge" alt="Email" /></a>
</p>

---

### Research Focus & Mathematical Formulations

My research connects physical and biological modeling with high-efficiency numerical solvers across three core pillars:

#### 1. Fluid Mechanics & Conservation Laws
Analytical and computational modeling of viscous fluid dynamics governed by the three fundamental conservation laws:

- **Conservation of Mass (Continuity Equation):**

$$\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{V}) = 0$$

- **Conservation of Linear Momentum (Navier-Stokes Equations):**

$$\rho \left( \frac{\partial \mathbf{V}}{\partial t} + (\mathbf{V} \cdot \nabla)\mathbf{V} \right) = -\nabla p + \mu \nabla^2 \mathbf{V} + \rho \mathbf{g}$$

- **Conservation of Energy:**

$$\rho c_p \frac{DT}{Dt} = k \nabla^2 T + \tau : L$$

---

#### 2. Mathematical Epidemiology (Ross-Macdonald & Vector-Control Dynamics)
Formulation of vector-borne compartmental dynamical systems, insecticide-treated net (ITN) intervention thresholds, and global asymptotic stability via Lyapunov methods:

$$\begin{cases}
\dfrac{dI_h}{dt} = a b \dfrac{M}{N} I_m (1 - I_h) - r I_h \\
\dfrac{dI_m}{dt} = a c I_h (1 - I_m) - \mu_m I_m
\end{cases}, \qquad \mathcal{R}_0 = \frac{m a^2 b c}{r \mu_m}$$

---

#### 3. Numerical Analysis & Stabilized Runge-Kutta Schemes
Design and benchmarking of explicit and stabilized Runge-Kutta integrators (from classical RK4 to RKC2, IMPRKC2, and Kofi-Chebyshev Combination schemes) for stiff ODEs and 1D advection-diffusion PDEs $y' = f(t, y)$:

$$y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

$$\begin{aligned}
k_1 &= f(t_n, y_n),\  & k_2 &= f\!\left(t_n + \frac{h}{2}, y_n + \frac{h}{2}k_1\right) \\
k_3 &= f\!\left(t_n + \frac{h}{2},   y_n + \frac{h}{2}k_2\right), &  \ k_4 &= f(t_n + h, y_n + h k_3)
\end{aligned}$$

---

### Publications, Preprints & Manuscripts

- **Preprint (Zenodo) — Biofluid Mechanics & Hydrodynamics:**  
  [*How Fast Does an Intravenous Drip Really Flow? A Viscous-Flow Model of Gravity-Driven Infusion Through Narrow Tubes*](https://zenodo.org/records/24858304) — **Kofi Yosua AWOUGNO** (Dec 2026)  
  Series-connected Hagen-Poiseuille modeling ($Q = \dfrac{\pi R^4 \Delta P}{8 \mu L}$), Reynolds regime transition diagnostics, entrance-length bounds, and reservoir-drainage dynamics ([Direct PDF](https://zenodo.org/records/24858304/files/Intravenous_infusion_paper.pdf)).

- **Under Review (JMAM) — Mathematical Epidemiology & Global Stability:**  
  *Global Stability Analysis and Insecticide-Treated Net (ITN) Coverage Thresholds in a Ross-Macdonald Malaria Transmission Model Calibrated to Togo* — **Kofi Yosua AWOUGNO**  
  Derivation of the basic reproduction number $\mathcal{R}_0$, global asymptotic stability of disease-free and endemic equilibria, RK4 numerical validation, and Bayesian parameter calibration ([Code & Simulation Repository](https://github.com/awougno-kofi-josue/togo-malaria-itn-model)).

- **Manuscript in Preparation — Numerical Analysis:**  
  *Kofi-Chebyshev Combination Methods: Optimised Stage Weights for Explicit Stabilised Runge-Kutta Schemes*  
  Construction of extended real-axis stability domains using shifted Chebyshev polynomials $T_s(w_0 + w_1 z)$ and comparative benchmarks against RKC2 and IMPRKC2 on advection-diffusion systems ([Official Code Repository](https://github.com/awougno-kofi-josue/KCC-2-Method-s-codes)).

---

### Technical Stack

**Languages & Scientific Typesetting**  
![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-0284C7?style=flat-square&logo=latex&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=flat-square&logo=javascript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1E3A8A?style=flat-square&logo=postgresql&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-0284C7?style=flat-square&logo=php&logoColor=white)

**Data Science, Deep Learning & Data Analysis**  
![NumPy](https://img.shields.io/badge/NumPy-0F172A?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-1E3A8A?style=flat-square&logo=scipy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-0284C7?style=flat-square&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-0F172A?style=flat-square&logo=scikitlearn&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep_Learning_%26_Neural_Networks-1E3A8A?style=flat-square&logo=tensorflow&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0284C7?style=flat-square&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0F172A?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-1E3A8A?style=flat-square&logo=jupyter&logoColor=white)

**Frontend, Backend & Databases**  
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-1E3A8A?style=flat-square&logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0284C7?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-0F172A?style=flat-square&logo=redis&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-1E3A8A?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-0284C7?style=flat-square&logo=mysql&logoColor=white)

**Infrastructure, DevOps & Cloud**  
![Docker](https://img.shields.io/badge/Docker_Compose-0F172A?style=flat-square&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy_Server-1E3A8A?style=flat-square&logo=caddy&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_LTS-0284C7?style=flat-square&logo=ubuntu&logoColor=white)
![Azure Virtual Machines](https://img.shields.io/badge/Azure_VM-0F172A?style=flat-square&logo=microsoftazure&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-1E3A8A?style=flat-square&logo=cloudflare&logoColor=white)

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://chezmoitogo.tech/">ChezmoiTogo (chezmoitogo.tech)</a></strong><br/>
      <em>Full-Stack Production Marketplace | FastAPI, PostgreSQL, Redis, Docker, Caddy</em><br/><br/>
      End-to-end web and mobile real estate marketplace for Lomé, Togo featuring neighborhood/budget search, GPS property pinning, verification trust badges, real-time multimedia messaging, and OTP anti-spam protection deployed on Azure Ubuntu LTS.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/library-archive-platform">library-archive-platform</a></strong><br/>
      <em>Full-Stack Engineering | PHP, Laravel, React, MySQL</em><br/><br/>
      Digital library and document archive management system (<a href="https://github.com/awougno-kofi-josue/library-archive-frontend">Frontend Client</a> | <a href="https://kofi-portfolio.pages.dev/">Live Portfolio</a>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/credit-card-fraud-detection">credit-card-fraud-detection</a></strong><br/>
      <em>Data Science &amp; ML Engineering | Python, Scikit-Learn, PostgreSQL, FastAPI</em><br/><br/>
      Leak-free fraud detection pipeline on 284,807 transactions with cost-sensitive threshold optimization, PostgreSQL analytics &amp; drift monitoring, interactive dashboard, and FastAPI scoring endpoint.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/telco-customer-churn">telco-customer-churn</a></strong><br/>
      <em>Data Analysis &amp; Predictive Modeling | Python, Scikit-Learn, SQL</em><br/><br/>
      End-to-end churn prediction combining exploratory data analysis, feature engineering, imbalanced classification, retention cost analysis, and interactive reporting.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/TikTok-Claim-vs-Opinion-Classifier">TikTok-Claim-vs-Opinion-Classifier</a></strong><br/>
      <em>NLP &amp; Machine Learning | Python, Scikit-Learn</em><br/><br/>
      End-to-end Natural Language Processing classification pipeline distinguishing verifiable factual claims from subjective opinions in video transcripts.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/togo-malaria-itn-model">togo-malaria-itn-model</a></strong><br/>
      <em>Mathematical Epidemiology | Python, NumPy, SciPy, RK4</em><br/><br/>
      Dynamical simulations, global stability verification, and Bayesian calibration scaffolding for Ross-Macdonald malaria transmission with insecticide-treated net interventions.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/KCC-2-Method-s-codes">KCC-2-Method-s-codes</a></strong><br/>
      <em>Numerical Analysis | Python, NumPy, SciPy</em><br/><br/>
      Official Python implementation and stability benchmarks for Kofi-Chebyshev Combination explicit stabilized Runge-Kutta schemes applied to stiff ODEs and advection-diffusion PDEs.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/awougno-kofi-josue/numerical-optimization-algorithms">numerical-optimization-algorithms</a></strong><br/>
      <em>Mathematical Optimization | Python, Jupyter</em><br/><br/>
      Algorithmic implementations of the Simplex method for linear programming, Gradient Descent optimization, and iterative root-finding solvers.
    </td>
  </tr>
</table>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,50:1E3A8A,100:0F172A&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
