[This is the proposal that was submitted to RSMF Round 1 call, excluding sensitive information (personal and financial details).]

## Summary

R is a language and open-source environment that supports the full data science pipeline: data management, state-of-the-art statistics and visualisation, and production of reports and web applications. R is designed for extension by user-contributed add-on packages, creating a rich ecosystem that evolves over time. R was released under an open-source license in 1995; two years later the R Core Team (R Core) was established to maintain and develop the core codebase,whilst the Comprehensive R Archive Network (CRAN) was established to distribute R and add-on packages.

The R project has been a tremendous success. CRAN has grown to over 22,000 packages. The R Journal, launched in 2009, now publishes around 40 articles annually. R’s TIOBE ranking of 13 (Sep 2025) reflects its wide use relative to other research software, e.g., Fortran (12), Matlab (19), and Julia (30).

Despite this success, R faces significant challenges of sustainability. Since its founding, R Core has doubled to 18members, but many have shifted to a steering role. Of the 9 active committers (≥ 5 commits, Sep 2024 - Aug 2025), four have retired or will retire from full employment in 2026. Five core developers are on the CRAN Team, limiting capacity to distribute core tasks. Only one core developer is directly funded to work on R and this funding is short-term.Meanwhile, links between R Core and the wider community have weakened. The official channels for engagement—mailing lists, Bugzilla and a self-hosted SVN repository—are not those commonly used in modern software development, creating barriers for new contributors. While R enthusiasts follow new releases, they are often unsure how to contribute to development before release.

This project aims to address these challenges. The primary objective is to facilitate R Core mentoring a new cohort of expert contributors. Two core developers are co-leads, with several more mentoring on a voluntary basis. Four mentees are also co-leads, with another four sponsored by their employers: Posit (creators of the RStudio IDE for Rand maintainers of >250 R packages), Google, and A2-Ai. These partners bring expertise in professional software development and experience of open-source community-building.

The second objective is to support broader engagement. This includes developing a code of conduct for the R Project,which is essential for good governance and ensures contributors from underrepresented groups feel welcome. Further actions include exploring alternative platforms for code development that provide an easier on-ramp for contributors and piloting a process for discussion of enhancement proposals. We will sustain recent, successful initiatives to engage a diverse community of contributors: organizing outreach events and maintaining documentation and infrastructure created to facilitate contribution.

The third objective is to improve communication, through blog posts aimed at potential contributors and piloting more inclusive open-source platforms for informal chat and structured discussion.

Finally, the project will address sustainability of the R Foundation, the non-profit behind R. On governance: proposing a new organisational structure and modernising election procedures to encourage wider participation. On finance:diversifying income streams by expanding donation options and exploring automated funding mechanisms

UKRI areas: AHRC, BBSRC, EPSRC, ESRC, MRC, NERC, STFC
Software to be maintained: The R Project for Statistical Computing
Code repository: https://svn.r-project.org/R/
Website: https://www.r-project.org/
Year development started: 1992
Year of first release: 1995
Programming language: R, C, Fortran

## Vision

UK researchers across domains use R for data analysis—minimum counts of articles published Jan - Aug 2025, by funder: NERC: 244, MRC: 136, BBSRC: 97, ESRC: 61, EPSRC: 22, Research England: 11; Innovate UK: 7, AHRC: 5, STFC: 1.R-based packages or web apps are also produced as outputs, e.g., _UK Biobank_ (MRC: £34.7m, Jun 17 - Jun 29). The _Better Methods, Better Research_ call (MRC, Mar 2024) piloted parallel awards of £50k to maintain software critical to funded projects: two awards were made, both to R-based projects (Ref: 1573, 1574).

Given the dependence of UK research on R, it is essential to address the critical sustainability issues faced by the R Project.

We will address the urgent issue of succession in the R Core Team (R Core) by establishing a mentored cohort of expert R contributors. The cohort will regularly interact with R Core mentors, developing the working relationships that are pre-requisite for joining R Core. All project staff will participate in outreach, such as developer sprints and office hours,to build a large, diverse, contributor community.
R is used by millions worldwide in research (Scopus: 40,000 citations Sep 2024 - Aug 2025); university-level teaching(2025/26 modules at all Russell Group universities), and government, non-profit, media and commercial organizations (including Bank of England, ONS, NHS, BBC, and GSK). Therefore, we focus on the pressing challenges of sustainability and maintainability of R, rather than adoption.
Maintainability will be improved by establishing the mentored cohort as a triage team and identifying projects for mentees with long-term benefit, e.g., piloting AI for quality assurance of CRAN packages to reduce human effort.

