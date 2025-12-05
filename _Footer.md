
**Authors:** **Crystal Rivas**, **Balemual Ymamu**, **Jandra D. Arias Tavarez**
**Overview**

The Business Workflow describes how local businesses interact with the Itiner-Ease platform.
This includes account creation, verification, reward program setup, location management, and engagement with travelers.

These workflows support the system features described in our prototype: business profiles, rewards programs, promotions, congestion tracking, and review management.

1. **Business Account Registration**

Goal: Allow a business owner to create an account and claim or register their business.

**Workflow Steps**
    1.    Business owner selects “Create Business Account.”
    2.    System displays registration form:
    •    Business name
    •    Owner name
    •    Email
    •    Phone number
    •    Proof of ownership (upload required)
    3.    User submits the form.
    4.    System validates inputs.
    5.    System creates a pending verification business profile.
    6.    Admin receives a notification to review documentation.
    7.    Once approved:
    •    Business account becomes Active
    •    Owner can now access dashboard features

2. **Business Verification Process**

**Goal:** Verify ownership to prevent false claims.

**Workflow Steps**
    1.    Admin opens verification queue.
    2.    Admin reviews uploaded documentation:
    •    Business license
    •    Utility bill
    •    Website link
    •    Storefront photo
    3.    Admin accepts or rejects the claim.
    4.    System sends automated email:
    •    Approved → access granted
    •    Rejected → request additional documents

3. **Business Profile Management**

**Goal:** Let businesses manage their public information.

Business Can Update:
    •    Name & description
    •    Operating hours
    •    Location (map pin)
    •    Categories (food, entertainment, lodging, etc.)
    •    Photos
    •    Reward participation level
    •    Events or seasonal offers

**Workflow**
    1.    Business navigates to Dashboard → Profile.
    2.    Updates any field.
    3.    System validates changes.
    4.    Updated data syncs to:
    •    Traveler search results
    •    Itinerary builder recommendations
    •    Local expert interface

4. **Rewards Program Setup**

**Goal:** Allow businesses to offer incentives to travelers.

Several Program Options:
    •    Bonus points for visiting
    •    Discounts
    •    Group package deals
    •    Double-points days
    •    Seasonal promotions

**Workflow Steps**
    1.    Business opens Rewards Panel.
    2.    Selects reward type:
    •    Percentage discount
    •    Flat discount
    •    Bonus reward points
    •    Special promotions
    3.    Sets rules:
    •    Valid dates
    •    Maximum uses
    •    Eligible traveler types
    4.    System displays confirmation and updates the rewards database.
    5.    Reward now appears for travelers in:
    •    Search filters (“Rewards eligible”)
    •    Itinerary customization
    •    Business profile page

5. **Business Analytics Workflow**

Goal: Allow businesses to see engagement and customer behavior.

Business Analytics Include:
    •    Traveler visits / impressions
    •    Engagement from reward programs
    •    Review sentiment trends
    •    Popular hours / days
    •    Nearby traveler preferences

**Workflow Steps**
    1.    Business opens Analytics Dashboard.
    2.    System pulls data from:
    •    Review database
    •    Reward usage logs
    •    Traveler interactions (clicks, favorites)
    3.    Charts and metrics render:
    •    Engagement trends
    •    Reward performance
    •    Visibility score
    4.    Business can adjust promotions based on insights.

6. **Business Review Interaction Workflow**

**Goal:** Let businesses monitor and respond to traveler reviews.

**Workflow Steps**
    1.    Traveler leaves a review (rating, comment, photos).
    2.    System stores and displays review on business profile.
    3.    Business receives a notification.
    4.    Business can:
    •    Reply publicly
    •    Flag inappropriate reviews
    5.    Admin reviews flags when needed.
    6.    Updated review data feeds:
    •    AI recommendation engine
    •    Popularity trends analytics

7. **Business–Traveler Engagement Workflow**

**Goal:** Facilitate interaction when travelers choose reward-participating businesses.

**Workflow**
    1.    Traveler adds business to itinerary.
    2.    If rewards apply, a banner appears (“Earn x points here”).
    3.    Traveler completes visit and checks in (manual or geolocation).
    4.    System automatically:
    •    Awards points
    •    Logs visit for analytics
    5.    Business sees updated engagement metrics.

8. **Business Dashboard Structure**

**Dashboard Includes:**
    •    Profile Management
    •    Rewards Program
    •    Reviews
    •    Analytics
    •    Messages / Notifications
    •    Verification Status
    •    Event Creation