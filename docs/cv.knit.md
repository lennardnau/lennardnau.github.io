---
format:
  pdf:
    pdf-engine: pdflatex
    documentclass: article
    papersize: a4
    geometry: "margin=2cm"
    fontsize: 11pt
    number-sections: false
    colorlinks: true
    linkcolor: "black"
    urlcolor: "black"
    keep-tex: false
    include-in-header:
      text: |
        \usepackage{ebgaramond}   
        \usepackage{titlesec}
        \usepackage{enumitem}
        \usepackage{xcolor}

        % --- section headings
        \titleformat{\section}{\large\scshape}{}{0em}{}[\vspace{1pt}\titlerule]
        \titlespacing{\section}{0pt}{14pt}{5pt}

        % --- tight lists
        \setlist[itemize]{leftmargin=1.2em, itemsep=2pt, topsep=2pt, parsep=0pt}

        % --- entry macros
        \newcommand{\dated}[2]{\noindent\textbf{#1}\hfill#2\par}
        \newcommand{\datedd}[2]{\noindent#1\hfill#2\par}
        \newcommand{\detail}[1]{\vspace{-\parskip}\noindent{\small #1}\par}
        \newcommand{\entryline}[1]{\noindent #1\par}
        \newcommand{\confyear}[2]{\noindent\textbf{#1}: #2\par}
---



<!-- ───────────────────────── HEADER ───────────────────────── -->

```{=latex}
\noindent{\huge\bfseries Lennard Naumann}\\[5pt]
{\small
[lennard.naumann@wzb.eu] \quad$\cdot$\quad
[lennardnau.github.io] \quad$\cdot$}
```

\vspace{2pt}

# Education

\dated{Ph.D., Political Science --- Humboldt Universiy of Berlin}{2023 -- 2027 (expected)}
\detail{DYNAMICS Research Training Group\newline
Dissertation title: \emph{Outgroup avoidance and intergroup relations}\newline
Advisors: Macartan Humphreys, Anita Gohdes, Alexandra Scacco}

\dated{M.Sc., Statistics --- Humboldt Universiy of Berlin}{2019 -- 2023}
\detail{Grade: 1.4 \newline
Exchange semester at ISCTE -- University Institute of Lisbon (2022)}

\dated{B.A., Political Science and Economics --- [Ruprecht-Karls-University of Heidelberg]}{2015 -- 2019}
\detail{Grade: 1.3 \newline
Exchange semester at Xavierian Pontifical University, Bogotá (2017)}

# Employment

\dated{Research Fellow, WZB Berlin Social Science Center}{2023 -- present}

\dated{Research Assistant, WZB Berlin Social Science Center}{2021 -- 2023}

\dated{Research Assistant, Mercator Research Institute on Global Commons and Climate Change (MCC Berlin)}{2020 -- 2021}

# Ongoing projects

\entryline{\textbf{Outgroup Avoidance in Online Dating: Evidence from a Field Experiment}.}

\entryline{\textbf{Chatting Across Divides: LLMs as Agents of Depolarization?}.}

\entryline{\textbf{Political Connections: Measuring Political and Business Elite Networks}, with Lisa Garbe, Yuequan Guo, and Macartan Humphreys.}

\entryline{\textbf{``Native Flight'' in Urban School Districts? Evidence from Primary School Registration Data in Berlin}, with Bernd Beber, Moritz Matzner, and Macartan Humphreys.}

# Publications

\entryline{2024. \href{https://www.wzb.eu/en/article/imbalance-of-power}{\textbf{Towards Genuine Collaboration in International Research}}, with Nora Chirikure. WZB Mitteilungen 184.}

\entryline{2023. \href{https://journals.sagepub.com/doi/full/10.1177/07388942221092126}{\textbf{Power Law Distributions in Intrastate Conflict Intensity Dynamics}}, with Christoph Trinn. Conflict Management and Peace Science 40(4).}

\entryline{2022. \href{https://www.nature.com/articles/s41560-022-01095-6}{\textbf{Attributing Agnostically Detected Large Reductions in Road CO2 Emissions to Policy Mixes}}, with Nicolas Koch, Felix Pretis, Nolan Ritter, and Moritz Schwarz. Nature Energy 7.}

\entryline{n.d.. \href{https://www.wzb.eu/system/files/docs/ped/ipi/Mousa\_Naumann\_Scacco\_Lebanon\_Contact\_Accepted.pdf}{\textbf{Intergroup Contact, Empathy Education, and Refugee-Native Integration in Lebanon}}, with Salma Mousa, and Alex Scacco. Conditionally accepted at the The Economic Journal..}

# Policy and outreach



# Conferences and invited talks

\confyear{2026}{Sekmethoden (DVPW), Berlin-Brandenburg Political Behaviour Workshop, APS, APSA Experimental Section, EPSS}

\confyear{2025}{EPSA, APSA}

# Institutional service

\datedd{WZB Academic Council member}{2024 -- present}

\datedd{Junior researcher representative on the director appointment
committee for a new democracy research department}{2025}

\datedd{Junior researcher representative on the selection committee for
Flexible Funding for Career Development}{2024}




# Grants and scholarships

\datedd{WZB World Merit Fellowship for a research stay at the London School
of Economics (10,689 €)}{2027}

\datedd{APSA Experimental Section Early Career Fellowship (\$500)}{2025}

\datedd{WERASMUS Scholarship for exchange semester in Portugal (1,755 €)}{2022}

\datedd{Full Scholarship of the German Academic Exchange Service for an
exchange semester at the Pontificia Universidad Javeriana, Bogotá
(awarded: 17,425 €; accepted: 9,625 €)}{2017}


# Teaching

Tba

# Language and technical skills

**Languages** — German (native), English (fluent), [OTHER — level].

**Programming & analysis** — R (tidyverse, `estimatr`/`lm_robust`, `fixest`, `ggplot2`, `texreg`, `DeclareDesign`); Python (replication).

**Design & inference** — randomized field & survey experiments; pre-registration; staggered DiD (Callaway--Sant'Anna, TWFE); [conjoint / UESD — keep what applies].

**Tools** — Quarto, LaTeX, Git/GitHub, LimeSurvey, Positron.

