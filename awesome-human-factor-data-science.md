![Human Factor Banner](human_factor_banner.png)

# 📚 Awesome Human Factor in Data Science

A curated list of resources, case studies, and guidelines exploring the intersection of Cognitive Biases, Human-AI Interaction, and Algorithmic Fairness in Data Science.

---

## 🧭 Human-AI Interaction Guidelines
Designing systems that work *with* humans, accounting for user expectations and fail-states.

* **[Microsoft HAX (Human-AI eXperience) Toolkit](https://www.microsoft.com/en-us/haxtoolkit/)**
  * Practical tools for creating responsible, user-centric AI systems. Includes the famous 18 HAX Guidelines on how AI should behave during initial interaction, during regular interaction, when things go wrong, and over time.
* **[Google PAIR (People + AI Research) Guidebook](https://pair.withgoogle.com/guidebook/)**
  * Best practices for designing AI products that focus on human needs, explaining model confidence, and handling data collection transparently.
* **[Apple Human Interface Guidelines for Machine Learning](https://developer.apple.com/design/human-interface-guidelines/machine-learning)**
  * Design principles focusing on privacy, implicit feedback, and managing user expectations in consumer AI.

## 🧠 Cognitive Biases in Data Science
Data is objective; humans are not. These are the most common cognitive traps that Data Scientists fall into during the Machine Learning lifecycle.

* **Confirmation Bias in EDA (Exploratory Data Analysis)**
  * *The Trap:* A Data Scientist hypothesizes that feature $X$ drives the target $Y$. During EDA, they only plot relationships that confirm this hypothesis and ignore confounding variables.
  * *The Fix:* Pre-register hypotheses, use automated EDA tools to force a holistic view, and seek disconfirming evidence ("Kill your darlings").
* **Sunk Cost Fallacy in Model Deployment**
  * *The Trap:* An engineering team spends 8 months building a massive Deep Learning model. In A/B testing, a simple Logistic Regression beats it. The team deploys the Deep Learning model anyway because "we spent too much time on it to throw it away."
  * *The Fix:* Set hard success criteria *before* development begins. Measure ROI strictly on performance, not effort.
* **Survivorship Bias in Churn Prediction**
  * *The Trap:* Analyzing only the behavior of current users to predict why people leave, ignoring the data of users who already churned or were banned.
* **Sampling Bias (Selection Bias)**
  * *The Trap:* Training a self-driving car algorithm exclusively on sunny California roads and deploying it in snowy Boston. The model is statistically perfect for its sample, but catastrophically flawed for reality.

## 💥 Case Studies: Mathematical Perfection, Human Failure
Real-world examples where the math was correct, but the human factor caused catastrophic failures.

* **[IBM Watson for Oncology's Failure](https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-and-incorrect-cancer-treatments/)**
  * *What Happened:* IBM's supercomputer was trained to recommend cancer treatments. It was mathematically brilliant but failed in hospitals globally.
  * *The Human Factor:* It was trained primarily on hypothetical patient cases created by doctors at a single hospital (Memorial Sloan Kettering), rather than real-world, diverse patient data. It encoded the *preferences* of those specific doctors, not universal medical truth. When deployed in Asia, its recommendations conflicted with local clinical guidelines and drug availability.
* **[Zillow's iBuying Collapse (Zestimate)](https://www.wsj.com/articles/zillow-relied-on-algorithms-to-buy-houses-it-cost-the-company-dearly-11636632000)**
  * *What Happened:* Zillow lost hundreds of millions and shut down its home-flipping business because its pricing algorithm was inaccurate in a volatile market.
  * *The Human Factor:* Automation Bias. Executives trusted the algorithm blindly, overriding human intuition that the market was overheating. The model couldn't account for the "Black Swan" human behaviors during the pandemic.
* **[Amazon's Sexist Recruiting Algorithm](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G/)**
  * *What Happened:* Amazon built an AI tool to review resumes. It ended up penalizing resumes that included the word "women's" (e.g., "Women's Chess Club Captain").
  * *The Human Factor:* The model was trained on 10 years of historical resumes submitted to Amazon. Because tech is historically male-dominated, the algorithm learned that "male" features correlated with success. It was mathematically sound based on historical data, but ethically broken.

## 🛠️ Tools for Auditing Fairness
* **[IBM AI Fairness 360 (AIF360)](https://aif360.res.ibm.com/)**: Comprehensive open-source toolkit of metrics to check for unwanted bias in datasets and ML models.
* **[Fairlearn](https://fairlearn.org/)**: Microsoft's open-source library to assess and improve the fairness of AI systems.
* **[What-If Tool (Google)](https://pair-code.github.io/what-if-tool/)**: Visual interface to probe AI models and test how different inputs affect predictions.

---
*Curated by DARKAIS - Building Responsible, Human-Centric AI.*
