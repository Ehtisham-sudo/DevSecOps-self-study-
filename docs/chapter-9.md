# Chapter 9: Vulnerability Management — DefectDojo


## 📖 Read

- [ ] **Vulnerability management lifecycle — discover, triage, remediate, verify**
  - [DefectDojo Docs](https://docs.defectdojo.com/)
  - [GitHub](https://github.com/DefectDojo/django-DefectDojo)
- [ ] **DefectDojo core concepts — Products, Engagements, Tests, Findings**
  - [About DefectDojo](https://docs.defectdojo.com/get_started/about/about_defectdojo/)
  - _DefectDojo ingests reports from 200+ tools (ZAP, Bandit, Dep-Check, etc.) and deduplicates findings centrally._
- [ ] **CVSS scoring — Base, Temporal, Environmental metrics; severity tiers**
  - [CVSS Spec (FIRST)](https://www.first.org/cvss/)
  - [NVD CVSS Calculator](https://nvd.nist.gov/vuln-metrics/cvss)

## 🎓 Study

- [ ] **DefectDojo installation via Docker Compose and initial setup**
  - [Get Started](https://docs.defectdojo.com/get_started/)
  - [Live Demo](https://demo.defectdojo.org/)
  - _Demo credentials: admin / 1Defectdojo@demo#appsec · The demo resets daily._
- [ ] **DefectDojo REST API — importing scan results, managing findings programmatically**
  - [API v2 Docs](https://docs.defectdojo.com/integrations/api-v2-docs/)
- [ ] **Deduplication strategies, SLA configuration, false positive marking in DefectDojo**
  - [DefectDojo Docs](https://docs.defectdojo.com/)

## 🧪 Lab

- [ ] **Deploy DefectDojo locally with Docker Compose; create a Product and Engagement**
  - [DefectDojo GitHub](https://github.com/DefectDojo/django-DefectDojo)
  - [Install Guide](https://docs.defectdojo.com/get_started/)
  - _Quickstart: `git clone https://github.com/DefectDojo/django-DefectDojo && cd django-DefectDojo && docker compose up -d`_
- [ ] **Import Bandit, Dependency-Check, and ZAP scan reports into DefectDojo; observe deduplication**
  - [Supported Tools (200+)](https://docs.defectdojo.com/integrations/supported-tools/)
- [ ] **Automate report upload from CI pipeline using DefectDojo REST API; gate on open Criticals**
  - [API v2 Reference](https://docs.defectdojo.com/integrations/api-v2-docs/)
  - _Full pipeline: Scan → Upload report → Query findings → Fail CI if CRITICAL count > 0_
