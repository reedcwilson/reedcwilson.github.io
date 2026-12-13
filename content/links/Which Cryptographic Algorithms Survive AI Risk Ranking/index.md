---
title: "Which Cryptographic Algorithms Survive AI? Risk Ranking"
date: 2026-12-13T09:33:02-07:00
lastmod: 2026-12-13T09:33:02-07:00
draft: true
description: "Ranks 60 crypto algorithms into five tiers by how much algebraic structure an AI attacker can exploit: hashes, AES-256, and ChaCha20 are \"bedrock\" (no trapdoor), X25519/Ed25519 are \"solid\" (40 years of generic search only), lattice schemes like ML-KEM are \"watch,\" RSA and classic Diffie-Hellman are \"exposed\" (best attack keeps improving), and SHA-1/MD5/SIKE are \"gone.\" As of late 2026 no current standard has a published break, but a realistic AI improvement might halve the effective bit security, and RSA-1024 is already within reach of a well-funded GPU fleet. The practical recommendation: deploy hybrid key exchange (X25519 + ML-KEM-768) everywhere, stop carrying secrets under RSA, and treat longer RSA keys as a delay, not a fix. The ranking is the author's judgment, not a measurement, and it expands a post-AI cryptography guide."
tags: []
categories: []
source_url: https://piszczek.pl/blog/cryptographic-algorithms-ai-risk-ranking
source_type: article
---

[Which Cryptographic Algorithms Survive AI? Risk Ranking](https://piszczek.pl/blog/cryptographic-algorithms-ai-risk-ranking)

## 

> 
