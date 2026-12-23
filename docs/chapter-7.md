# Chapter 7: Infrastructure as Code — Hardening


## 📖 Read

- [ ] **Ansible playbooks for server hardening — SSH, firewall, user accounts**
  - [Ansible Docs](https://docs.ansible.com/)
  - [dev-sec Hardening Collection](https://github.com/dev-sec/ansible-collection-hardening)
  - _The dev-sec collection provides battle-tested OS hardening roles for Linux servers._
- [ ] **Docker container hardening — non-root users, read-only fs, capabilities, seccomp**
  - [Docker Security Docs](https://docs.docker.com/engine/security/)
  - [--security-opt Flag](https://docs.docker.com/reference/cli/docker/container/run/#security-opt)
- [ ] **CIS Benchmarks — hardening standards for Linux and Docker**
  - [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
  - [Docker Bench Security](https://github.com/docker/docker-bench-security)

## 🎓 Study

- [ ] **Ansible roles, variables, templates (Jinja2), idempotency**
  - [Ansible Roles Guide](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [ ] **Trivy — container image vulnerability scanner**
  - [Trivy Site](https://trivy.dev/)
  - [GitHub](https://github.com/aquasecurity/trivy)
  - _Scans container images, file systems, and IaC for CVEs and misconfigurations. Command: `trivy image <image>`_

## 🧪 Lab

- [ ] **Write an Ansible playbook that hardens SSH: disable root login, change port, enforce key-only auth**
  - [lineinfile module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/lineinfile_module.html)
- [ ] **Scan a Docker image with Trivy; interpret CRITICAL/HIGH CVEs and upgrade base image**
  - [Trivy: Container Images](https://trivy.dev/latest/docs/target/container_image/)
- [ ] **Run Docker Bench Security script against your running containers**
  - [Docker Bench GitHub](https://github.com/docker/docker-bench-security)
