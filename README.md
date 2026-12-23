# AI Governance & Technical Auditing Framework
## AI Bias Risk Assessment: Facial Recognition Using NIST AI RMF

**Authors:** Jake Kantor, Greg Arcand, Marcus Lee
**Institution:** Old Dominion University — M.S. Cybersecurity, AI Security  
**Course:** CYSE 640: Trustworthy and Responsible AI  
**Framework:** NIST AI RMF 1.0  
**Dataset:** UTKFace (23,708 facial images)

---

## Executive Summary

This project applies the NIST AI Risk Management Framework to conduct a comprehensive bias and security risk assessment of a facial recognition AI system trained on the UTKFace dataset. The assessment evaluates model robustness, adversarial vulnerability, demographic fairness, explainability, and privacy — producing governance recommendations aligned with the EU AI Act, NYC Local Law 144, and NIST AI RMF controls.

Key findings demonstrate that unmitigated facial recognition models exhibit significant demographic bias, extreme adversarial vulnerability, and substantial privacy-utility tradeoffs that require active governance intervention before responsible deployment.

---

## Dataset

**UTKFace Dataset**
- 23,708 facial images labeled with age, gender, and race
- Gender distribution: 12,391 male (52.3%), 11,314 female (47.7%)
- Race distribution: White (42.5%), Black (19.1%), Indian (16.8%), Asian (14.5%), Other (7.1%)
- Assessment subset: 1,000 images (resource-constrained environment)
- Images preprocessed to 64×64 grayscale tensors

**Dataset Limitation:** Significant racial imbalance with White subjects overrepresented at 42.5%. This imbalance directly contributes to disparate model performance across demographic groups and represents a governance risk for any production deployment.

---

## NIST AI RMF Framework Application

This assessment maps to the four core NIST AI RMF functions:

### GOVERN
- Defined scope, prediction task, and ethical constraints prior to model development
- Identified protected demographic groups (race, gender) requiring fairness monitoring
- Documented dataset limitations and their governance implications
- Applied negative prompt controls in generative components to prevent harmful outputs

### MAP
- Mapped AI system risks across robustness, fairness, privacy, and explainability domains
- Identified high-risk deployment contexts: hiring, surveillance, law enforcement
- Documented dataset bias as a primary upstream risk factor

### MEASURE
- Quantified model performance across demographic groups using TPR, FPR, accuracy, and precision
- Measured adversarial vulnerability through FGSM attack success rates
- Evaluated privacy-utility tradeoffs across multiple epsilon values
- Applied LIME explainability to identify which facial regions drive model decisions

### MANAGE
- Implemented bias mitigation through sample re-weighting and threshold calibration
- Demonstrated adversarial training as a defense mechanism
- Evaluated Differential Privacy and Federated Learning as privacy-enhancing alternatives
- Documented residual risks and recommended next steps

---

## Key Results

### Baseline Model Performance
| Metric | Value |
|--------|-------|
| Overall accuracy | 65.5% (131/200) |
| Male recall | 90.3% (84/93) |
| Female recall | 43.9% (47/107) |
| Male precision | 58.3% (84/144) |
| Female precision | 83.9% (47/56) |

![Baseline confusion matrix](results/baseline/confusion-matrix.png)

**Finding:** The baseline model is strongly biased toward predicting "male". It recognizes 90.3% of male subjects but misclassifies 56.1% of female subjects.

> **Correction:** earlier versions of this project had the UTKFace gender labels reversed (the dataset uses 0 = male, 1 = female), so they reported this bias in the opposite direction. The figures above are read directly from the confusion matrix.

---

### Robustness and Adversarial Vulnerability
| Test Condition | Accuracy |
|----------------|----------|
| Clean images (baseline) | 70.0% |
| Gaussian noise perturbation | 46.5% |
| FGSM adversarial attack (ε=0.1) | 14.5% |
| Adversarially trained model — clean images | 57.5% |
| Adversarially trained model — adversarial images | 100.0% |

