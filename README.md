# FingerReader — Product Documentation

FingerReader is an on-demand, spoiler-controlled gameplay assistant built for the Overwolf platform.

The application allows players to request contextual help without leaving their game. When the player activates FingerReader, the application temporarily hides its overlay, captures the active game frame, analyzes the visual context using a multimodal AI model, and provides a progressive hint.

FingerReader is initially designed for Elden Ring, while the product and technical architecture are structured to support additional games in the future.

## Product Vision

To help players overcome moments of confusion or difficulty without forcing them to leave the game, search through walkthroughs, encounter unwanted spoilers, or surrender control of the gameplay experience.

## Core Value Proposition

FingerReader provides:

- On-demand contextual gameplay assistance
- Spoiler-controlled progressive hints
- In-game guidance without opening a browser
- A lightweight Overwolf overlay
- No automated gameplay or player-input control
- Transient screenshot processing with no gameplay-image retention

## MVP Scope

The MVP includes:

- Elden Ring support
- Single-click hint requests
- Game-frame screenshot capture
- Blink Protocol to prevent overlay self-capture
- Progressive hint levels
- Neutral guide response style
- Three free hints per day
- Overwolf account-based identity
- Freemium and subscription plans
- Error and product-analytics event collection
- No storage of screenshots or gameplay content

## Product Documentation

### 01. Product Discovery

Defines the user problem, target audience, jobs to be done, assumptions, hypotheses, value proposition, risks, research approach, and success criteria.

### 02. Product Requirements Document

Defines product scope, functional and non-functional requirements, user stories, acceptance criteria, API expectations, privacy requirements, analytics, and MVP release gates.

### 03. UX Strategy and User Flows

Defines the onboarding experience, core interaction flow, progressive-hint journey, error recovery, information architecture, accessibility considerations, and usability-testing plan.

### 04. UI Design Specification

Defines the visual system, overlay states, fingerprint-to-eye animation, typography, spacing, component behaviour, accessibility standards, and UI acceptance criteria.

### 05. Wireframes

Provides low-fidelity representations of onboarding, idle overlay, processing, hint results, progressive hints, quota states, errors, subscription prompts, and settings.

### 06. MVP State Matrix and Backlog

Includes:

- Frontend state matrix
- Error-state definitions
- MVP backlog
- Priorities
- Dependencies
- Release gates
- Success metrics

## Target Users

FingerReader is designed for:

- New players
- Returning players
- Casual players
- Experienced players who become stuck
- Players who want help without walkthrough spoilers
- Players who want to remain inside the game experience

## Progressive Hint Model

FingerReader uses three levels of assistance:

1. **Nudge**  
   A minimal, spoiler-controlled suggestion.

2. **Clearer Hint**  
   More specific guidance when the first hint is insufficient.

3. **Direct Answer**  
   An explicit answer requested deliberately by the player.

The player controls how much information is revealed.

## Privacy Principles

FingerReader is designed around the following principles:

- Screenshots are captured only after explicit user action.
- The overlay temporarily disappears before capture.
- Screenshots are processed transiently.
- Gameplay screenshots are not retained.
- Gameplay content is not used as stored user history.
- Only account information, operational errors, and anonymous product-analytics events are retained.
- AI provider keys are stored only on the backend.

## Business Model

FingerReader follows a freemium subscription model.

### Free Plan

- Three hints per day
- Access to the core progressive-hint experience

### Subscription Plan

- Higher or unrestricted hint allowance
- Priority AI processing
- Future game support
- Additional guide personas and advanced features

Final pricing and subscription limits remain subject to validation.

## Success Metrics

The MVP will measure:

- Successful hint completion rate
- Median time to first token
- Hint usefulness rating
- Reduction in external walkthrough searches
- Day-seven retention
- Repeat hint usage
- Free-to-paid conversion
- Error rate
- Progressive-hint continuation rate

## Current Status

The project has validated:

- Overwolf overlay loading
- Orb click and drag interaction
- Local backend connectivity
- Gemini API integration
- Streaming response delivery
- Error-state handling
- Outside-click collapse
- Repeat hint requests
- Real game-frame capture
- Blink Protocol for preventing overlay self-capture

The next development focus is progressive-hint context reuse, identity integration, daily allowance enforcement, and subscription entitlements.

## Repository Purpose

This repository contains product-management and UX documentation for FingerReader.

The source code is maintained separately.

## Version

Current documentation version: **MVP v1.0**
