# UK Public Sector Graduate Schemes – Repository

This repository contains the Markdown source, build tooling, and static assets that power [publicsectorgradschemes.co.uk](https://publicsectorgradschemes.co.uk). The published site is generated directly from the Markdown content in this file.

## Development

### Requirements

- [mise](https://mise.jdx.dev/) manages the Node.js version pinned in `mise.toml`.
- Run `mise install` after cloning.

### Install & build

- `mise run install` – install dependencies from `package-lock.json`.
- `mise run build` – build with the project's pinned Node.js version.
- With mise shell activation enabled, the usual npm commands below also use that version.
- `npm install` – add or update dependencies.
- `npm run build` – regenerate `dist/index.html`, copy static assets, and transpile the client bundle with `esbuild`. The build exits with an error if `esbuild` is missing.

### Tooling

- Optional: `pre-commit install` to enable the configured lint/format hooks, or run them manually with `pre-commit run --all-files`.
- Client-side code is authored in modern JavaScript and must be transpiled; install dependencies so `esbuild` is available before running the build.
- `npm run test:a11y` (or `mise run test-a11y`) – build the site and check it against WCAG 2.2 AA with [axe-core](https://github.com/dequelabs/axe-core) in headless Chromium, covering the initial page and the main interactive states (role filter, search, mobile navigation, high contrast). Tests live in `tests/`. Run `npx playwright install chromium` once after installing dependencies. Automated checks catch only some accessibility issues, so changes to layout or interaction still need manual keyboard and screen reader testing.
- `npm run check-links` – validate all URLs in README.md. This checks that links return HTTP 200 (not redirected or broken). Configuration is in `.mlcrc`.

### Project structure

- `scripts/build.js` orchestrates the Markdown → HTML build and pulls helpers from `scripts/utils/`.
- `client/search.js` handles client-side filtering and navigation behaviour and is transpiled into `dist/search.js` during the build.
- Role names and aliases live in `config/roles.json`.

## Content structure

- The section between `<!-- site-content:start -->` and `<!-- site-content:end -->` is the only portion that is transformed into the public site.
- Keep scheme entries inside that block so the build process continues to produce the same output.
- Everything outside the markers is ignored by the build step and can be used for documentation, contributor guidance, or project notes.

### Adding a new scheme

- Use a Markdown list item in the format `- [Organisation and scheme name](https://example.org) {Role Type One} {Role Type Two}`.
- Use the scheme name exactly as the employer writes it on its own site, including capitalisation (e.g. "Graduate Gateway Programme", not "graduate scheme").
- Link directly to the official scheme or recruitment page whenever possible
- If the scheme is one section of a longer page, link to that section: use the heading's `#anchor` if it has one, otherwise a text fragment (e.g. `#:~:text=Graduate%20Programmes`).
- Role types must appear as `{Role Type}` tags, matching the canonical labels defined in `config/roles.json`. Never guess these, only base them on the link. Multiple tags are allowed and should be ordered from most to least relevant.
- Universities are out of scope.
- If a scheme belongs in a new organisation type section, add a heading (`##`, `###`, etc.) before the list so the generated navigation stays organised.
- Ensure the scheme is inserted in alphabetical order within its section.
- To include an explanatory note, add a blank line followed by an indented paragraph beneath the list item:

  ```markdown
  - [Example Scheme](https://example.org) {Policy}

    This is a note
  ```

  That indented paragraph will appear with the same styling as other descriptive text on the page.

  Notes should only be used when critical information (how to apply) is not in the main link destination.

### Role types and colours

- Role metadata lives in `config/roles.json`. Each entry key is the role slug (used in the `data-role` attribute) and can include:
  - `label` (required): the human-readable text displayed on tags.
  - `aliases` (optional array): alternative strings that will resolve to the same role when parsing `{Role}` tags in Markdown.
  - `hue` (optional number) or `color` (optional hex): customise the role pill palette.
- `hue` is the hue component of the HSL colour space, expressed in degrees (0–360). The browser code derives saturated, accessible background/border/text colours from that single value—e.g. `0` ≈ red, `120` ≈ green, `240` ≈ blue.
- After updating the config or Markdown, run `npm run build` and check `dist/index.html` to confirm the role pills render as expected.

## Contributing

- Check issues for anything already being worked on, or open one before making large changes.
- Keep Markdown content accessible. Prefer descriptive link text and ensure new headings follow a logical hierarchy.
- When updating the list, run `npm run build` and check the generated `dist/index.html` to confirm no unintended regressions.

<!-- site-content:start -->

# All UK public sector graduate schemes

Crowdsourced links to all UK public sector grad schemes and grad jobs - covering the Civil Service, public bodies, local government, healthcare, policing, and more.

Most schemes recruit only at specific times of the year. Many welcome careers changers who graduated some years ago, and some are also open to non-graduates. Many of the included organisations also offer entry-level roles and apprenticeships that can be suitable for graduates.

### Is something wrong or missing?

Please either:

1. [Fill out this one-question form](https://forms.office.com/r/KL0yJtLdgh)
2. Email [feedback@publicsectorgradschemes.co.uk](mailto:feedback@publicsectorgradschemes.co.uk)
3. [Submit a GitHub pull request](https://github.com/chrishylanduk/uk-public-sector-graduate-schemes-list/pulls)

## Civil Service

### Cross-government schemes

- [Civil Service Fast Stream](https://www.faststream.gov.uk) {Generalist & Leadership} {Policy} {Digital, Data & Cyber} {Operational Delivery & Public Services} {Finance, Audit & Commercial} {Economics, Research & Analysis} {HR, Communications & Creative} {Project, Infrastructure & Property Management} {Science, Engineering & Environment} {Legal, Risk & Compliance}

### Analytical professions

- [Government Actuary's Department (GAD) Graduate Analyst and Trainee Actuary programmes](https://www.gov.uk/government/organisations/government-actuarys-department/about/recruitment) {Economics, Research & Analysis}
- [Government Economic Service (GES) Assistant Economist Graduate Scheme](https://www.gov.uk/guidance/assistant-economist-recruitment) {Economics, Research & Analysis}
- [Government Operational Research Service (GORS) - Mainstream Recruitment Level 2](https://www.gov.uk/guidance/government-operational-research-service-mainstream-recruitment) {Economics, Research & Analysis}
- [Government Social Research (GSR) Research Officer Graduate Scheme](https://www.gov.uk/guidance/gsr-social-research-scheme) {Economics, Research & Analysis}
- [Government Statistical Service (GSS) Statistical Officers](https://analysisfunction.civilservice.gov.uk/government-statistical-service-and-statistician-group/gss-careers-and-learning/joining-us/#joining-as-a-government-statistician) {Economics, Research & Analysis}

### Legal & regulatory departments

- [Competition and Markets Authority (CMA) Delivery Graduate Scheme](https://www.civil-service-careers.gov.uk/cma-graduate-scheme/) {Generalist & Leadership} {Regulation & Enforcement} {Legal, Risk & Compliance} {Economics, Research & Analysis}
- [Crown Prosecution Service (CPS), Legal trainee scheme](https://www.cps.gov.uk/careers/legal-trainee) {Legal, Risk & Compliance}
- [Government Legal Profession, Legal trainee scheme](https://www.gov.uk/guidance/government-legal-service-gls-legal-trainee-scheme-how-to-apply) {Legal, Risk & Compliance}
- [HMRC Finance Graduate Scheme](https://www.civil-service-careers.gov.uk/hmrc-finance-apprenticeships/#:~:text=About%20our%20Finance%20Graduate%20Scheme) {Finance, Audit & Commercial}
- [HMRC Tax Specialist Programme](https://careers.hmrc.gov.uk/tax-graduates) {Regulation & Enforcement} {Finance, Audit & Commercial} {Legal, Risk & Compliance}
- [HMRC Valuation Office graduate schemes](https://www.gov.uk/guidance/valuation-office-agency-graduate-scheme) {Project, Infrastructure & Property Management} {Finance, Audit & Commercial}
- [Office for Product Safety and Standards (OPSS) Regulatory Leaders Graduate Scheme (RLGS)](https://opss-careers.co.uk/rlgs/) {Regulation & Enforcement} {Generalist & Leadership} {Policy}
- [Ofqual graduate scheme](https://www.linkedin.com/posts/ofqual_apply-now-for-our-first-ever-graduate-scheme-activity-7170372433059766272-agCH) {Regulation & Enforcement} {Education & Planning}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Ofwat Graduate Development Programme](https://www.ofwat.gov.uk/early-careers/grads) {Policy} {Economics, Research & Analysis} {Science, Engineering & Environment} {Regulation & Enforcement} {Legal, Risk & Compliance}
- [Serious Fraud Office (SFO) Trainee Investigator Programme](https://www.gov.uk/government/news/serious-fraud-office-launches-2025-trainee-investigator-programme) {Regulation & Enforcement} {Legal, Risk & Compliance}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

### Departmental & policy schemes

- [Department of Health & Social Care (DHSC) Health Policy Fast Track Scheme](https://www.graduates.nhs.uk/wp-content/uploads/2021/10/DHSC-HPFTS-2022-Candidate-Pack.pdf) {Policy}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [DWP Digital University Leavers Engineering Programme](https://dwpdigital.blog.gov.uk/2026/02/19/kickstarting-a-career-with-our-university-leavers-graduate-programme/) {Digital, Data & Cyber}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [HM Treasury Graduate Policy Programme](https://hmtreasurycareers.co.uk/graduate-policy-programme/about-the-programme/) {Policy}

- [Home Office Digital, Data and Technology: Digital Development Programme](https://careers.homeoffice.gov.uk/news/were-recruiting-graduates-apprentices-and-fixed-term-associates-to-join-our-digital-and-data-programmes) {Digital, Data & Cyber}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Home Office Digital, Data and Technology: Dynamic Graduate Scheme](https://hodigital.blog.gov.uk/2025/06/25/graduates-accelerate-your-digital-and-data-career-on-our-dynamic-graduate-scheme/) {Digital, Data & Cyber}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Ministry of Defence (MoD) Cost Assurance and Analysis Service (CAAS) Estimating Capability Development Scheme (ECDS)](https://www.linkedin.com/posts/gary-collier-estimating_cost-assurance-analysis-service-caas-activity-7321107097511751680-Y2hM) {Finance, Audit & Commercial} {Economics, Research & Analysis}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Ministry of Defence (MoD) Defence Commercial Graduate Programme](https://www.gov.uk/government/publications/defence-commercial-graduate-programme-brochure) {Finance, Audit & Commercial}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Ministry of Defence (MoD) Defence Infrastructure Organisation (DIO) graduate roles](https://www.linkedin.com/posts/government-property_dio-activity-7402636625337548801-oXKV) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {Education & Planning}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Yorkshire Development Scheme](https://web.archive.org/web/20260611010340/https://justicejobs.tal.net/vx/mobile-0/appcentre-2/brand-2/candidate/so/pm/1/pl/1/opp/57710-57710-HR-Lead-and-Coach-of-the-Yorkshire-Development-Scheme#:~:text=The%20Yorkshire%20Development%20Programme%20is%20a%20joint%20initiative%20from%20the%20MoJ%20and%20DWP%20who,different%20roles.%20We%20expect%20them%20to%20compete%20for%20leadership%20roles%20at%20Grade%207%20Level) {Policy} {Operational Delivery & Public Services}

  Historically, only recruits via Fast Stream near-misses (the Direct Appointment Scheme)

## Armed Forces

- [British Army Regular Officer](https://jobs.army.mod.uk/regular-army/entry-options/officer/) {Generalist & Leadership} {Science, Engineering & Environment} {Health, Policing & Social Care Professions} {Digital, Data & Cyber} {Economics, Research & Analysis} {HR, Communications & Creative} {Legal, Risk & Compliance} {Project, Infrastructure & Property Management}
- [Royal Air Force graduates](https://recruitment.raf.mod.uk/graduates) {Generalist & Leadership} {Science, Engineering & Environment} {Health, Policing & Social Care Professions} {Economics, Research & Analysis} {HR, Communications & Creative} {Project, Infrastructure & Property Management} {Legal, Risk & Compliance}
- [Royal Navy graduates](https://www.royalnavy.mod.uk/careers/joining-options/graduates) {Generalist & Leadership} {Science, Engineering & Environment} {Health, Policing & Social Care Professions} {Project, Infrastructure & Property Management} {Economics, Research & Analysis} {Digital, Data & Cyber}

## Intelligence Services

- [GCHQ graduate roles](https://recruitmentservices.applicationtrack.com/vx/lang-en-GB/mobile-0/appcentre-a36/brand-7/candidate/jobboard/vacancy/3) {Science, Engineering & Environment} {Digital, Data & Cyber} {Economics, Research & Analysis} {Project, Infrastructure & Property Management}
- [MI5 (Security Service) graduate programmes](https://www.mi5.gov.uk/careers/opportunities/graduates) {Digital, Data & Cyber} {Economics, Research & Analysis}
- [MI6 (Secret Intelligence Service) Technology Graduate Development Programme](https://www.sis.gov.uk/careers/technologists/technology-graduate-development-programme) {Digital, Data & Cyber}

## Parliament and Oversight Bodies

- [Houses of Parliament Graduate Development Programme](https://www.parliament.uk/about/careers/graduate-programme/) {Policy}
- [National Audit Office (NAO) Chartered Accountancy Training Scheme](https://www.nao.org.uk/nao-accountancy-training-scheme/) {Finance, Audit & Commercial}

## Public Bodies and Corporations

### Economic, financial & regulatory bodies

- [Bank of England graduate schemes](https://www.bankofengland.co.uk/careers/early-careers#:~:text=Graduate%20programmes) {Finance, Audit & Commercial} {Economics, Research & Analysis} {Legal, Risk & Compliance} {Digital, Data & Cyber} {Regulation & Enforcement}
- [British International Investment (BII) Investment and Impact Graduate Analyst programme](https://www.bii.co.uk/en/careers/investment-and-impact-graduate-analyst-programme/) {Finance, Audit & Commercial} {Economics, Research & Analysis}
- [Care Quality Commission (CQC) data and insight graduate jobs](https://www.cqc.org.uk/about-us/jobs/data-and-insight-jobs-cqc) {Digital, Data & Cyber} {Economics, Research & Analysis}
- [Financial Conduct Authority (FCA) graduate schemes](https://www.fca.org.uk/careers/early-careers) {Regulation & Enforcement} {Finance, Audit & Commercial} {Economics, Research & Analysis} {HR, Communications & Creative} {Digital, Data & Cyber}
- [Information Commissioner's Office (ICO) graduate scheme](https://ico.org.uk/about-the-ico/jobs/early-careers-at-the-ico/#graduate) {Regulation & Enforcement} {Legal, Risk & Compliance} {Generalist & Leadership}
- [Ofcom graduate programme](https://careers.ofcom.org.uk/careers/early-careers/graduate-programme/) {Policy} {Digital, Data & Cyber} {Economics, Research & Analysis} {Regulation & Enforcement} {Science, Engineering & Environment}
- [Ofgem Graduate Development Programme](https://www.ofgem.gov.uk/about-us/working-ofgem#heading-ofgem-graduate-development-programme) {Regulation & Enforcement} {Economics, Research & Analysis} {Policy} {Project, Infrastructure & Property Management} {Generalist & Leadership}
- [Student Loans Company Graduate Programme](https://www.civil-service-careers.gov.uk/student-loans-company-hub/student-loans-company-emerging-talent/) {Operational Delivery & Public Services} {Digital, Data & Cyber} {Project, Infrastructure & Property Management} {HR, Communications & Creative}
- [UK Government Investments (UKGI) graduate schemes](https://www.ukgi.org.uk/working-for-us/graduate-programme/) {Legal, Risk & Compliance} {Finance, Audit & Commercial} {Project, Infrastructure & Property Management} {Generalist & Leadership}

### Defence, security & nuclear

- [AWE Nuclear Security Technologies EVOLVE graduate programme](https://www.awe.co.uk/careers/early-careers/graduate-programme-evolve/) {Project, Infrastructure & Property Management} {Science, Engineering & Environment} {HR, Communications & Creative}
- [Defence Equipment & Support (DE&S) graduate schemes](https://des.mod.uk/careers/graduates-1/#graduate-section) {Finance, Audit & Commercial} {Science, Engineering & Environment} {Project, Infrastructure & Property Management}
- [Defence Science and Technology Laboratory (Dstl) graduate scheme](https://www.gov.uk/guidance/become-a-dstl-graduate-or-student) {Science, Engineering & Environment}
- [National Nuclear Laboratory (UKNNL) graduates](https://www.nnl.co.uk/careers/early-careers/graduates/) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {Digital, Data & Cyber}
- [Nuclear Decommissioning Authority (NDA) group graduate programme](https://ndagroup.careers/early-careers/graduates/) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {Digital, Data & Cyber}
- [Nuclear Graduates](https://nucleargraduates.com/disciplines) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {Digital, Data & Cyber} {HR, Communications & Creative}
- [Sellafield Ltd Graduate Development Scheme](https://careers.sellafieldsite.co.uk/early-careers/graduates/) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {HR, Communications & Creative}
- [Submarine Delivery Agency (SDA) graduate schemes](https://www.gov.uk/government/publications/sda-graduate-schemes/sda-graduate-schemes) {Project, Infrastructure & Property Management} {Science, Engineering & Environment}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [UK Atomic Energy Authority (UKAEA) Graduate Development Programme](https://careers.ukaea.uk/early-careers/graduate-scheme/) {Science, Engineering & Environment} {Digital, Data & Cyber}

### Infrastructure, transport & energy

- [British Steel graduate roles](https://www.britishsteel.co.uk/70-apprentices-and-graduates-join-british-steel/) {Science, Engineering & Environment} {Finance, Audit & Commercial} {Digital, Data & Cyber}

  When open, roles are advertised on [British Steel's recruitment portal](https://ce0448li.webitrent.com/ce0448li_webrecruitment/wrd/run/ETREC179GF.open?WVID=072522P0kk)

- [Civil Aviation Authority (CAA) graduates](https://careers.caa.co.uk/go/Career-Programmes/3745001/) {Science, Engineering & Environment} {Finance, Audit & Commercial} {Digital, Data & Cyber}
- [HS2 graduate programme](https://mediacentre.hs2.org.uk/news/hs2-opens-recruitment-for-graduate-jobs) {Science, Engineering & Environment} {Finance, Audit & Commercial} {Project, Infrastructure & Property Management} {Digital, Data & Cyber}
- [Maritime and Coastguard Agency (MCA) Graduate Surveyor Scheme](https://www.linkedin.com/posts/hiring-graduate-marinesurveyor-share-7453374877786599424-PwUC) {Science, Engineering & Environment} {Regulation & Enforcement}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [National Energy System Operator (NESO) graduate programme](https://www.neso.energy/careers/early-careers-neso#Graduate-Programme) {Science, Engineering & Environment} {Finance, Audit & Commercial} {Project, Infrastructure & Property Management}
- [National Highways graduate programmes](https://nationalhighways.co.uk/careers/career-programmes/graduate-programmes/) {Project, Infrastructure & Property Management} {Science, Engineering & Environment} {Digital, Data & Cyber} {Finance, Audit & Commercial} {Generalist & Leadership} {Legal, Risk & Compliance}
- [Network Rail graduate schemes](https://www.earlycareers.networkrail.co.uk/programme/graduate/) {Project, Infrastructure & Property Management} {Science, Engineering & Environment} {Finance, Audit & Commercial} {Digital, Data & Cyber} {Economics, Research & Analysis} {Operational Delivery & Public Services}
- [Northern Graduate Scheme](https://www.northernrailway.co.uk/careers/early-careers#:~:text=Northern%27s%20Graduate%20Scheme) {Generalist & Leadership} {Operational Delivery & Public Services} {Science, Engineering & Environment} {Digital, Data & Cyber}
- [Southeastern graduate schemes](https://www.southeasternrailway.co.uk/about-us/company/careers-at-southeastern/roles/early-careers#:~:text=Graduate%20schemes) {Operational Delivery & Public Services} {Digital, Data & Cyber} {HR, Communications & Creative}
- [Vehicle Certification Agency Graduate Scheme](https://www.vehicle-certification-agency.gov.uk/careers/graduate/) {Science, Engineering & Environment} {Digital, Data & Cyber}

### Science, environment & technology

- [Animal and Plant Health Agency (APHA) Veterinary Graduate Programme](https://vets.blog.gov.uk/2026/04/09/apha-launch-the-veterinary-graduate-programme/) {Science, Engineering & Environment}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Driver and Vehicle Licensing Agency (DVLA) Digital Development Programmes](https://careers.dft.gov.uk/our-dft-family/driver-and-vehicle-licensing-agency/digital/#:~:text=DVLA%20Digital%20Development%20Programmes) {Digital, Data & Cyber}
- [Environment Agency graduate schemes](https://environmentagencycareers.co.uk/early-careers/environment-and-science-graduate-training-scheme-es-gts/) {Science, Engineering & Environment}
- [Government Office for Science graduate internship scheme](https://governmentscienceandengineering.blog.gov.uk/2019/06/26/graduates-wanted-apply-now-for-the-2019-gos-internship-programme-3/) {Science, Engineering & Environment}

  When open, roles are advertised on [Civil Service Jobs](https://www.civilservicejobs.service.gov.uk/csr/index.cgi)

- [Intellectual Property Office (IPO) Associate Patent Examiner](https://www.civil-service-careers.gov.uk/departments/working_for_ipo/ipo-opportunities) {Science, Engineering & Environment}
- [Met Office Graduate Development Scheme](https://careers.metoffice.gov.uk/early-careers/graduate-development-scheme) {Science, Engineering & Environment} {Digital, Data & Cyber} {HR, Communications & Creative}
- [MRC Laboratory of Medical Sciences (LMS) Science Technology Graduate Programme](https://lms.mrc.ac.uk/work-and-study/graduate-training-programme/) {Science, Engineering & Environment}
- [National Physical Laboratory (NPL) graduates](https://www.npl.co.uk/careers/graduates) {Science, Engineering & Environment}
- [Ordnance Survey graduate scheme](https://www.ordnancesurvey.co.uk/careers/graduate-scheme) {Digital, Data & Cyber} {Science, Engineering & Environment} {Economics, Research & Analysis}
- [Science and Technology Facilities Council (STFC) graduates](https://stfccareers.co.uk/graduates/) {Science, Engineering & Environment} {HR, Communications & Creative} {Digital, Data & Cyber} {Project, Infrastructure & Property Management}

### Health, safety & standards

- [Health and Safety Executive (HSE) Trainee Inspector of Health and Safety programme](https://www.hse.gov.uk/careers/index.htm) {Regulation & Enforcement}
- [Medicines & Healthcare products Regulatory Agency (MHRA) Graduate Scheme](https://www.gov.uk/government/publications/mhra-graduate-scheme/mhra-graduate-scheme) {Science, Engineering & Environment} {Regulation & Enforcement}

### Culture & media

- [BBC graduate schemes](https://careers.bbc.co.uk/content/EC_All-Pages/) {HR, Communications & Creative} {Legal, Risk & Compliance} {Digital, Data & Cyber}

## Nations

### England

- [Forestry England Graduate Leadership Programme](https://www.forestryengland.uk/graduate-programme) {Generalist & Leadership} {Operational Delivery & Public Services}
- [Homes England graduate programme](https://www.homesenglandcareers.com/graduates) {Finance, Audit & Commercial} {Project, Infrastructure & Property Management} {Legal, Risk & Compliance} {Economics, Research & Analysis} {Digital, Data & Cyber} {Policy} {HR, Communications & Creative} {Operational Delivery & Public Services}
- [Transport for London graduate scheme](https://tfl.gov.uk/corporate/careers/graduates) {Generalist & Leadership} {Finance, Audit & Commercial} {Project, Infrastructure & Property Management} {Economics, Research & Analysis} {Science, Engineering & Environment} {Digital, Data & Cyber}

### Northern Ireland

- [Invest Northern Ireland Graduate Gateway Programme](https://www.investni.com/about-us/careers/graduate-gateway-programme) {Generalist & Leadership} {Operational Delivery & Public Services}
- [Northern Ireland Audit Office (NIAO) Trainee Accountant Scheme](https://www.niauditoffice.gov.uk/trainee-accountant-scheme) {Finance, Audit & Commercial}
- [Northern Ireland Civil Service (NICS) Graduate Management Programme](https://careers-ext.hrconnect.nigov.net) {Generalist & Leadership} {Policy}
- [Northern Ireland Water Entry Level Academy](https://www.niwater.com/about-us/news/2025/ni-water-recruiting-over-twenty-apprentices-and-graduates-across-northern-ireland) {Science, Engineering & Environment} {Finance, Audit & Commercial} {Digital, Data & Cyber}

### Scotland

- [Audit Scotland Graduate Trainee Auditor scheme](https://audit.scot/about-us/work-with-us/graduates) {Finance, Audit & Commercial}
- [Scottish Enterprise graduate roles](https://www.scottish-enterprise.com/our-organisation/work-with-us/career-starters) {Digital, Data & Cyber} {Finance, Audit & Commercial} {HR, Communications & Creative} {Project, Infrastructure & Property Management} {Legal, Risk & Compliance}
- [Scottish Government Future Planners Programme](https://www.gov.scot/publications/future-planners-programme-2025-candidate-guide/pages/about-the-programme/) {Education & Planning}
- [Scottish Government Graduate Development Programme](https://www.jobs.gov.scot/early-careers) {Generalist & Leadership} {Policy}
- [Scottish Water Graduate Programmes](https://www.scottishwater.co.uk/about-us/careers/graduate-programmes) {Generalist & Leadership} {Science, Engineering & Environment} {Digital, Data & Cyber} {Finance, Audit & Commercial} {HR, Communications & Creative} {Project, Infrastructure & Property Management}
- [Skills Development Scotland Trainee Careers Adviser and Graduate Interns](https://www.skillsdevelopmentscotland.co.uk/work-with-us/young-talent-programme) {Education & Planning} {Digital, Data & Cyber} {HR, Communications & Creative} {Economics, Research & Analysis}
- [Transport Scotland Graduate Training Scheme](https://www.transport.gov.scot/about/careers/graduate-training-scheme) {Science, Engineering & Environment} {Education & Planning}

### Wales

- [All Wales Public Service Graduate Programme](https://academiwales.gov.wales/courses-and-events/programmes/all-wales-public-service-graduate-programme) {Generalist & Leadership} {Policy}
- [Audit Wales Graduate Trainee programme](https://www.audit.wales/jobs/graduate-scheme) {Finance, Audit & Commercial}
- [Natural Resources Wales graduate scheme](https://naturalresources.wales/about-us/jobs-apprenticeships-and-placements/placements-apprenticeships-and-volunteering) {Science, Engineering & Environment}
- [Transport for Wales Future Leaders Graduate Scheme](https://tfw.wales/info-for/job-hunters/graduate-scheme) {Generalist & Leadership} {Finance, Audit & Commercial} {Science, Engineering & Environment} {HR, Communications & Creative} {Operational Delivery & Public Services} {Project, Infrastructure & Property Management} {Economics, Research & Analysis} {Education & Planning}

## Local Councils

### National schemes

- [Impact: The Local Government Graduate Programme](https://www.local.gov.uk/impact-local-government-graduate-programme-candidates) {Generalist & Leadership} {Operational Delivery & Public Services} {Finance, Audit & Commercial}
- [Pathways to Planning](https://www.local.gov.uk/pathways-to-planning) {Education & Planning}

### East of England

- [Essex County Council Graduate Programmes](https://workingforessex.com/working-here/entry-to-work#:~:text=Graduate%20Programmes) {Finance, Audit & Commercial} {Legal, Risk & Compliance} {Digital, Data & Cyber}
- [Suffolk County Council graduate scheme](https://careers.suffolk.gov.uk/home/careers/early-careers/graduate-scheme) {Generalist & Leadership} {Operational Delivery & Public Services} {Project, Infrastructure & Property Management} {HR, Communications & Creative}
- [Suffolk Graduate Partnership](https://recruitment.westsuffolk.gov.uk/workforce/graduates.cfm) {Generalist & Leadership} {Operational Delivery & Public Services} {Project, Infrastructure & Property Management}

### South East England

- [Hampshire County Council graduate schemes](https://www.hants.gov.uk/jobs/graduateschemes) {Science, Engineering & Environment} {Project, Infrastructure & Property Management} {Health, Policing & Social Care Professions} {Operational Delivery & Public Services} {Generalist & Leadership}
- [Kent County Council Graduate Programme](https://jobs.kent.gov.uk/working-here/starting-your-career-with-us/kent-graduate-programme) {Generalist & Leadership} {Operational Delivery & Public Services}

### London

- [Richmond and Wandsworth Council Graduate Development Programme](https://recruitment.richmondandwandsworth.gov.uk/graduates/) {Generalist & Leadership} {Operational Delivery & Public Services}

### East Midlands

- [Leicestershire County Council transport planning training scheme](https://www.leicestershire.gov.uk/jobs-and-volunteering/working-for-the-council/working-in-environment-and-transport#:~:text=transport%20planning%20training%20scheme) {Education & Planning} {Project, Infrastructure & Property Management}
- [Nottingham City Council graduate programme](https://nottinghamcity.gov.uk/information-for-residents/job-opportunities/graduate-recruitment/) {Generalist & Leadership} {Operational Delivery & Public Services}
- [Nottinghamshire County Council Graduate Development Programme](https://www.nottinghamshire.gov.uk/jobs-and-working/working-for-us/learning-and-development/graduate-development-programme) {Generalist & Leadership} {Operational Delivery & Public Services}

### West Midlands

- [Warwickshire County Council Trainee solicitor](https://www.warwickshire.gov.uk/warwickshire-legal-services/trainee-solicitor) {Legal, Risk & Compliance}

### North West England

- [Greater Manchester Our Place Graduate Programme](https://www.greater.jobs/be-part-of-the-good-growth-story) {Project, Infrastructure & Property Management} {Education & Planning} {Generalist & Leadership}
- [Manchester City Council Graduate Scheme](https://jobs.manchester.gov.uk/kickstart-your-career.aspx) {Generalist & Leadership} {Operational Delivery & Public Services}

### Yorkshire and the Humber

- [Leeds City Council IT Talent Management Programme](https://jobs.leeds.gov.uk/it-talent-management-programme) {Digital, Data & Cyber}
- [North Yorkshire Council graduate scheme](https://www.northyorks.gov.uk/jobs-and-careers/our-apprenticeships-graduate-scheme-and-work-experience/our-graduate-scheme) {Generalist & Leadership} {Operational Delivery & Public Services}
- [West Yorkshire Pension Fund graduate schemes](https://www.wypf.org.uk/corporate/careers/graduates/) {Digital, Data & Cyber} {Finance, Audit & Commercial} {Generalist & Leadership}

### Scotland

- [Falkirk Council graduate scheme](https://www.falkirk.gov.uk/jobs-careers-and-training/graduate-scheme) {Generalist & Leadership} {Operational Delivery & Public Services}
- [Glasgow City Council Audit Trainee programme](https://www.glasgow.gov.uk/article/10918/Glasgow-City-Council-Audit-Trainee-programme) {Finance, Audit & Commercial}
- [Glasgow City Council Graduate Development Programme](https://glasgow.gov.uk/article/4380/Graduate-Opportunities) {Generalist & Leadership} {Operational Delivery & Public Services}

### Wales

- [Isle of Anglesey County Council Dyfodol Môn graduate scheme](https://www.anglesey.gov.wales/en/newsroom/news/dyfodol-mon-graduate-scheme-returns) {Generalist & Leadership} {Operational Delivery & Public Services}{Project, Infrastructure & Property Management}

  When open, roles are advertised on [Isle of Anglesey County Council vacancies](https://www.anglesey.gov.wales/en/Council/Jobs-careers-and-training/Current-job-vacancies.aspx)

- [Carmarthenshire County Council Graduate Programme](https://www.carmarthenshire.gov.wales/council-services/jobs-careers/graduate-programme) {Generalist & Leadership} {Operational Delivery & Public Services}
- [Cyngor Gwynedd Cynllun Yfory Graduate Scheme](https://www.gwynedd.llyw.cymru/en/Council/Jobs-and-Careers/Apprenticeships-and-Graduates-Scheme/Cynllun-Yfory.aspx) {Generalist & Leadership}
- [Rhondda Cynon Taff Council Graduate Programme](https://www.rctcbc.gov.uk/EN/Resident/JobsandTraining/Jobs/ApprenticeshipsGraduateSchemes/GraduateScheme/AbouttheGraduateProgramme.aspx) {Generalist & Leadership} {Operational Delivery & Public Services} {Project, Infrastructure & Property Management}

## Healthcare and the NHS

- [Health and Social Care Northern Ireland (HSC) Graduate Management Scheme](https://bso.hscni.net/hsc-graduate-management-scheme-information-sessions/) {Generalist & Leadership} {Finance, Audit & Commercial} {HR, Communications & Creative} {Digital, Data & Cyber} {Science, Engineering & Environment}
- [Manchester University NHS Foundation Trust (MFT) Graduate Programme](https://mft.nhs.uk/careers/roles/mft-graduate-programme/) {Generalist & Leadership} {Health, Policing & Social Care Professions} {Operational Delivery & Public Services} {Digital, Data & Cyber}
- [NHS Education for Scotland (NES) Clinical scientist pre-registration training](https://www.nes.scot.nhs.uk/our-work/clinical-scientist-pre-registration-training/) {Health, Policing & Social Care Professions} {Science, Engineering & Environment}
- [NHS England Scientist Training programme](https://www.nshcs.hee.nhs.uk/programmes/stp) {Health, Policing & Social Care Professions} {Science, Engineering & Environment}
- [NHS Graduate Management Training Scheme](https://graduates.nhs.uk) {Generalist & Leadership} {Health, Policing & Social Care Professions} {Finance, Audit & Commercial} {HR, Communications & Creative} {Digital, Data & Cyber} {Operational Delivery & Public Services}
- [NHS Procurement Graduate Scheme](https://www.pathways2nhsprocurement.com/graduateschemevacancies) {Finance, Audit & Commercial}
- [NHS Scotland Management Training Scheme](https://www.mts.scot.nhs.uk) {Generalist & Leadership} {Health, Policing & Social Care Professions} {Operational Delivery & Public Services}
- [NHS Wales Financial Management Graduate Scheme](https://financeacademy.nhs.wales/nhs-wales-finance-careers/financial-management-graduate-scheme/) {Finance, Audit & Commercial}
- [NHS Wales Graduate Management Scheme](https://nhswalesleadershipportal.heiw.wales/graduate-programme) {Generalist & Leadership} {Health, Policing & Social Care Professions} {Operational Delivery & Public Services}

## Police

- [British Transport Police Graduate Programme](https://careers.btp.police.uk/roles/graduate-programme/) {Health, Policing & Social Care Professions} {Regulation & Enforcement} {Operational Delivery & Public Services}
- [National Crime Agency (NCA) Officer Development Programme (ODP)](https://www.nationalcrimeagency.gov.uk/careers/how-to-join-the-nca/entry-level-roles?view=article&id=3073:nca-officer-development-programme-odp&catid=10:careers) {Health, Policing & Social Care Professions} {Regulation & Enforcement} {Operational Delivery & Public Services}
- [Police Degree Holder Entry Programme (DHEP)](https://www.joiningthepolice.co.uk/application-process/ways-in-to-policing/degree-holder-entry-programme-dhep) {Health, Policing & Social Care Professions} {Regulation & Enforcement} {Operational Delivery & Public Services}
- [Police Now](http://www.policenow.org.uk/) {Health, Policing & Social Care Professions} {Regulation & Enforcement} {Operational Delivery & Public Services}
- [Police Scotland Digital Graduate Programme](https://policescotland-spacareers.tal.net/vx/spa-1/candidate/cms/Graduate%20entry%20-%20about%20the%20scheme) {Digital, Data & Cyber}
- [South Wales Police Graduate Programme](https://www.south-wales.police.uk/police-forces/south-wales-police/areas/careers/careers/staff-roles/graduate-opportunities/) {Health, Policing & Social Care Professions} {Regulation & Enforcement} {Operational Delivery & Public Services}

## Prisons and probation

- [Future Prison Leaders Programme](https://prisonandprobationjobs.gov.uk/prison-service-roles/future-prison-leaders-programme/) {Operational Delivery & Public Services} {Generalist & Leadership}
- [HM Prison & Probation Service Trainee Probation Officer Programme (PQiP)](https://prisonandprobationjobs.gov.uk/roles-at-hmpps/overview-of-the-probation-officer-role/probation-officer-training-pqip/) {Health, Policing & Social Care Professions} {Operational Delivery & Public Services}

## Social work

- [Approach Social Work (previously Frontline)](https://thefrontline.org.uk/become-a-social-worker/approach-social-work/) {Health, Policing & Social Care Professions} {Operational Delivery & Public Services}
- [Step up to social work](https://www.gov.uk/guidance/step-up-to-social-work) {Health, Policing & Social Care Professions} {Operational Delivery & Public Services}

## Teaching

- [TeachFirst](https://www.teachfirst.org.uk/) {Education & Planning} {Operational Delivery & Public Services}

<!-- site-content:end -->

## Schemes without evidence of recent activity

These scheme pages exist but we can't find evidence that they're still recruiting. They sit outside the site-content block, so they aren't published. Move an entry back into its section above once there's evidence of a current or recent intake.

- [Royal Mint graduate programme](https://royalmint.com/careers/the-graduate-programme-at-the-royal-mint) {Generalist & Leadership} {Operational Delivery & Public Services} {Finance, Audit & Commercial}
