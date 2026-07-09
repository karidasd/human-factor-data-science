![Human Factor Banner](human_factor_banner.png)

# 📚 Awesome Human Factor in Data Science

A curated, comprehensive list of resources, case studies, academic papers, and guidelines exploring the intersection of Cognitive Biases, Human-AI Interaction, and Algorithmic Fairness in Data Science.

---

## 🧭 Human-AI Interaction Guidelines
Designing systems that work *with* humans, accounting for user expectations, trust, and fail-states.

* **[Microsoft HAX (Human-AI eXperience) Toolkit](https://www.microsoft.com/en-us/haxtoolkit/)**
  * Practical tools for creating responsible, user-centric AI systems. Includes the famous 18 HAX Guidelines on how AI should behave during initial interaction, during regular interaction, when things go wrong, and over time.
* **[Google PAIR (People + AI Research) Guidebook](https://pair.withgoogle.com/guidebook/)**
  * Best practices for designing AI products that focus on human needs, explaining model confidence, and handling data collection transparently.
* **[Apple Human Interface Guidelines for Machine Learning](https://developer.apple.com/design/human-interface-guidelines/machine-learning)**
  * Design principles focusing on privacy, implicit feedback, and managing user expectations in consumer AI.
* **[IBM Design for AI](https://www.ibm.com/design/ai/)**
  * IBM's framework focusing on human-centered design for enterprise AI, emphasizing transparency and human-in-the-loop (HITL) workflows.

## 🧠 Cognitive Biases in Data Science
Data is objective; humans are not. These are the most common cognitive traps that Data Scientists fall into during the Machine Learning lifecycle.

* **[Confirmation Bias in Exploratory Data Analysis (EDA)](https://towardsdatascience.com/confirmation-bias-in-data-science-8a2e5d59eb2)**
  * *The Trap:* A Data Scientist hypothesizes that feature $X$ drives the target $Y$. During EDA, they only plot relationships that confirm this hypothesis and ignore confounding variables.
* **[Sunk Cost Fallacy in Model Deployment](https://thedecisionlab.com/biases/the-sunk-cost-fallacy)**
  * *The Trap:* An engineering team spends 8 months building a massive Deep Learning model. In A/B testing, a simple Logistic Regression beats it. The team deploys the Deep Learning model anyway because "we spent too much time on it to throw it away."
* **[Survivorship Bias in Churn Prediction](https://en.wikipedia.org/wiki/Survivorship_bias)**
  * *The Trap:* Analyzing only the behavior of current users to predict why people leave, ignoring the data of users who already churned or were banned. Classic example: analyzing the armor of returning WWII bombers without looking at the planes that crashed.
* **[Sampling Bias (Selection Bias)](https://hbr.org/2019/09/the-hidden-biases-in-big-data)**
  * *The Trap:* Training a self-driving car algorithm exclusively on sunny California roads and deploying it in snowy Boston. The model is statistically perfect for its sample, but catastrophically flawed for reality.

## 💥 Case Studies: Mathematical Perfection, Human Failure
Real-world examples where the math was correct, but the human factor caused catastrophic failures.

* **[IBM Watson for Oncology's Failure](https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-and-incorrect-cancer-treatments/)**
  * *What Happened:* IBM's supercomputer was trained to recommend cancer treatments. It was mathematically brilliant but failed in hospitals globally.
  * *The Human Factor:* It was trained primarily on hypothetical patient cases created by doctors at a single hospital (Memorial Sloan Kettering). It encoded the *preferences* of those specific doctors, not universal medical truth. When deployed in Asia, its recommendations conflicted with local clinical guidelines and drug availability.
* **[Zillow's iBuying Collapse (Zestimate)](https://www.wsj.com/articles/zillow-relied-on-algorithms-to-buy-houses-it-cost-the-company-dearly-11636632000)**
  * *What Happened:* Zillow lost hundreds of millions and shut down its home-flipping business because its pricing algorithm was inaccurate in a volatile market.
  * *The Human Factor:* Automation Bias. Executives trusted the algorithm blindly, overriding human intuition that the market was overheating during the pandemic.
* **[Amazon's Sexist Recruiting Algorithm](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G/)**
  * *What Happened:* Amazon built an AI tool to review resumes. It ended up penalizing resumes that included the word "women's" (e.g., "Women's Chess Club Captain").
  * *The Human Factor:* The model was trained on 10 years of historical resumes submitted to Amazon. Because tech is historically male-dominated, the algorithm learned that "male" features correlated with success. It was mathematically sound based on historical data, but ethically broken.
* **[COMPAS Recidivism Algorithm](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)**
  * *What Happened:* A software used by US courts to predict if defendants would re-offend was found to be highly biased against African Americans.
  * *The Human Factor:* The target variable (arrests) was a proxy for the actual crime rate. Because of human systemic policing biases, minority neighborhoods were over-policed, leading to higher arrest records, which the algorithm learned as a direct correlation to crime.
* **[Google Photos "Gorilla" Incident](https://www.wired.com/story/when-it-comes-to-gorillas-google-photos-remains-blind/)**
  * *What Happened:* Google's image recognition algorithm tagged photos of Black people as gorillas.
  * *The Human Factor:* The training dataset was insufficiently diverse (Sampling Bias). The engineering team lacked diversity to catch this extreme edge case during quality assurance testing.

## 🛠️ Tools for Auditing Fairness & Human Trust
Open-source frameworks to inject transparency and ethics into your ML pipelines.

* **[Fairlearn](https://fairlearn.org/)**: Microsoft's open-source library to assess and mitigate unfairness in AI systems using reduction algorithms.
* **[IBM AI Fairness 360 (AIF360)](https://aif360.res.ibm.com/)**: Comprehensive open-source toolkit of over 70 metrics to check for unwanted bias in datasets and ML models.
* **[What-If Tool (Google)](https://pair-code.github.io/what-if-tool/)**: Visual interface to probe AI models and test how different inputs affect predictions without writing code.
* **[Aequitas](http://aequitas.dssg.io/)**: An open-source bias audit toolkit for machine learning developers, analysts, and policymakers.
* **[SHAP (SHapley Additive exPlanations)](https://shap.readthedocs.io/en/latest/)**: A game theoretic approach to explain the output of any machine learning model, helping humans trust black-box algorithms.

---
*Curated by DARKAIS - Building Responsible, Human-Centric AI.*
