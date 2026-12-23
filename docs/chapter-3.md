# Chapter 3: Secure SDLC & CI/CD Pipeline + DSOMM


## 📖 Read

- [ ] **Secure SDLC — threat modeling, security requirements, design review**
  - [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [ ] **Security gates — fail-fast policies, vulnerability thresholds in pipelines**
  - [GitLab Security Policies](https://docs.gitlab.com/user/application_security/policies/)
- [ ] **OWASP Top 10 — current edition and how each risk maps to pipeline controls**
  - [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## 🎓 Study

- [ ] **DSOMM four maturity levels in depth — dimensions, sub-dimensions, activities**
  - [OWASP DSOMM Project](https://owasp.org/www-project-devsecops-maturity-model/)
  - [DSOMM Usage Guide](https://dsomm.owasp.org/usage)
- [ ] **Pipeline secrets management — environment variables, vault patterns, no hardcoding**
  - [GitLab CI Variables](https://docs.gitlab.com/ci/variables/)

## 🧪 Lab

- [ ] **Extend your GitLab pipeline to include a dedicated "security" stage with placeholder jobs for SCA, SAST, DAST**
  - [Enable SAST in GitLab](https://docs.gitlab.com/user/application_security/sast/#configuration)
  - _Use `allow_failure: true` initially so the pipeline still passes while you tune thresholds._
