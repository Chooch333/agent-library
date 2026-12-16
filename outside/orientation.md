# Orientation for outside reviewers

*Version 0.1.0 (2026-12-16).* A source file for Gemini's and ChatGPT's notebooks. Facts about how the system is built, no opinions about how well it works: judging that is your job.

## Who and what
- One person, Charles, runs a personal AI system. Claude (Anthropic's model) does the work: building software, running scheduled jobs, keeping records.
- The instructions Claude follows live in a GitHub repo called agent-library. Its main parts:
  - **Skills**: step-by-step procedures for a kind of job (a build, a review, a weekly run). Each is a SKILL.md file. A routing file, AGENT.md, says which phrase starts which skill.
  - **Experts**: written briefs for a field (coding, data storage, architecture, investing, how children learn...). When a judgment comes up in that field, Claude loads the brief and answers as that expert. That's called seating the expert. The list with each expert's field ("Call when") is experts/INDEX.md.
  - **Captains and crafts**: a captain covers a broad field; a craft is a narrower field under one or more captains. A captain checks a craft's low-confidence calls.
  - **Operators**: long-running roles that track one area of work (the Chief Engineer tracks the stack, the Dean tracks the children's learning app).
  - **The charter**: Charles's rules for how Claude works with him.
- Records live in a database called Project State: decisions (with Charles's words quoted), notes, plans, and a Next steps list of open work.

## How experts learn each week
- Every Sunday a scheduled job runs each expert: it reads new material from its sources and writes short notes ("lens-notes"), then a "fold" step writes the accepted notes into the expert's brief. Briefs are versioned in git, so any change can be walked back.
- Charles's own corrections are filed as decisions and become lens-notes the same day.

## Where your answer goes
- Charles pastes your eval answer into the Evals page of his dashboard. It is filed as a note against each expert you name in square brackets.
- On Sunday, each named expert splits your findings into single claims, re-checks each against the evidence without seeing which model raised it or first looking at its own past answer, and records keep, change or partial, with a confidence from 0 to 100 and what would change its mind. For a craft, its captain checks low-confidence calls.
- Changes it accepts become lens-notes. Disagreements, and rejections made with low confidence, go to Charles with your words quoted.
- So: name the right expert, quote the evidence, and make each finding stand on its own.

## What the packet is
- The weekly eval packet is built by Claude about its own work: counts and statuses (how many items each expert read and kept, which review processes ran, test results). It holds no note bodies.
- Claude says it is grading itself. Finding where that goes wrong is the point of your review.
