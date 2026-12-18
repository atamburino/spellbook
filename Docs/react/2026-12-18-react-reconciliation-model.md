---
title: "React declarative UI and reconciliation"
source_url: ""
linked_urls: []
author: ""
saved: 2026-12-18
tags: [react, javascript, virtual-dom, reconciliation, ui]
requested_via: "Andy in chat"
---

# React declarative UI and reconciliation

## Post

> React is a JavaScript library for building user interfaces, and what makes it react is its declarative, component-based model where the UI is a pure function of state. You describe what the interface should look like for a given state, and when that state changes, React efficiently re-renders only the parts that depend on it through a process called reconciliation, using a virtual DOM to figure out the minimal set of actual DOM updates needed.

## Why saved

Handed over directly in chat to save as a reference in `spellbook`.

## Reference

A concise summary of React's core rendering model:

- **Declarative, component-based UI**: you build interfaces out of components and describe what the UI should look like for a given state, treating the UI as a pure function of state rather than mutating DOM nodes manually.
- **State-driven updates**: when state changes, React re-renders only the parts of the interface that depend on that state.
- **Reconciliation & virtual DOM**: React diffs the new UI description against the previous one using a virtual DOM to compute the minimal set of actual DOM updates needed.
