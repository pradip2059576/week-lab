# Cybersecurity in IoT-based smart farming

## Research question

How can cybersecurity measures protect connected devices, farm data and critical operations in IoT-based smart farming systems?

## From sensor readings to farm decisions

Consider an irrigation system that uses soil moisture readings to decide when to water a crop. A false reading could trigger unnecessary watering, while a missing reading could delay irrigation. These examples illustrate why the accuracy and availability of data matter alongside confidentiality.

Ferrag et al. (2020) organise agricultural IoT threats around the security properties at risk, including authentication, integrity and availability. Gyamfi et al. (2026) reviewed 103 studies and found that service disruption, tampering and impersonation were frequently discussed. Together, these reviews suggest three questions for an irrigation system. Which sensor sent the reading? Has the reading changed in transit? Can the farmer still manage irrigation if communication fails?

## Matching safeguards to farm operations

Device authentication can help the controller recognise an authorised sensor. Authenticated encryption can protect readings in transit, while separate permissions for viewing data and changing watering schedules can limit who controls the pump. A genuine sensor may still produce inaccurate readings. Comparing its output with nearby sensors could help identify unusual values before a watering decision is made.

Gyamfi et al. (2026) identify machine learning as a common approach to detecting unusual activity, but report limited field validation. For example, a sudden rise in soil moisture could reflect rainfall. A useful field evaluation would measure how often the system flags normal weather changes and how quickly staff can resolve alerts.

## Research gap and conclusion

Ferrag et al. (2020) help identify what needs protection, while Gyamfi et al. (2026) highlight uncertainty about how well proposed safeguards work on farms. A useful next study would compare basic device authentication and protected communication with the same controls plus anomaly detection over a growing season. False alarms, battery use, missed irrigation cycles and recovery time would show whether the additional monitoring improves day-to-day reliability at an acceptable cost.

## References

Ferrag, M. A., Shu, L., Yang, X., Derhab, A., & Maglaras, L. (2020). Security and privacy for green IoT-based agriculture: Review, blockchain solutions, and challenges. IEEE Access, 8, 32031–32053. https://doi.org/10.1109/ACCESS.2020.2973178

Gyamfi, E. K., Kropczynski, J., Bou Abdo, J., Johnson, J. S., Yakubu, M. A., Tsetse, A. K., & Abagale, G. K. (2026). Cybersecurity and privacy in AI-enabled agricultural IoT ecosystems: A systematic review of threats, safeguards, and resilience gaps. Algorithms, 19(10), 827. https://doi.org/10.3390/a19100827