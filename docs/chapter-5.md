# Chapter 5: Static Application Security Testing (SAST)


## 📖 Read

- [ ] **What is SAST? AST analysis, taint tracking, false positives**
  - [OWASP Source Code Analysis](https://owasp.org/www-community/Source_Code_Analysis_Tools)
- [ ] **SpotBugs — Java bytecode analysis + Find Security Bugs plugin**
  - [SpotBugs Site](https://spotbugs.github.io/)
  - [GitHub](https://github.com/spotbugs/spotbugs)
  - [Find Security Bugs](https://find-sec-bugs.github.io/)
  - _400+ bug patterns. The Find Security Bugs plugin adds 144 security vulnerability types covering OWASP Top 10._
- [ ] **Brakeman — Rails-specific SAST scanner**
  - [Brakeman Site](https://brakemanscanner.org/)
  - [GitHub](https://github.com/presidentbeef/brakeman)
  - [Docs](https://brakemanscanner.org/docs/)
- [ ] **Bandit — Python security linter (PyCQA)**
  - [GitHub](https://github.com/PyCQA/bandit)
  - [Docs](https://bandit.readthedocs.io/en/latest/)
  - _Processes Python files into ASTs, runs 47+ security check plugins. Install: `pip install bandit`_
- [ ] **Secrets scanning with TruffleHog — detecting leaked credentials in git history**
  - [TruffleHog GitHub](https://github.com/trufflesecurity/trufflehog)
  - _Classifies 800+ secret types with live credential verification. Scans git history, Docker images, S3 buckets._

## 🎓 Study

- [ ] **SpotBugs Maven plugin configuration — `spotbugs-maven-plugin` report formats**
  - [Maven Plugin Docs](https://spotbugs.github.io/spotbugs-maven-plugin/)
  - [find-sec-bugs GitHub](https://github.com/find-sec-bugs/find-sec-bugs)
- [ ] **Bandit severity/confidence flags, skipping false positives with inline `# nosec`**
  - [Bandit Configuration](https://bandit.readthedocs.io/en/latest/config.html)
- [ ] **TruffleHog verified vs unverified secrets — exit codes, CI integration**
  - [TruffleHog GitHub Action](https://github.com/marketplace/actions/trufflehog-oss)

## 🧪 Lab

- [ ] **Run Bandit on a Python codebase; interpret severity HIGH/MEDIUM/LOW findings**
  - [Bandit GitHub](https://github.com/PyCQA/bandit)
  - _Command: `bandit -r ./src -f json -o bandit-report.json`_
- [ ] **Run TruffleHog against a git repo to find committed secrets**
  - [TruffleHog GitHub](https://github.com/trufflesecurity/trufflehog)
  - _Test with: `trufflehog git https://github.com/trufflesecurity/test_keys` (public test repo)_
- [ ] **Add SAST job (Bandit or SpotBugs) to CI pipeline; publish reports as artifacts**
  - [GitLab SAST Guide](https://docs.gitlab.com/user/application_security/sast/)
