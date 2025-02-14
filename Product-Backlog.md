# 📝 Product Backlog

## 📌 User Stories

### [STORY] US 01.01.01 - Implement Mood Event Creation UI
**Description:**  
As a participant, I want to add a mood event to my mood history, so I can track my emotional states over time.

**Tasks:**
- [ ] Develop UI for adding mood events
- [ ] Store mood event data in Firestore
- [ ] Implement color-coded mood icons

**Acceptance Criteria:**
- [ ] Users can add moods with emotional states
- [ ] Mood entries are stored and retrieved correctly
- [ ] The UI dynamically updates after mood submission

---

### [STORY] US 01.01.02 - Set Up Database for Moods
**Description:**  
As a developer, I want to set up a database for storing mood events associated with users.

**Tasks:**
- [ ] Configure Firestore database structure
- [ ] Implement user-mood relationship in the database
- [ ] Test database connection and retrieval

**Acceptance Criteria:**
- [ ] Moods are correctly stored and associated with users
- [ ] Database supports querying by user and timestamp

---

### [STORY] US 01.02.01 - Create Dropdown for Selecting Moods
**Description:**  
As a participant, I want to select a mood from predefined emotional states.

**Tasks:**
- [ ] Implement a dropdown menu with predefined moods
- [ ] Ensure selection updates correctly
- [ ] Validate input and prevent empty selections

**Acceptance Criteria:**
- [ ] Users can select a mood
- [ ] The selected mood is stored correctly in the database

---

### [STORY] US 01.03.01 - Assign Colors and Emojis to Moods
**Description:**  
As a participant, I want different moods to be visually distinguishable.

**Tasks:**
- [ ] Define color and emoji representation for each mood
- [ ] Apply color and emoji in all mood-related UI components

**Acceptance Criteria:**
- [ ] Each mood has a unique emoji and color representation

---

### [STORY] US 01.04.01 - Implement Mood Details Screen
**Description:**  
As a participant, I want to view the details of a mood entry.

**Tasks:**
- [ ] Create a detailed mood view screen
- [ ] Display all mood attributes (timestamp, emotion, reason, social situation, location if available)

**Acceptance Criteria:**
- [ ] Users can open and view detailed mood information

---

### [STORY] US 01.05.01 - Implement Edit Mood Functionality
**Description:**  
As a participant, I want to modify my previously entered mood event.

**Tasks:**
- [ ] Implement an edit button for mood entries
- [ ] Ensure edits update the database correctly
- [ ] Validate edited input

**Acceptance Criteria:**
- [ ] Users can modify mood details
- [ ] Changes persist in the database

---

### [STORY] US 01.06.01 - Implement Delete Mood Functionality
**Description:**  
As a participant, I want to delete mood events I no longer need.

**Tasks:**
- [ ] Implement a delete button
- [ ] Add a confirmation dialog before deletion
- [ ] Ensure deletion updates the database

**Acceptance Criteria:**
- [ ] Users can remove moods from their history
- [ ] Deleted moods are no longer visible

---

### [STORY] US 04.01.01 - Implement Mood History List UI
**Description:**  
As a participant, I want to view my mood history sorted by time.

**Tasks:**
- [ ] Create a list UI displaying mood history
- [ ] Sort moods in reverse chronological order

**Acceptance Criteria:**
- [ ] Users can see past mood entries sorted correctly

---

### [STORY] US 04.02.01 - Add Date Filter for Mood History
**Description:**  
As a participant, I want to filter my mood history by date.

**Tasks:**
- [ ] Implement a date selection filter
- [ ] Update the displayed history list based on filter criteria

**Acceptance Criteria:**
- [ ] Users can filter moods based on date range

---

### [STORY] US 04.03.01 - Implement Mood Filtering by Emotion
**Description:**  
As a participant, I want to filter my mood history by emotional state.

**Tasks:**
- [ ] Implement filtering logic
- [ ] Update UI to allow emotion-based filtering

**Acceptance Criteria:**
- [ ] Users can filter moods by selected emotional state

---

### [STORY] US 03.01.01 - Implement User Authentication
**Description:**  
As a user, I want to sign up and log in securely.

**Tasks:**
- [ ] Implement user registration
- [ ] Implement user login with authentication
- [ ] Store user credentials securely

**Acceptance Criteria:**
- [ ] Users can sign up and log in
- [ ] Credentials are validated securely

---

### [STORY] US 03.01.02 - Store User Data in the Database
**Description:**  
As a developer, I want to store user profiles in the database.

**Tasks:**
- [ ] Create Firestore collection for users
- [ ] Ensure user profile data is retrievable

**Acceptance Criteria:**
- [ ] Users have persistent profiles stored in the database

---

### [STORY] US 03.01.03 - Ensure Unique Usernames
**Description:**  
As a user, I want my username to be unique.

**Tasks:**
- [ ] Implement username uniqueness validation
- [ ] Prevent duplicate usernames in the database

**Acceptance Criteria:**
- [ ] Users cannot register with an existing username
