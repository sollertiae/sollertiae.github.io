---
title: Projects
icon: fas fa-code
order: 5
---

## [corvus](https://github.com/sollertiae/corvus-shell)
A Unix shell written in C++. It handles job control through fork and exec,
chains an arbitrary number of commands through pipes, and supports I/O
redirection and signal handling.

## [muninn](https://github.com/sollertiae/muninn)
A secrets manager built around AES-256-GCM and Argon2id key derivation.
Secrets are kept in mlock-protected memory, and the process is hardened
against ptrace-based inspection.

## [hermes](https://github.com/sollertiae/hermes)
A concurrent job scheduler with cron-style scheduling, Redis-backed
persistence, and jobs executed over HTTP.

## [huginn](https://github.com/sollertiae/huginn)
A Linux kernel logging module exposing a char device and procfs interface,
backed by a ring buffer that records the PID, UID, and timestamp of each entry.