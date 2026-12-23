# Chapter 4: Software Component Analysis (SCA)


## 📖 Read

- [ ] **What is SCA? Vulnerable dependencies, CVE, CPE, NVD**
  - [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
  - _Maps to OWASP Top 10 A06:2021 — Vulnerable and Outdated Components._
- [ ] **OWASP Dependency-Check — how CPE matching and CVE lookup work**
  - [OWASP Project Page](https://owasp.org/www-project-dependency-check/)
  - [GitHub](https://github.com/dependency-check/DependencyCheck)
- [ ] **RetireJS — JavaScript library vulnerability scanner**
  - [RetireJS GitHub](https://github.com/RetireJS/retire.js)
  - [RetireJS Site](https://retirejs.github.io/retire.js/)

## 🎓 Study

- [ ] **OWASP Dependency-Check CLI reference and HTML/JSON report format**
  - [CLI Docs](https://dependency-check.github.io/DependencyCheck/dependency-check-cli/index.html)
- [ ] **Snyk — developer-first SCA with fix PRs**
  - [Snyk Docs](https://docs.snyk.io/)
  - [Snyk CLI GitHub](https://github.com/snyk/cli)
  - _Snyk CLI is free for open-source projects. Run `snyk test` in a repo to list vulnerable deps._
- [ ] **pip-audit / Safety — Python dependency vulnerability scanning**
  - [pip-audit GitHub](https://github.com/pypa/pip-audit)
  - [Safety GitHub](https://github.com/pyupio/safety)

## 🧪 Lab

- [ ] **Run OWASP Dependency-Check against a Java/Python project and interpret the HTML report**
  - [Download & Quickstart](https://dependency-check.github.io/DependencyCheck/)
  - _Command: `dependency-check.sh --project myApp --scan ./src --out ./report`_
- [ ] **Add a Dependency-Check job to your GitLab/Jenkins pipeline, set CVSS threshold to fail builds**
  - [Dep-Check Docs](https://dependency-check.github.io/DependencyCheck/)
