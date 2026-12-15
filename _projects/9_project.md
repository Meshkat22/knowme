---
layout: page
title: CodeBreakers
description: A browser-based curriculum that teaches Python and C++ side by side, built for real classrooms and zero-budget deployment.
importance: 1
category: software
website: https://codebreakers.meshkat.workers.dev
date: 2026-12-14
---

**CodeBreakers** is a free browser-based curriculum for learning Python and C++ side by side. It grew out of teaching programming to students aged 8–18 in mixed-ability groups: I needed something that worked on school hardware, needed no installation, and did not assume one language or one age group.

The course has 48 projects across four semesters. Every operation must be solved twice, once in Python and once in C++, so students learn that the idea matters more than the syntax.

- Python runs in the browser through **Pyodide**; C++ runs through a public compiler with caching and a fallback provider
- Grading, progress, streaks and unlocks are stored in **Supabase**, with codename sign-in instead of student email addresses
- Row-level security and role triggers isolate student records; I tested cross-account reads, writes and role escalation
- The interface includes accessibility settings, contrast-checked palettes and a teacher console
- Every reference solution was executed against real interpreters and checked with the same grader students use

**Stack:** HTML, CSS, vanilla JavaScript, Pyodide, Compiler Explorer/Wandbox, Supabase REST, PostgreSQL/RLS

**Live:** [codebreakers.meshkat.workers.dev](https://codebreakers.meshkat.workers.dev)
