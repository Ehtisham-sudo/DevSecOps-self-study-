# Chapter 8: Compliance as Code


## 📖 Read

- [ ] **Compliance as Code concepts — controls, profiles, waivers**
  - [Chef InSpec Docs](https://docs.chef.io/inspec/)
  - [InSpec GitHub](https://github.com/inspec/inspec)
- [ ] **InSpec profile structure — controls, describe blocks, resources**
  - [InSpec Profiles](https://docs.chef.io/inspec/profiles/)
  - [InSpec Resources Reference](https://docs.chef.io/inspec/resources/)
- [ ] **OpenSCAP — SCAP standard, XCCDF, OVAL, scanning Linux**
  - [OpenSCAP Site](https://www.open-scap.org/)
  - [OpenSCAP GitHub](https://github.com/OpenSCAP/openscap)

## 🎓 Study

- [ ] **InSpec CLI — exec, check, init, archive; JSON reporter output**
  - [InSpec CLI Reference](https://docs.chef.io/inspec/cli/)
- [ ] **dev-sec InSpec profiles — OS hardening, SSH hardening, Docker hardening baselines**
  - [Linux Baseline Profile](https://github.com/dev-sec/linux-baseline)
  - [SSH Baseline Profile](https://github.com/dev-sec/ssh-baseline)
- [ ] **SCAP Security Guide (SSG) — pre-built compliance profiles for RHEL, Ubuntu, Docker**
  - [ComplianceAsCode GitHub](https://github.com/ComplianceAsCode/content)

## 🧪 Lab

- [ ] **Write a custom InSpec profile with 3+ controls: check SSH config, verify firewall, confirm file permissions**
  - [InSpec Profiles](https://docs.chef.io/inspec/profiles/)
  - [Resources Reference](https://docs.chef.io/inspec/resources/)
  - _Run: `inspec exec ./my-profile --reporter json:report.json cli`_
- [ ] **Run the dev-sec linux-baseline profile against a VM or Docker container**
  - [linux-baseline GitHub](https://github.com/dev-sec/linux-baseline)
  - _Command: `inspec exec https://github.com/dev-sec/linux-baseline -t ssh://user@host`_
- [ ] **Add InSpec compliance check to CI pipeline; fail on critical control failures**
  - [inspec exec CLI](https://docs.chef.io/inspec/cli/#exec)
