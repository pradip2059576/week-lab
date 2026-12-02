# MIT653 Week 3 — Literature Review

## Research question

How can cybersecurity measures protect connected devices, farm data and critical operations in IoT-based smart farming systems?

## Comparison of three research papers

| Paper | Methodology | Key findings | Research gap and relevance |
|---|---|---|---|
| Gupta et al. (2020) | Review of security and privacy risks using a multilayer smart farming architecture. | Risks occur across connected devices, communications and applications. | The framework shows where safeguards are needed. Further testing can establish how well specific safeguards work on farms. |
| Campoverde-Molina & Luján-Mora (2025) | Systematic literature review of 58 documents. | The review brings together evidence on threats, intrusion detection, case studies and security frameworks. | The review shows which approaches have been studied and provides a starting point for comparing how they perform across different farms. |
| Ferreira et al. (2025) | Experimental study that developed the Farm-Flow dataset and evaluated intrusion detection models using agricultural IoT network traffic. | Evaluated models achieved an F1 score above 0.90 for detecting malicious traffic in the benchmark. | The benchmark shows how intrusion detection can be evaluated. Detection accuracy and false alarms still need to be investigated across different farm networks. |

## Common themes and research gap

The papers identify three themes: device and data protection, threat detection, and validation under real farm conditions. In smart irrigation, device authentication can restrict access to controllers, encryption can protect sensor data in transit, and network monitoring can flag unusual activity. A question for further research is how reliably monitoring works across farms with different devices and intermittent connectivity.

## Literature map

```mermaid
flowchart TD
    A["Cybersecurity in IoT-based smart farming"]
    A --> B["Device and data protection"]
    A --> C["Threat detection"]
    A --> D["Validation on farms"]
    B --> E["Gupta et al. (2020): risks across system layers"]
    C --> F["Campoverde-Molina and Luján-Mora (2025): threats and safeguards"]
    C --> G["Ferreira et al. (2025): network monitoring benchmark"]
    G --> D
    D --> H["Research gap: detection accuracy and false alarms across farms"]
```

## References

1. Gupta, M., Abdelsalam, M., Khorsandroo, S., & Mittal, S. (2020). Security and privacy in smart farming: Challenges and opportunities. *IEEE Access, 8*, 34564–34584. https://doi.org/10.1109/ACCESS.2020.2975142
2. Campoverde-Molina, M., & Luján-Mora, S. (2025). Cybersecurity in smart agriculture: A systematic literature review. *Computers & Security, 150*, 104284. https://doi.org/10.1016/j.cose.2024.104284
3. Ferreira, R., Bispo, I. A., Rabadão, C., Santos, L., & Costa, R. L. de C. (2025). Farm-flow dataset: Intrusion detection in smart agriculture based on network flows. *Computers and Electrical Engineering, 121*, 109892. https://doi.org/10.1016/j.compeleceng.2024.109892
