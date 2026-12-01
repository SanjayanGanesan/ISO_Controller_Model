# ISO 27001 Policy Gap Checker

A tool that checks a company's security policy against ISO 27001 controls and flags the gaps for a human reviewer.

## Problem
ISO 27001 checks are usually done by hand. Reviewers read policy documents and compare them to the required controls one by one. This is slow and easy to get wrong.

## What it does
The tool reads a company's security policy and compares it to a set of ISO 27001 controls. For each control it gives a status (**covered**, **weak** or **missing**), a short reason, and the supporting text from the policy. It also gives an overall coverage score so the reviewer can see where to focus.

## Who it's for
Auditors, and small and mid-sized companies (SMEs) preparing for ISO 27001 certification.

## Input and output
- **Input:** a company's security policy document (plain text)
- **Output:** a status for each control, the supporting evidence, and an overall coverage score

## Scope (v1)
- Covers a starting set of controls (see `data/controls/controls.json`)
- Text only, English only
- Only flags gaps. A human reviewer makes the final decision

## Not in scope (yet)
PDF parsing, all 93 controls, audio input, user login

## Tech stack
Python, FastAPI, React

## Status
- [ ] Day 1: setup, controls list, test policy, chunking