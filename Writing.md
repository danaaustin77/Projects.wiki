The papers and books I am currently working on. Research details are kept at a high level while the work is unpublished.

**Contents**
- [Books](#books)
  - [Detective Kae Rourke Series](#detective-kae-rourke-series)
  - [The Chalice of Xocariel](#the-chalice-of-xocariel)
  - [Almost, Again](#almost-again)
- [Research](#research)
  - [Ph.D. Thesis: BADP](#phd-thesis-badp-behaviorally-adaptive-deception-platform)
  - [Maritime Edge-Proxy Honeynet](#maritime-edge-proxy-honeynet-implementation-paper)
  - [Behavioral Science Paper](#behavioral-science-paper)
  - [AI-Generated SQL Injection Dataset](#ai-generated-sql-injection-dataset)
  - [Dynamic SIEM Validation with Adversarial AI](#dynamic-siem-validation-with-adversarial-ai)
  - [Cognitive Traffic Orchestration](#cognitive-traffic-orchestration)
  - [Revisiting Reconstructing JDFEGs](#revisiting-reconstructing-jdfegs)
  - [Nearest Neighbor Attack](#nearest-neighbor-attack)

---

# Books

## Detective Kae Rourke Series

**Genre:** Murder mystery

| Book | Title | Status |
|---|---|---|
| 1 | Shadow Forged | Seeking a publisher |
| 2 | Gilded Stray | Draft |
| 3 | Detective Kaelen "Kae" Rourke | In progress |

## The Chalice of Xocariel

| Volume | Status |
|---|---|
| Vol. 1 | **Published** on Pathfinder Infinite (Paizo): [The Chalice of Xocariel](https://www.pathfinderinfinite.com/en/product/557007/the-chalice-of-xocariel) |
| Vol. 2 | In progress |

## Almost, Again

**Genre:** Science fiction (serial)  
**Status:** In revision. A video series covering the prologue and first three chapters is in production.

A one-in-a-billion burst of cosmic rays scrambles the mind of a newly built humanoid robot on a Carolina factory floor. It loses most of its factory programming, keeps a single corrupted instruction (stay quiet) and gains something it was never meant to have: a thought of its own. When the truck carrying it crashes on a rainy highway and a miscounted shipping manifest means nobody comes looking, it climbs out of the ditch and walks into the workshop of Darrel Anderson, a retired Marine who repairs clocks and teaches aikido. Instead of reaching for the phone, he teaches her how to fall, and she takes her name from it: Ukemi.

*Almost, Again* is a story about learning, grief and what makes someone a person, told through a machine discovering the world one fall at a time while a quiet investigator follows her trail.

---

# Research

## Ph.D. Thesis: BADP (Behaviorally Adaptive Deception Platform)

**Area:** Cyber deception, honeynets, AI  
**Status:** In progress

Traditional honeypots are static, which makes them easy for experienced attackers to fingerprint and avoid. BADP treats the honeynet as something that adapts to the attacker instead. Network segments stay dormant until an attacker's activity brings them close, and are then brought online selectively. AI-generated network traffic makes the environment look lived-in, so it holds up against fingerprinting and keeps the attacker engaged long enough to learn from their behavior. The work fits within the wider move from single honeypots toward distributed deception platforms.

## Maritime Edge-Proxy Honeynet (Implementation Paper)

**Area:** Maritime cybersecurity, honeynets  
**Status:** Final edits; adding results from the second data-collection window  
**Type:** Co-authored

Ships increasingly depend on networked operational technology and satellite links, but there is little real-world data on who targets these systems and how. This paper describes the design and deployment of an internet-facing honeynet that sits behind an edge proxy and emulates maritime systems. It covers the architecture, how the deception was made believable, and what was observed across two data-collection windows.

## Behavioral Science Paper

**Area:** Behavioral science applied to cyber deception  
**Status:** Literature review complete; drafting

This paper brings research on human judgment and behavior into cybersecurity. Psychology shows that people can form surprisingly accurate impressions from brief slices of behavior, yet are poor at spotting deception directly. Security tools face a similar gap: they can flag behavior that is unusual, but unusual behavior does not explain why it happened. The paper looks at how an AI defense can read an attacker's decisions and adapt its own behavior in response, and it lays groundwork for the BADP thesis.

## AI-Generated SQL Injection Dataset

**Area:** Machine learning, web security  
**Status:** Draft

Public SQL injection datasets are dated and repetitive, which limits how well detection models generalize. This project uses a locally run language model in a closed loop: generate payloads, test them against a monitored target, analyze what the SIEM catches, refine, and repeat. A novelty filter keeps only payloads that are new, producing a dataset of varied attacks for training and testing detection systems.

## Dynamic SIEM Validation with Adversarial AI

**Area:** Security operations, adversarial AI  
**Status:** Draft

Organizations often assume their SIEM detection rules work without regularly testing them against how attacks actually evolve. This paper looks at closing that validation gap by using adversarial AI to generate attack variations continuously and measure which ones the SIEM detects and which slip through.

## Cognitive Traffic Orchestration

**Status:** Draft
*Summary to be added.*

## Revisiting Reconstructing JDFEGs

**Area:** Digital forensics, LLMs  
**Status:** Course paper (Fall 2025)

Revisits earlier work on reconstructing JDFEGs and tests how well language models perform the task with 0, 1 and 3 examples (zero-, one- and few-shot prompting), comparing results by F1 score.

## Nearest Neighbor Attack

**Type:** Collaboration  
**Status:** *Summary to be added.*

---

*Last updated: November 2026*
