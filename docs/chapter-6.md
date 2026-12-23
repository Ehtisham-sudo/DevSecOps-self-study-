# Chapter 6: Dynamic Application Security Testing (DAST)


## 📖 Read

- [ ] **DAST vs SAST — live app scanning, active/passive scan modes**
  - [OWASP: Static vs Dynamic](https://owasp.org/www-community/controls/Static_Code_Analysis)
- [ ] **OWASP ZAP — proxy, active scanner, spider, alerts**
  - [ZAP Homepage](https://www.zaproxy.org/)
  - [Getting Started](https://www.zaproxy.org/docs/desktop/start/)
  - [GitHub](https://github.com/zaproxy/zaproxy)
  - _World's most widely used open-source web app scanner. Runs as a proxy between your browser and target._
- [ ] **ZAP API & automation framework for CI/CD integration**
  - [ZAP API Docs](https://www.zaproxy.org/docs/api/)
  - [ZAP All Docs](https://www.zaproxy.org/docs/)
- [ ] **Burp Suite Dastardly — free CI-friendly DAST scanner**
  - [Dastardly Homepage](https://portswigger.net/burp/dastardly)
  - [GitHub Action](https://github.com/PortSwigger/dastardly-github-action)
  - _Docker-based scanner from PortSwigger; runs 7 checks including XSS, SQL injection. Free for CI use._

## 🎓 Study

- [ ] **ZAP scan types — Baseline, Full Scan, API Scan; reading alert HTML report**
  - [ZAP Scan Types](https://www.zaproxy.org/docs/scans/)
- [ ] **ZAP mapping to OWASP Top 10 2021**
  - [ZAPping the Top 10 (2021)](https://www.zaproxy.org/docs/guides/zapping-the-top-10-2021/)

## 🧪 Lab

- [ ] **Run ZAP Baseline scan against OWASP Juice Shop (Docker) and review the report**
  - [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
  - [Juice Shop GitHub](https://github.com/OWASP/www-project-juice-shop)
  - _Start Juice Shop: `docker run -d -p 3000:3000 bkimminich/juice-shop` Then run ZAP baseline scan against `http://localhost:3000`_
- [ ] **Integrate ZAP Baseline scan into CI pipeline using the Docker image; fail on High alerts**
  - [ZAP Docker Docs](https://www.zaproxy.org/docs/docker/)