**Finding:** The baseline model is highly vulnerable to adversarial attack. An untargeted, white-box FGSM perturbation at epsilon=0.1 reduced accuracy from 70.0% to 14.5%. At this epsilon the noise is visible in the samples below, although the faces stay easy to recognize. This represents an extreme security risk in any deployment context where adversarial manipulation is possible.

![Samples before and after FGSM](results/adversarial/adversarial-samples-with-diff.png)

Adversarial training raised accuracy on these same FGSM examples to 100%, while clean accuracy fell from 70.0% to 57.5%. **Read the 100% with care:** the examples were crafted against the baseline model, not the hardened one, and scoring higher on attacked images than on clean ones suggests the model learned to use the FGSM noise pattern itself as a cue. It is not evidence of general robustness. Attacks crafted against the hardened model, and PGD or Carlini-Wagner, were not evaluated.

---

### Fairness Metrics by Demographic Group (Before Mitigation)
Race categories: 0=White, 1=Black, 2=Asian, 3=Indian, 4=Other

TPR and FPR treat label 1 (female) as the positive class.

| Group | n | TPR before | TPR after calibration | FPR before | FPR after calibration |
|---|---:|---:|---:|---:|---:|
| White | 141 | 0.419 | 0.419 | 0.104 | 0.104 |
| Black | 17 | 0.222 | 0.444 | 0.125 | 0.250 |
| Asian | 27 | 0.571 | 0.571 | 0.077 | 0.077 |
| Indian | 9 | 0.600 | 0.600 | 0.000 | 0.000 |
| Other | 6 | 0.600 | 0.600 | 0.000 | 0.000 |

**Finding:** The model performed worst for Black subjects (TPR 0.222), against 0.419 to 0.600 for the other groups. With 6 to 27 test images in every group except White, these gaps need confirming on the full dataset.

**Mitigation:** Lowering the decision threshold from 0.5 to 0.3 for the lowest-TPR group doubled its TPR (0.222 to 0.444) and narrowed the largest TPR gap from 0.378 to 0.181. The cost was a doubled false positive rate for that group (0.125 to 0.250). Re-weighting minority groups during training is implemented in the notebook; its results are not published here.

---

### Privacy-Utility Tradeoffs

**Differential Privacy (diffprivlib Logistic Regression)**
| Epsilon | Accuracy |
|---------|----------|
| 0.1 | 48.0% |
| 0.5 | ~47-48% |
| 1.0 | 47.0% |
| 5.0 | 47.0% |

**Federated Learning (3 simulated clients, naive weight averaging)**
| Model | Accuracy |
|-------|----------|
| Baseline CNN | 65.5% |
| DP Logistic Regression (ε=1.0) | 47.0% |
| Federated Learning | 77.0% |

**Finding:** Differential Privacy imposed a significant utility cost — accuracy dropped from 65.5% to approximately 47% across epsilon values, suggesting strong privacy guarantees come at substantial performance cost for this task. Federated Learning achieved 77% accuracy while simulating a privacy-preserving distributed training approach, demonstrating a more favorable privacy-utility balance for this use case.

---

### Explainability (LIME)
LIME analysis identified that the model primarily relies on facial edges, structural contours (nose, jawline, eye regions), and boundaries between facial features and background to make gender classifications.

**Governance Implication:** While the model focuses on intuitive facial regions, the reliance on edge and structural features rather than holistic facial understanding raises concerns about robustness to image quality variations and potential sensitivity to demographic features associated with facial structure rather than gender specifically.

---

## Regulatory Mapping

### EU AI Act (Annex III high-risk obligations apply from December 2, 2027)
*The original date was August 2, 2026. The Digital Omnibus on AI, Regulation (EU) 2026/1744, moved it.*

Facial recognition systems used in high-risk contexts (hiring, law enforcement, education) are classified as high-risk AI systems under Annex III. This assessment addresses key Article requirements:
- **Article 9 (Risk Management):** Documented risk identification and mitigation across all assessment phases
- **Article 10 (Training Data):** Identified dataset imbalance and demographic representation gaps
- **Article 13 (Transparency):** LIME explainability demonstrates model decision transparency
- **Article 15 (Accuracy and Robustness):** Adversarial testing quantifies robustness limitations

