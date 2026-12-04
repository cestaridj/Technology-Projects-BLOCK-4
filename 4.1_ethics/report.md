# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `Julio`, `Kevin`, `Abdul`
- Roles (first half → second half):  
  - Research Lead: `Julio`  
  - Discussion Lead: `Kevin`  
  - Scribe & Synthesiser: `Abdul` 

## 1) Case Summary (≤150 words)
- **Case title:** `AI Hiring System & Indirect Discrimination`
- **One-sentence summary:** AI programmed to being not fair 
- **Key context & facts (bullet points):**

Older applicants (45+) and graduates from certain universities disproportionately rank lower.
A rejected applicant filed a complaint alleging bias against older workers and career changers.
An internal audit confirmed the AI replicated past hiring bias favouring younger graduates from select universities.
HR questions if keeping the tool unchanged is legally defensible, ethically fair, and socially responsible.

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:** Applicants (including older workers and career changers): Fair, merit-based screening and equal access to developer roles without algorithmic bias.
- **Secondary:** Society at Large: Establishing fair precedents for AI governance and preventing automated workplace discrimination.

## 3) Issues Identified
**Legal** Indirect age discrimination (Equality Act 2010): Age is a protected characteristic; using a system that disproportionately penalises applicants aged 45+ is unlawful unless BrightHire can objectively justify it. UK GDPR & automated decision-making: Risks breaching principles of lawful, fair, and transparent processing, as well as safeguards on automated decisions with significant effects (right to human review and explanation). Liability & compliance gaps: Lack of pre-deployment bias auditing or a Data Protection Impact Assessment (DPIA) exposes BrightHire to employment tribunal claims and ICO scrutiny.  

**Ethical** Algorithmic bias & unfairness: Automating past hiring prejudices systematically disadvantages qualified older workers, career changers, and non-target university graduates.
Lack of transparency: Opaque scoring leaves candidates unable to understand or challenge why they were filtered out. Blurred accountability: Unclear ownership of harm between senior leadership, HR, and the third-party vendor. Automation bias: Heavy reliance on AI efficiency erodes human judgement and autonomy in shortlisting decisions.  

**Social** Reduced social mobility: Favouring a narrow set of universities reinforces socioeconomic elitism and blocks non-traditional talent from entering tech. Ageism & barriers to reskilling: Penalising career changers and older workers undermines lifelong learning and workforce inclusivity. Loss of public trust: Using demonstrably biased recruitment AI damages BrightHire's reputation and fuels broader public distrust of AI in employment.

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:** Equality Act 2010, Section 19 (Indirect Discrimination): legislation.gov.uk/ukpga/2010/15/section/19
- Equality Act 2010, Section 39 Explanatory Notes (Employees and Applicants): legislation.gov.uk/ukpga/2010/15/notes/division/3/5/1/1
  - 
- **Professional codes (ACM/IEEE):**  Principle 1.2 (Avoid harm): Unjustified exclusion from employment is a concrete socio-economic harm; engineers must report signs of system risks that might result in serious personal or social damage. Principle 1.4 (Be fair and take action not to discriminate): Explicitly states that computing technologies must not be designed or deployed in ways that create or reinforce unfair discrimination, including on the basis of age. Principle 2.5 (Comprehensive risk evaluations): Engineers must give thorough, honest evaluations of system impacts and risks—not suppress unfavorable test results.

- **Similar cases / precedents:**  EEOC Press Release — iTutorGroup $365,000 AI Age Discrimination Settlement (2023): eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit
  - 
- **Academic or news articles:** Clause 8: Commits engineers to treat all persons fairly and not engage in acts of discrimination based on age or other protected traits. Clause 1 & 3: Requires disclosing factors that endanger public welfare and making honest, realistic claims based on available data.

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?  
- What ethical tensions remain after legal compliance?  
- Short- and long-term social consequences?

**Your analysis (8–12 bullet points):** Employer accountability: BrightHire cannot shift legal liability onto its technical vendor; as the employer and data controller, BrightHire remains directly responsible for discriminatory recruitment outcomes. 
- Lawful vs. fair hiring: Removing age proxies resolves BrightHire's immediate Equality Act exposure, but continuing to filter out non-target university graduates or career changers remains ethically unfair and merit-blind.
- Historical "fit" vs. future potential: Training on 10 years of past hires equates historical hiring habits with developer competence, trading away cognitive diversity and fresh perspectives for predictable past profiles.

## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —** Lack of transparency & declining trust → Disclose screening criteria clearly to applicants and provide an accessible human-review appeal process. Justification: Upholds candidates' rights to fair, transparent processing under UK GDPR, restores applicant autonomy, and protects BrightHire's reputation.
- **R2 —** High application volume & skewed historical data → Replace historical CV scoring with anonymised applications and structured technical skills assessments. Justification: Stripping age indicators, graduation dates, and university names while testing job-relevant coding skills solves HR's workload bottleneck and evaluates older workers and career changers on merit.
- **R3 —** Ongoing indirect discrimination & legal exposure → Immediately suspend the AI screening tool and manually re-review affected applicants (including the complainant). Justification: Continuing to use an age-biased system exposes BrightHire to Equality Act 2010 claims and ICO enforcement; pausing it halts harm immediately and shows good-faith accountability.
- **R4 —** Weak governance, vendor opacity & automation bias → Complete a Data Protection Impact Assessment (DPIA), require independent bias audits for any future tool, and train recruiters on standardised human oversight. Justification: Meets UK GDPR high-risk profiling rules, clarifies vendor accountability, and prevents HR from rubber-stamping skewed automated rankings.
- *(optional)* **R5 —** 
- *(optional)* **R6 —** 

## 7) Implementation Notes (optional, ≤120 words)

Risks: Suspending the AI creates immediate HR screening backlogs under doubled application volumes, while poorly calibrated skills tests could disadvantage neurodivergent candidates or time-constrained career changers.
Mitigations: Use short, job-relevant coding tasks with reasonable adjustments, anonymised CV rubrics, and recruiter anti-bias training to curb subjective and automation bias.
Monitoring & Assurance: Run quarterly adverse-impact audits tracking shortlisting pass-through rates by age and background, review candidate appeal outcomes, and require Data Protection Impact Assessment (DPIA) sign-off and independent fairness validation before adopting any future recruitment tools.

## 8) Team Reflection (≤120 words)

What worked: Dividing research across legal, ethical, and technical angles enabled thorough coverage of UK regulations, professional codes, and real-world precedents. Regular check-ins helped synthesise these perspectives into a cohesive, practical recommendation rather than disconnected summaries.

Where we’d improve: Aligning earlier on section boundaries and word budgets would have reduced overlap between our legal analysis and trade-offs. We would also allocate more time upfront to verifying primary regulatory sources and stress-testing operational HR workload constraints before finalising our recommendations.

---

### References
Ajunwa, I. (2016). Hiring by Algorithm. SSRN Electronic Journal. https://doi.org/10.2139/ssrn.2746078
Cited by: 597

Köchling, A., & Wehner, M. C. (2020). Discriminated by an algorithm: a systematic review of discrimination and fairness by algorithmic decision-making in the context of HR recruitment and HR development. Business Research, 13, 795–848. https://doi.org/10.1007/s40685-020-00134-w
Cited by: 1139

Raghavan, M., Barocas, S., Kleinberg, J., & Levy, K. (2019). Mitigating Bias in Algorithmic Hiring: Evaluating Claims and Practices. arXiv. https://doi.org/10.1145/3351095.3372828
Cited by: 2213
