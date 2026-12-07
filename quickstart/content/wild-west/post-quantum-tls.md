---
date: '2026-12-06'
draft: false
title: 'Is Your Base Image Post-Quantum?'
weight: 5
number: '04'
role: 'Project #3'
icon: 'lock'
status: 'Live'
description: 'After the NSA told everyone to move to post-quantum encryption now: which Docker images already do it, and which only look like they do? A nightly table of real TLS handshakes.'
---

## The problem

On 2 December 2026 the NSA told operators of national security systems to move to **post-quantum encryption immediately**, with Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backing the call. Three days later Anthropic and OpenAI said their AI models had found weaknesses in some of the cryptography the internet uses today, and both moved their own migration to the first half of 2027.

For most companies, "post-quantum" starts with something boring: the **base image** in each Dockerfile. Whether a service negotiates post-quantum key exchange (ML-KEM) depends on the runtime and TLS library inside that image, and on their defaults. And the dangerous case doesn't look broken at all: the connection works, it just quietly uses classical crypto. Nobody publishes which images actually do it.

## The solution

A public table, re-run every night, of real TLS handshakes:

- **What's tested:** 78 client images (Python, Java, Node.js, Go, Ruby, PHP and .NET, including the short tags people actually write like `python:3.12`, plus Google distroless and Chainguard images; Debian, Ubuntu, Alpine, Red Hat, Rocky, Alma, Amazon Linux and Fedora) and 5 server images (nginx, HAProxy, Caddy). Each image has its own page with its history.
- **Three questions per image:** is it post-quantum with **default settings**? Can it do the two **CNSA 2.0** options (the P-384 + ML-KEM-1024 hybrid, and pure ML-KEM-1024)? And when you ask for post-quantum, does it **silently fall back** instead of failing?
- **How:** each image runs a tiny HTTPS client with its own runtime against a reference server that supports every post-quantum option and reports what was really negotiated. About 250 handshakes a night, in about 13 minutes.
- **Traps:** five common ways post-quantum gets lost without any error, re-tested every night.
- **Check your Dockerfile:** paste it and see the result for every image in it.

**First findings (7 December 2026):** 62 of 83 images are post-quantum by default. Not post-quantum by default: **every .NET runtime image, Java 21 (including Google's distroless), Ubuntu 24.04, Amazon Linux 2023, Red Hat UBI 9 / Rocky 9 / Alma 9, and Python on Debian bookworm**. The Red Hat family and Amazon Linux support it but don't turn it on. On Python bookworm and .NET images, asking for the CNSA settings through an OpenSSL config file is silently ignored and the connection stays classical. No Java version can do pure ML-KEM-1024 yet, including Java 27.

## Why this one

1. **The wave is now.** The NSA advisory and the AI labs' announcements turned a 2027–2030 plan into this quarter's work. Within days, a new open-source benchmark of the same libraries appeared, so speed mattered more than polish.
2. **It passed the coding-agent test, barely.** Before building, I gave a fresh AI coding agent a small three-service project and the question a security lead would ask. It answered correctly, in about 32 minutes, after downloading nine runtimes. It still had to guess how the Linux images behave, because it couldn't run them. So a one-project checker wasn't worth building. What's left is what an agent can't do in one chat: real images, every night, with history, findable in one search.

## The AI workflow experiment

Same rules as the first two projects: **the AI plans and builds, and I approve.** I approved three times: build it, publish it, and put it on this site.

> **The one rule the AI cannot bend:** every cell comes from a real handshake log, stored with the exact command and the image digest. The AI writes the tools but never decides a result.

**Where the AI was confidently wrong** (part of what I measure): a research agent mixed up two different announcements and reported that the AI labs had attacked the new post-quantum standards. A second check against the articles showed they hadn't. While building, the AI's local test reused a leftover file and briefly reported Go as not post-quantum; it caught this before anything was published.

## Status

**[Open the live table →](/wild-west/pq-tls/)** Updated every night. The code, every result and every log are public on [GitHub](https://github.com/yuvalbloch/pq-tls-readiness).