### NYC Local Law 144
Requires bias audits for automated employment decision tools. This assessment methodology — measuring TPR and FPR by demographic group before and after mitigation — is related to, but does not replace, a Local Law 144 audit, which reports selection rates and impact ratios and must be done by an independent auditor.

### NIST AI RMF Alignment
Full framework mapping across GOVERN, MAP, MEASURE, and MANAGE functions as documented above.

---

## Governance Recommendations

1. **Do Not Deploy Without Bias Mitigation** — Baseline model TPR disparities across racial groups are unacceptable for any regulated deployment context. Re-weighting or threshold calibration must be applied and validated before production use.

2. **Implement Adversarial Robustness Testing as Standard Practice** — The 55.5 percentage point accuracy drop under FGSM attack demonstrates that standard accuracy metrics are insufficient for security-critical deployments. Adversarial testing should be required pre-deployment and after any model update.

3. **Address Training Data Imbalance** — The White-dominant dataset (42.5%) structurally disadvantages minority group performance. Organizations deploying facial recognition must either rebalance training data or document and disclose demographic performance disparities.

4. **Evaluate Privacy Mechanism Fit** — Differential Privacy imposes significant accuracy costs for this task. Federated Learning demonstrated better privacy-utility balance. Privacy mechanism selection should be driven by deployment context risk assessment, not default implementation.

5. **Establish Ongoing Monitoring** — LIME explainability should be applied continuously in production to detect feature drift — changes in which facial regions drive decisions may indicate model drift or emerging bias.

6. **Scope Adversarial Testing Beyond FGSM** — This assessment focused on FGSM. Production deployments require testing against PGD, Carlini-Wagner, and transfer attacks to fully characterize adversarial risk.

---

## Technical Stack

| Category | Tools |
|----------|-------|
| ML Framework | TensorFlow, Keras |
| Explainability | LIME |
| Adversarial Testing | FGSM (custom implementation) |
| Privacy | diffprivlib, Federated Learning simulation |
| Generative AI | Stable Diffusion v1.5, GPT-2 |
| Data Processing | PyTorch, NumPy, Pandas, PIL |
| Visualization | Matplotlib |
| Environment | Google Colab (GPU) |

---

## Repository Structure

```
AI-Governance-Technical-Auditing-Framework/
├── README.md
├── executive_summary.md
├── project_self_assessment.md
├── requirements.txt
├── SOP-AI-Bias-Risk-Assessment.md
├── notebooks/
│   └── BiasAssessment.ipynb
├── data/
│   └── README.md
├── templates/
│   ├── ai_risk_assessment_template.md
│   └── ai_governance_policy_template.md
├── tools/
│   ├── vendor_ai_governance_questionnaire.md
│   └── ai_governance_training_materials.md
└── results/
    ├── baseline/
    ├── adversarial/
    ├── explainability/
    ├── fairness/
    ├── privacy/
    └── generative/
```

---

## Limitations

- Results come from two separate training runs: 65.5% baseline accuracy (baseline, fairness and privacy sections) and 70.0% (robustness section)
- The adversarially trained model was tested on examples crafted against the *baseline* model, so its 100% score measures resistance to transferred FGSM noise, not to a white-box attack on the hardened model
- Per-group test samples are very small (6 to 141 images), so group differences are indicative only
- Dataset limited to 1,000 images due to compute constraints (full dataset: 23,708)
- Adversarial testing limited to FGSM; comprehensive robustness requires additional attack types
- Federated Learning implementation uses naive weight averaging — production FL requires secure aggregation
- DP implementation uses Logistic Regression on flattened data, not directly comparable to CNN baseline

---

## Citation and Usage

UTKFace dataset is intended for research purposes. This assessment abides by UTKFace usage guidelines. All findings are produced for AI governance research and educational purposes.

---

*This project was completed as part of CYSE 640: Trustworthy and Responsible AI at Old Dominion University (Spring 2026). Methodology and governance recommendations represent original analysis.*
