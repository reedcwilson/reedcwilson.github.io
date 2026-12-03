---
title: "What to Make of the NSA Advisory"
date: 2026-12-03T09:34:21-07:00
lastmod: 2026-12-03T09:34:21-07:00
draft: true
description: "NSA is urging an immediate, accelerated transition to post-quantum crypto (ML-DSA and ML-KEM) after AI companies disclosed a classical attack that likely breaks or significantly weakens 256-bit elliptic curves (P-256, Curve25519/X25519/Ed25519). RSA and P-384 are endorsed as interim stopgaps for key exchange and authentication, but the author stresses they are only a bridge, not a destination. The practical to-do list: move TLS to X25519MLKEM768 hybrids now, rotate PKI roots to ML-DSA (or RSA 3072/P-384 if ML-DSA isn't available), and plan for full ML-DSA/ML-KEM rollout, prioritizing it over other crypto work. The urgency is amplified by harvest-now-decrypt-later: adversaries are already collecting encrypted traffic to crack later, so non-PQ connections may be retroactively compromised sooner than expected."
tags: []
categories: []
source_url: https://words.filippo.io/nsa-advisory/
source_type: article
---

[What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)

## 

> 
