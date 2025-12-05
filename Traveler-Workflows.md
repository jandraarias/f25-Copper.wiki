# Traveler Workflows

**Author:** Balemual Ymamu

## **Overview**
Traveler Workflows describe how users interact with the Itiner-Ease platform to explore destinations, create itineraries, manage their travel preferences, view recommendations, and collaborate with other travelers.  
These workflows support key prototype features such as the traveler dashboard, itinerary creation, preference profiles, group planning, and AI-driven recommendations.

## **1. Traveler Account Setup**

### **Goal**
Allow new travelers to create an account and begin using personalized features.

### **Workflow Steps**
1. User selects **“Create Account.”**
2. System displays registration form with:
   - First & last name  
   - Email  
   - Password  
   - Optional preference indicators  
3. User submits the form.
4. System validates required fields.
5. System creates a Traveler Profile.
6. User is redirected to the **Traveler Dashboard**.


## **2. Traveler Dashboard Navigation**

### **Goal**
Provide travelers with a central hub to access itineraries, recommendations, and profile settings.

### **Workflow Steps**
1. User logs in and is redirected to **Traveler Dashboard**.
2. Dashboard displays:
   - Saved or active itineraries  
   - Recommended destinations  
   - Trending activities based on profile  
   - Access to **Preference Profile**  
   - Access to **Itinerary Builder**
3. User selects the section they want to use:
   - **View Itinerary**
   - **Create New Itinerary**
   - **Edit Preferences**
   - **Search Locations**

## **3. Itinerary Creation Workflow**

### **Goal**
Allow travelers to build a personalized, day-by-day itinerary based on interests, preferences, and trip details.

### **Workflow Steps**
1. User selects **“Create New Itinerary.”**
2. System prompts user to enter:
   - Destination  
   - Trip dates  
   - Number of travelers  
   - Interests (food, culture, outdoors, shopping, etc.)  
3. User submits inputs.
4. System generates an initial itinerary using:
   - Traveler preferences  
   - AI-driven recommendations  
   - Local expert data (conceptual)  
5. Traveler views itinerary with:
   - Day-by-day suggestions  
   - Map-based locations  
   - Activity descriptions  
6. User edits itinerary by:
   - Removing activities  
   - Adding new activities  
   - Adjusting times  
   - Changing day structure  
7. System saves updates in real time.

## **4. Preference Profile Workflow**

### **Goal**
Allow travelers to define and update the preferences used to personalize recommendations.

### **Workflow Steps**
1. User opens **Preference Profile** from dashboard menu.
2. System displays fields for:
   - Activity preferences (e.g., hiking, restaurants, museums)  
   - Dietary restrictions  
   - Budget range  
   - Interests & disliked activities  
3. User adjusts preference settings.
4. System validates changes.
5. Updated preferences sync to:
   - AI Recommendation Engine  
   - Itinerary Builder  
   - Explorer Rewards suggestions  
   - Local Expert recommendations (conceptual)

## **5. Trip Collaboration Workflow**

### **Goal**
Allow travelers to collaborate with friends and family by sharing itineraries and planning together.

### **Workflow Steps**
1. User opens an itinerary and selects **“Share.”**
2. System generates share options (e.g., shareable link or invite list).
3. Another traveler opens the itinerary link.
4. System checks if collaborator:
   - Is logged in → opens itinerary  
   - Is not logged in → prompts login or account creation  
5. Collaborators can:
   - Comment on activities  
   - Suggest changes  
   - Add or remove items (depending on permissions)
6. System updates shared itinerary for all collaborators.

## **6. Recommendations & Discovery Workflow**

### **Goal**
Help travelers find new activities and destinations aligned with their interests.

### **Workflow Steps**
1. User opens **Explore** or **Recommendations** from the dashboard.
2. System analyzes:
   - User’s Preference Profile  
   - Learned tastes from past activity  
   - Destination popularity  
   - AI similarity clustering  
3. System displays:
   - Recommended activities  
   - Trending destinations  
   - Seasonal/local events  
4. User selects a recommendation.
5. System displays details and provides option to **Add to Itinerary**.


## **7. Viewing & Managing Saved Itineraries**

### **Goal**
Allow travelers to view, update, or duplicate their existing itineraries.

### **Workflow Steps**
1. User navigates to **Saved Itineraries** from dashboard.
2. System displays list of all itineraries with:
   - Destination  
   - Dates  
   - Status (active, draft, completed)
3. User selects an itinerary.
4. System loads the itinerary in view/edit mode.
5. User can:
   - Edit activities  
   - Change destination or dates  
   - Duplicate itinerary  
   - Delete itinerary (confirmation required)
6. System saves changes.

## **Summary**
Traveler Workflows enable users to:
- Create and manage itineraries  
- Personalize experiences through preference settings  
- Receive AI-driven recommendations  
- Collaborate with fellow travelers  
- Navigate their dashboard efficiently  

These workflows represent the end-user experience in the Itiner-Ease prototype and support the overall functionality of the system.