Several initiatives will advance good practice: implementing a code of conduct, piloting a process for discussing enhancement proposals, evaluating integrated code development platforms, and improving governance of the R Foundation.

## Objectives

The aims and corresponding objectives are as follows:

1. Build collaboration between R Core developers and R contributors with the potential to be future members of RCore.
    * Establish a cohort of expert R contributors, mentored by R Core developers during the project to pass on expertise and provide a pathway for succession.

2. Support broader engagement in R contribution.
    * Develop and implement a code of conduct (CoC) for the R Project.
    * Develop infrastructure that promotes open development and facilitates community contributions via code or comment.
    * Sustain recent initiatives to engage new contributors such as _R Contributor Office Hours_, _R Dev Days_, the _R Development Guide_, and the _R Dev Container_.
    * Maintain existing links with EDIA-focused groups such as _Forwards_, _R-Ladies_, and _rainbowR_.
3. Improve communication between R Core and the wider community.
    * Adopt modern tools to facilitate discussions related to R contribution.
    * Make more use of the R Project blog and social media accounts to engage R users in the process of R development.
4. Improve the sustainability of the R Foundation, the non-profit that supports the R Project.
    * Improve governance structures and processes to work more effectively and increase representation.
    * Develop new funding streams to bring in more income to support sustained development and outreach.

## Timeliness and Sustainability

Sustainability is a pressing issue: four active core developers have retired or will retire employment in 2026. It is important to invest in the next generation while knowledge transfer is possible. A large grant is required to buy out time of several contributors and 2 R Core members. A two-year timeline allows working relationships between the cohort and R Core to develop, and capacity to work on governance and infrastructure improvements necessary for a step change. UK leads Heather Turner and Ella Kaye are currently supported by a fellowship ending June 2026. Delayed funding risks them taking roles that preclude leading a new bid or sustaining current initiatives, causing a loss in momentum.

The R Project is receiving funding from the Sovereign Tech Agency (€392k, Aug 2025–Mar 2027), supporting R Core to address technical debt. This funding has enabled the R Consortium to commit USD 100k to our project (see LoS), since they are temporarily relieved of providing financial support to R Core. Our focus on succession and sustainability complements the STA-funded work. We have considered donations, grants, services and products as income sources.Many require preparatory work, outlined in WP4; some also require a CoC, proposed under WP2. Our model combining funded and partner-sponsored mentees sets a precedent for future company support.

The University of Birmingham will offer HT and EK fixed-term RSE roles if this proposal succeeds, with good prospects of extension, enabling them to continue related work at 5-10% FTE without additional funding. Their focus in this project is on infrastructure and protocols requiring up-front investment and low maintenance. Cohort mentees are committed to ongoing contributions post-RSMF: the funding allows concentrated effort, fosters inter-cohort collaboration and focuses R Core time on specific contributors. Ongoing community outreach will be distributed across the project team and other volunteers.

## EDIA

Both R Core and potential candidates for R Core are predominantly white, men, and from the Global North. We are taking this opportunity to include three people from underrepresented groups in our mentored cohort (of size eight),two of whom are expert R developers with no previous experience contributing to the core codebase. The cohort will seed a Triage Team, which other OSS projects have found effective in improving diversity among core developers. We will also work with a Brazil-based consultancy to support integration of contributed translations, making R more accessible to non-English speakers.

Implementing a project-wide CoC will be an important step towards making people from underrepresented groups feel welcome. Work on infrastructure that promotes open development will address systemic disadvantages, such as inability to travel to interact with R Core. We will sustain recent initiatives successful at introducing a diverse group to R contribution (see Approach > Previous Work). In particular, we will organize hybrid _R Dev Days_ in Europe, the USA and Latin America. Support from the R Consortium (see LoS) enables us to hold 3-day sprints in the UK and USA with generous travel support — we will make a concerted effort to include participants from Asia and Africa here. Several of the project team are members of EDIA-focused groups (_Forwards_, _R-Ladies_, and _rainbowR_), enabling them to promote events to a diverse network.

Adopting modern tools to facilitate discussion will address cultural and language barriers, as they allow editing of comments and use of emoji. Improving communication via the R Blog and social media will engage more people in the process of R development. Finally, updating the governance structures of the R Foundation will give a wider group of people a voice in its activities, including efforts to address EDIA in the R Project and wider community.

## Approach

### Previous Work

