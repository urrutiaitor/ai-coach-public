# AI Coach

![AI Coach logo](assets/logo.svg)

AI Coach is a private endurance coaching assistant that connects training data,
builds training plans, adapts workouts, and helps athletes stay consistent
through a conversational interface.

## What the project does

AI Coach is designed to support athletes and coaches across the full training
loop:

- connect fitness data providers
- read training history, wellness, and calendar context
- generate macro and micro training plans
- adapt workouts based on execution, fatigue, illness, or schedule changes
- sync planned workouts back to supported platforms
- support athlete feedback through Telegram

## Current product direction

The current platform is being built around:

- Telegram as the main user interface
- a canonical backend that stores provider-agnostic athlete data
- provider integrations such as Intervals.icu and Strava
- coaching services that generate plans, assess compliance, and replan

## Intended use

AI Coach is being developed primarily for endurance sports, with an initial
focus on running and cycling.

The long-term goal is to make planning, feedback, adaptation, and data syncing
feel simple and conversational without losing training quality.

## Privacy

This project may access training and wellness data only after an athlete
explicitly authorizes a provider connection.

Public privacy notes are available here:

- [Privacy Policy](docs/privacy-policy.md)

## Status

This is an early public information repository for the project. It is intended
to host:

- a public description of the project
- basic privacy information
- public assets such as the logo

## Contact

For questions related to integrations or access, contact the project owner
through GitHub.
