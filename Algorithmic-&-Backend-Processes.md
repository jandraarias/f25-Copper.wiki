Authors: William Mbandi

# Overview

On the backend, Itiner-Ease is organized around an application layer + data layer with dedicated APIs for personalized itineraries, explorer rewards, and dynamic updates, backed by a database that stores profiles, preferences, and reviews.  ￼ The core “AI” behavior combines a location scoring algorithm (based on preference profile) with an OpenAI GPT-model to generate an itinerary.  ￼

## 1. Account Creation & Authentication (Backend)

###  Goal
Create accounts safely and ensure unique identity.

1. Process:
* On registration, the service verifies all required fields exist before creating the account.  ￼
* It enforces unique email addresses before creation.  ￼
* Login authenticates via the stored email/password credentials (standard auth flow).

2. Outputs:
* New user record + role association (Traveler / Local Expert / Business) persisted in DB.


## 2. Profile Handling & Preference Storage

### Goal
Store the personalization inputs that drive the recommender + itinerary builder.

1. Process:
* Users can update profile fields (name, preferences, contact details).  ￼

2. System records user preferences including:
* activity types
* dietary restrictions
* budget range
* accessibility needs  ￼

3. Outputs:
* Updated preference profile data used downstream by itinerary scoring and recommendation ranking.

## 3. Review Handling & Location Enrichment

### Goal
Build a feedback signal for ranking + provide location/context data.

1. Process:
* Store and associate each user review with its business/location.  ￼
* If a location has no description, generate a summary description.  ￼
* Calculate and display average rating based on all submitted reviews.  ￼

2. Outputs:
* Review corpus + average ratings (popularity metrics) feeding the itinerary scoring step.

## 4. Personalized Itinerary Generation (Core Algorithm)

### Goal
Generate a day-by-day itinerary aligned to the user (or group).

1. Inputs:
* User (or group) preferences, location, and budget.  ￼
* Preference profile selection (from itinerary creation).  ￼

2. Algorithmic steps
	1. Generate itinerary recommendations based on preferences, location, budget.  ￼
	2. Rank candidate activities using a scoring method derived from preferences + popularity metrics.  ￼
	3. Schedule activities within user-specified time constraints.  ￼
	4. Produce final itinerary using location scoring + OpenAI GPT-model (hybrid generation).  ￼

3. User operations supported:
* Manual add/remove/reschedule within the generated itinerary.  ￼
* Re-generate an itinerary (partial or full).  ￼

4. Outputs:
* Persisted itinerary days + cards (activity/eatery entries) with metadata.

## 5. Group Preferences → Joint Itinerary (Backend)

### Goal
Support “group profiles” by merging constraints.

1. Process:
* Collect individual preferences from all group members.  ￼
* Generate itinerary recommendations satisfying shared group constraints.  ￼
* Provide each group member access to the final shared itinerary.  ￼

2. Outputs:
* A shared itinerary object with access controls (multiple users attached).

## 6. Explorer Rewards (Creation, Filtering, Redemption Logging)

### Goal
Manage discounts/promos and track usage.

1. Creation (admin/business):
* Authorized businesses/admins create rewards.  ￼
* Each reward is associated with a specific business/place.  ￼
* Unique reward identifiers/codes are enforced for tracking/redemption.  ￼
* Start + expiration dates; system auto-marks expired rewards inactive; only active displayed.  ￼

2. Redemption:
* Log redemption activity including traveler, reward, and date.  ￼

## 7. AI Recommendation Signals (Similarity + Learned Tastes) + Dynamic Updates (Conceptual)

### Goal
Continuously improve recommendations and keep itineraries fresh.

1. Recommendation signals:
* Use similarity clustering (users w/ similar interests) to bootstrap recommendations.  ￼
* Improve over time via learned tastes, prioritizing what the user is likely to enjoy.  ￼

2. Dynamic updates:
* Monitor local conditions and notify users about concerns (reduce disruptions).  ￼
* Suggest optional itinerary switches when “hot spots” emerge (recent high ratings from similar-interest users).  ￼