R Core was established in 1997. The r-devel mailing list was created that year and remains the official channel for development discussions. Bugzilla has been used for bug reports, patches and feature requests since 2010. Outreach has been conducted through personal collaborations and workshops such as _Directions in Statistical Computing_.

In 2020, Heather Turner (effective Project Lead) convened a meeting with representatives from R Core, Python Core, R Foundation (RF), R Consortium, EDIA groups, and the wider R community, to identify barriers to contribution and strategise responses. The R Contribution Working Group (RCWG) was formed as a result. All project staff have engaged with RCWG activities as organisers, facilitators, mentors or participants. The work gained momentum through HT’s 2021 RSE Fellowship, _Sustainability & EDI in the R Project_, enabling dedicated leadership.

RCWG outreach has included:
* _Collaboration Campfires_ (online, 88 participants: 100% underrepresented);
* _R Project Sprint 2023_ (in-person, 3 days, 11 core developers, 44 contributors: >50% underrepresented);
* 8 _R Dev Days_ (mixed format, 137 participants: >45% underrepresented);
* 3 _C Study Groups_ (online, 50 participants), 4 tutorials (_useR!_ 2021 and 2024, >100 participants), monthly _R Contributor Office Hours_ (65 participants since 2022).

RCWG infrastructure includes: _R Contribution Website_ ([contributor.r-project.org](https://contributor.r-project.org/)), _R Contributors Slack_, _Weblate_ for translations, _R Development Guide_, and the _R Dev Container_ (providing a development environment to use locally or through GitHub Codespaces).

This work has broadened and diversified R’s contributor base, supporting ad-hoc contributions and facilitating greater interaction with R Core. However, it has been less effective in fostering sustained contribution, or getting people closer to joining R Core. This project gathers R Core members, expert R developers and experienced community managers to address this challenge. We will sustain initiatives that have proved successful in engaging newcomers, whilst turning our focus to experienced developers, and work on infrastructure and governance issues, to make the core activities more open and inclusive.

### Work Packages

The work packages below map directly to our aims and objectives.

#### WP1: Mentoring Expert Contributors

A cohort of expert R developers (Co-leads: Gabriel Becker, Kylie Bemis, Mikael Jagan, Jeroen Ooms; Partner-sponsored developers: see Capacity to Deliver/LoS) will dedicate time for R contribution, mentored by R Core (Co-leads: Peter Dalgaard. Simon Urbanek; Other R Core: see Capacity to Deliver/LoS).

1.1 Triage and Fix Issues (Mentees: 5%FTE; Mentors: 1.25%FTE)

Distribute topics on Bugzilla across the cohort, to triage for attention by R Core, the cohort, or wider community.Establish triage group with permissions to label and close bugs.

Outputs:
* \>400 issues brought current (~500 open).
* New triage group on Bugzilla.

1.2 Mentored Projects Supporting Maintenance/Development (Mentees: 15%FTE; Mentors: 7.5%FTE)

Example project: _Extended Testing of R-devel_

Test the development version of R with runtime checks (write barrier verification, `gctorture`, AddressSanitizer, UndefinedBehaviorSanitizer, source reference tracking).

Outputs:
* Community-maintained testing infrastructure
* Bug reports confirmed by human analysis

Further project proposals with R Core support and interest from mentees include:

* Piloting GitHub actions to build and check CRAN packages on Windows arm64
* Using generative AI to enhance CRAN checks
* Reviewing the accuracy of special mathematical functions in R
* Testing ALTREP and C-level access patterns
* Modernising the CRAN website

#### WP2: Supporting Broader Engagement

Led by Heather Turner and Ella Kaye, with steering from PD, SU. Task 2.2.1 outsourced to the Brazilian-Portuguese translation team, via
_R6 Estatística e Treinamentos_ (R6).

2.1 Project-wide Code of Conduct (HT: 7.5%FTE, EK: 2.5%FTE)

Review CoCs from related projects. e.g., Python Software Foundation (PSF), Bioconductor. Draft CoC and enforcement procedures for RF approval.

Outputs:

* Published CoC and procedures
* Inaugural CoC committee

2.2 Development infrastructure

2.2.1 Translations infrastructure (R6: 10%FTE)

Prepare translation patches, maintain _Weblate_ instance, improve integration of translations.

Outputs:
* Patches for R-4.6.0 and R-4.7.0
* Process to prepare patches for recommended packages (distributed with R binaries)
* Protocol, scripts or a continuous integration process that makes integration smoother

2.2.2 Enhancements discussion process (HT: 7.5%FTE, EK: 2.5%FTE, PD, SU: 0.625%FTE)

Review processes from other projects, e.g., Python Enhancement Proposals, Rust’s Request for Comments. Propose and pilot a process for R.

Outputs:
* Pilot workflow
* Evaluation report

2.2.3 Integrated development platform (HT: 7.5%FTE, EK: 2.5%FTE, PD, SU: 0.625%FTE)

Review options for integrated development platforms that facilitate contribution via issue tracking, discussions, CI/CD,pull/merge requests and code review. Propose an option for R, addressing any technical barriers to switching.

Outputs:
* Proposal including pros and cons.

2.3 RCWG initiatives

2.3.1 Outreach events (HT:15%FTE, EK:7.5%FTE)

Organize events for both new and experienced contributors.

Outputs:
* Monthly _R Contributor Office Hours_
* Two 3-day _R Project Sprints_
* ≥ 2 _R Dev Days per year_

2.3.2 Contributor infrastructure (HT: 5%FTE, EK: 2.5%FTE)

Maintain the _R Development Guide_ and _R Dev Container_.

Outputs:
* Close >10 issues on each repository (~20 open issues each).

2.4 EDIA groups (HT: 2.5%FTE, EK: 2.5%FTE)

Lead/participate in EDIA-focused groups: 
* _Forwards_ (RF taskforce on underrepresented groups): HT (chair), EK
* R-Ladies (Women and gender minorities community): HT, EK
* rainbowR (LGBTQ+ community): EK (co-lead)

Outputs:
* \>40% contributors from underrepresented groups at outreach events

#### WP3: Improving Communication

3.1 Open source chat platform (HT: 1.25%FTE, EK: 1.25%FTE)

Deploy Zulip to replace R Contributor Slack for informal chat. Migrate users and automations.

Outputs:
* Cloud-hosted Zulip for the R project

3.2 Discussion forum (HT: 2.5%FTE, EK: 2.5%FTE)

Pilot Discourse as an alternative to the r-project mailing lists: _r-devel_ (R development), _r-help_ and _r-package-devel_. Evaluate whether special interest groups would be better as Zulip streams or Discourse categories.

Outputs:
* Cloud-hosted Discourse for the R Project

3.3 Expanding use of R Project online presence (HT: 2.5%FTE, EK: 2.5%FTE, mentees ad-hoc)

Expand use of the R Project website, R Blog ([blog.r-project.org](https://blog.r-project.org/)) and RF social media accounts (LinkedIn, Bluesky, Mastodon) to engage potential contributors.

Outputs:
* Clearer signposting on [r-project.org](https://www.r-project.org/)
* ≥ 2 blog posts per year aimed at potential contributors
* Improved process for sharing information between R Core and social media managers

#### WP4: Sustainability of the R Foundation

4.1 Governance (HT: 7.5%FTE)

Update RF statutes to accommodate online voting (e.g., ElectionBuddy) and asynchronous meetings (with shorter voting periods). Propose new organisational structure, enabling wider representation (e.g., community nominations,expanded voting eligibility) and reducing burden on serving members (e.g., limited term on committees).

Outputs:
* Updated RF statutes
* Proposal for new structure

4.2 Funding (HT: 5%FTE)

Establish new channels for donating to the RF, such as GitHub Sponsors and Benevity (employee giving platform); promote to individuals. Develop sponsorship packages similar to those launched by PSF; promote to companies and organizations. Engage with automated funding platforms such as GitHub Sponsors and _thanks.dev_ to recognise the R ecosystem.

Outputs:
* New channels for donation
* Sponsorship packages
* Blog and social media posts

### Timeline

WP1: Mentees will be assigned issue categories in Q1 and expected to triage all open issues in Year 1, then manage incoming issues. Each will develop a workplan in Q1, reviewed quarterly, accommodating projects of different durations.

WP2: A CoC and associated protocols will be drafted in Q1, with RF approval expected mid-year and enforcement from2027. This allows time for revision and preparations such as establishing a CoC committee. R6 will create a translations patch for R-4.6.0 (Apr 2026), then improve the process to merge translations for R-4.7.0 (Apr 2027), afterwards refining for future years. An enhancements discussion process will be proposed in Q3, followed by revisions and preparations in Q4, before implementation and launch (under the new CoC) in Q5. Integrated development platforms will be reviewed in Q6, with a proposal discussed through the new enhancements process in Q7-Q8. Outreach will include monthly _R Contributor Office Hours_ and RCWG meetings, plus 

* _R Dev Days_: June 2026 (_RencontresR_, Nantes; _CascadiaR_, Portland), December 2026 (LatinR, online), June 2027 (_RencontresR_, France), and December 2027 (_LatinR_, in-person).
* _R Project Sprints_: September 2026 (3 days, Birmingham, co-hosted with R Core meeting), September 2027 (3 days, Northeast USA)

Work on the _R Dev Container_ will align with Google Summer of Code (GSoC), while _R Development Guide_ updates will be prioritized year-end. Participation in EDIA groups will be ongoing, including monthly _Forwards_ and _rainbowR_ meetings.

WP3: The Zulip will be launched in Q1, initially using the R Contributors Slack CoC, superseded by the project-wide CoC once in force. The Discourse will be launched in Q5, avoiding overloading people with new tools and enabling the Discourse to launch under the new CoC. Work on the online presence will be continuous, with concentrated activity in Q2 and Q6, to plan ahead and allow time for impact.

WP4: Updates to the RF statutes will be proposed in Q1, to be approved at the 2026 general assembly (run every 2years). New funding streams will be developed in Q2-Q4, prioritising non-automated channels ready for Year-End Giving. Governance reforms will be addressed in Year 2, allowing time for consultation and a proposal to be made to the 2028 general assembly.

### Management

WP1: The cohort will be given elevated privileges to label and close issues, allowing triage and fixes to be tracked in Bugzilla. Projects may be proposed by any R Core member or mentee: ideas are being discussed and prioritized.Mentees will be encouraged to work in small groups. Mutually agreed projects and outputs will be defined in individual workplans, reviewed quarterly with PD and SU. Small contributions (issues reported, patches submitted/accepted) will be tracked through Bugzilla, while larger ones (e.g., test infrastructure) will be reported as direct outputs. KB (16.6%FTE) will take on less triage work than GB, JO, and MJ (20%FTE). Workloads for partner-sponsored mentees will be agreed individually, with some focusing on issue triage/fixing and others on mentored projects.

WP2 & WP3: HT and EK will lead this work in collaboration with the RCWG (HT: chair) and RF (HT: board member),allowing opportunity for input on proposals and new platforms, and for engagement with outreach and communication efforts. PD and SU will steer tasks requiring R Core approval. Progress will be evaluated against the stated outputs. Engagement will be monitored by tracking new contributors and contributions attributable to these WPs.

WP4: HT will lead this work in consultation with fellow RF members. Aside from the stated outputs, income attributable to this WP will be monitored.

For HT and EK, this project will represent 70% and 60% of their work time, respectively, therefore 5%FTE is reserved forR contribution or CPD, to maintain technical expertise. As effective PL, HT is allocating 5%FTE for project management.


### Impact

WP1: Issue triage will identify tasks for outreach events/new contributors. Projects reducing burden on people or processes, or supporting other WPs, will be prioritized. For example, GitHub actions for CRAN tests could lessen reliance on RF-supported infrastructure.

WP2: A CoC will support outreach and make the R Project eligible to become a NumFOCUS Affiliated Project, opening access to microgrants (up to USD30k/yr) for future development and outreach. Work on the translations process will ensure timely integration of community contributions, often from new contributors. Proposing an alternative development platform via the enhancements process will pilot and validate that process. Mentees will help facilitate office hours on rotation, with monthly sessions for EMEA/APAC and AMER regions. All outreach events will be hybrid or virtual, with venues covering three continents and all team members funded to attend at least one event a year in person. Participation in EDIA groups will foster diverse engagement.

WP3: Zulip and Discourse both allow interaction via email, preferred by many R Core developers and long-term contributors. Promoting this option will encourage wider adoption and greater interaction across experience levels(with newer contributors generally preferring chat/discussion platforms over email). Mentees will co-author blog posts and contribute items for social media.

WP4: Improving governance and financing of the RF enables it to be more effective in leading the R Project forward and raising funds to support the sustainability of R.

## Workplan

<img width="1000" height="707" alt="RSMF - Full Proposal - Workplan" src="https://github.com/user-attachments/assets/41ed7df0-6f7f-42dd-9c39-2569b5c28669" />

## Capability to deliver

[Biographical information on team members]

## Letters of Support

[Letters attached from project partners]

## Justification of Resources

[Budget with justification of budget items]

## Evidence of lead organisation approval

[Sign-off documentation]

## Core Team

[Metadata on core team members]

## Project Partners

[Metadata on project partners]