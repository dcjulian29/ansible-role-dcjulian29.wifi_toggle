# Ansible Role: dcjulian29.wifi_toggle

[![Lint](https://github.com/dcjulian29/ansible-role-dcjulian29.wifi_toggle/actions/workflows/lint.yml/badge.svg)](https://github.com/dcjulian29/ansible-role-dcjulian29.wifi_toggle/actions/workflows/lint.yml) [![GitHub Issues](https://img.shields.io/github/issues-raw/dcjulian29/ansible-role-dcjulian29.wifi_toggle.svg)](https://github.com/dcjulian29/ansible-role-dcjulian29.wifi_toggle/issues)

This an Ansible role to automatically enable and disable Wi-Fi adapter depending on Ethernet being enabled.

## Requirements

- Active Internet Connection.

## Installation

To use, use `requirements.yml` with the following git source:

```yaml
---
roles:
- name: dcjulian29.dcjulian29.wifi_toggle
  src: https://github.com/dcjulian29/ansible-role-dcjulian29.wifi_toggle.git
  version: main
  ```

Then download it with `ansible-galaxy`:

```shell
ansible-galaxy install -r requirements.yml
```

## Dependencies

- None
