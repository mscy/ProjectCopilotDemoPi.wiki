# Project Background

## The Question

In early April 2026, a hardware engineer at Microsoft (Yan Cui) and his AI assistant (Chac 🐕) asked a simple question:

> **Can AI meaningfully participate in every stage of hardware product design?**

Not just writing firmware code — but selecting chips, planning GPIO assignments, reviewing schematics, catching design errors, analyzing power consumption, and generating production documentation.

## The Motivation

GitHub Copilot has transformed software development. But hardware engineering — PCB design, embedded systems, IoT products — is still largely a manual, expertise-heavy process. Engineers spend hours reading datasheets, cross-referencing pin assignments, and debugging schematic errors that only surface after expensive board fabrication.

We wanted to demonstrate that AI can be a **thinking partner** in this process. Not replacing the engineer's judgment, but amplifying their capabilities:

- **Faster research**: Compare 5 charging ICs in minutes, not hours
- **Error prevention**: Catch pin conflicts and accidental shorts before manufacturing
- **Documentation**: Generate complete hardware specs from schematic analysis
- **Knowledge bridging**: An engineer who knows ESP32-C6 can quickly learn ESP32-S3 with AI guidance

## The Audience

This project serves two audiences:

1. **Microsoft colleagues** who demonstrate GitHub Copilot to enterprise customers — this is a tangible, visual demo of AI-assisted engineering beyond pure software
2. **Hardware engineers and makers** who want to see what's possible when you bring AI into your design workflow

## The Approach

We decided to build a real, manufacturable product from scratch, documenting every conversation along the way. No pre-planned script. No cherry-picked examples. Just an engineer and an AI working through real design decisions, making mistakes, catching them, and learning together.

The result is CopilotDemoPi.
