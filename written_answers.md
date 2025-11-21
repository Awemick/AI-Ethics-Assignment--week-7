# AI Ethics Assignment: Written Answers

## Part 1: Theoretical Understanding

### 1. Short Answer Questions

**Q1: Define algorithmic bias and provide two examples of how it manifests in AI systems.**

Algorithmic bias refers to systematic and unfair discrimination in AI systems' outputs, often resulting from biased training data, flawed algorithms, or inadequate design that disproportionately affects certain groups. It occurs when AI models reflect and amplify existing societal prejudices.

Two examples:
- In facial recognition systems, bias manifests as higher error rates for people with darker skin tones or women, leading to misidentification and potential wrongful actions.
- In hiring algorithms, bias can penalize candidates from underrepresented groups, such as women or minorities, due to historical data reflecting past discriminatory practices in employment.

**Q2: Explain the difference between transparency and explainability in AI. Why are both important?**

Transparency in AI refers to the openness and accessibility of the AI system's processes, data, and decision-making mechanisms, allowing stakeholders to understand how the system operates at a high level. Explainability, on the other hand, focuses on providing understandable reasons for specific AI decisions or predictions, often through interpretable models or post-hoc explanations.

Both are important because transparency builds trust by ensuring accountability and enabling audits, while explainability helps users and regulators understand and challenge AI outcomes, reducing risks of harm and promoting ethical use.

**Q3: How does GDPR (General Data Protection Regulation) impact AI development in the EU?**

GDPR impacts AI development in the EU by imposing strict requirements on data processing, including principles like data minimization, purpose limitation, and consent. For AI, it mandates the "right to explanation" for automated decisions, ensuring users can understand and contest AI-driven outcomes. It also requires data protection by design and default, influencing AI to prioritize privacy, fairness, and transparency, potentially increasing development costs but fostering more ethical AI systems.

### 2. Ethical Principles Matching

A) Justice - Fair distribution of AI benefits and risks.

B) Non-maleficence - Ensuring AI does not harm individuals or society.

C) Autonomy - Respecting users’ right to control their data and decisions.

D) Sustainability - Designing AI to be environmentally friendly.

## Part 2: Case Study Analysis

### Case 1: Biased Hiring Tool

**Scenario:** Amazon’s AI recruiting tool penalized female candidates.

**Identify the source of bias:** The primary source of bias was the training data, which reflected historical hiring patterns dominated by male candidates in tech roles, leading the model to learn and perpetuate gender stereotypes.

**Propose three fixes to make the tool fairer:**
1. Diversify the training dataset by including balanced representations of gender, ethnicity, and other demographics.
2. Implement bias detection algorithms during training and deployment to monitor and mitigate disparities.
3. Incorporate human oversight in the decision-making process, such as requiring human review for final selections.

**Suggest metrics to evaluate fairness post-correction:**
- Demographic parity: Ensuring similar acceptance rates across protected groups.
- Equal opportunity difference: Measuring the difference in true positive rates between groups.
- Disparate impact ratio: Assessing the ratio of outcomes for disadvantaged vs. advantaged groups.

### Case 2: Facial Recognition in Policing

**Scenario:** A facial recognition system misidentifies minorities at higher rates.

**Discuss ethical risks:**
- Wrongful arrests and detentions, leading to unjust harm and erosion of trust in law enforcement.
- Privacy violations through mass surveillance without consent, infringing on individuals' rights.
- Amplification of systemic discrimination, disproportionately affecting marginalized communities and perpetuating cycles of inequality.

**Recommend policies for responsible deployment:**
- Limit use to specific, high-stakes scenarios with judicial oversight and require probable cause.
- Conduct regular audits and bias assessments, with mandatory reporting of error rates by demographic.
- Obtain explicit consent for data collection and provide opt-out mechanisms, alongside transparency in system capabilities and limitations.

## Part 4: Ethical Reflection

In a past project involving a recommendation system for e-commerce, I ensured ethical adherence by prioritizing user privacy through data anonymization and consent mechanisms. For future projects, such as an AI chatbot for mental health support, I would apply principles like non-maleficence by implementing safeguards against harmful advice, justice through inclusive training data, and explainability by providing users with reasons for recommendations. Regular audits and stakeholder feedback would be integral to maintaining ethical standards.