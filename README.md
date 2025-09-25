# FlashCard App

A smart learning application using flashcards built with React + Vite, supporting offline functionality and learning progress tracking. The app provides an effective learning experience with a user-friendly interface and spaced repetition system (SRS).

## Key Features

### User Authentication
- **Login/Register**: Demo authentication system with full validation
- **Session Management**: Automatic login state persistence
- **Form Security**: Email and password validation with security requirements

### Flashcard Deck Management
- **Create New Decks**: Create decks with name, description and add multiple cards at once
- **Edit Decks**: Update deck information and manage individual cards
- **Delete Decks**: Remove unnecessary decks with confirmation
- **Categorization**: Organize cards by topic, subject, language

### Smart Learning and Review
- **Flip Card Mode**: View front → think → flip to check answer
- **Quiz Mode**: Test knowledge with 4-choice questions (A, B, C, D)
  - Automatically generate wrong choices from other cards in the deck
  - Display results instantly with visual colors
  - Animation effects for correct/incorrect answers
- **SRS System**: Spaced repetition automatically adjusted by difficulty
- **Learning Assessment**: Categorize cards by level (Learning/Known)
- **Progress Tracking**: Progress bar showing learning process in session

### Statistics and Tracking
- **Overview Dashboard**: Display total decks, cards learned, learning progress
- **Detailed Statistics**: Number of cards learned and mastered for each deck
- **Progress Charts**: Visual progress bars for each deck
- **Study Sessions**: Detailed statistics for each study session

### Storage and Sync
- **localStorage**: Safe local data storage
- **Auto Save**: Data saved immediately when changed
- **Data Recovery**: Automatic recovery when reopening the app

## Technologies Used

- **Frontend**: React 18 + Vite 
- **Styling**: Tailwind CSS 
- **Routing**: React Router DOM v6
- **Icons**: React Icons 
- **Storage**: localStorage API
- **Build Tool**: Vite 

## Application Interface

### Login Screen
![Login Screen](public/UI/login.jpg)
**Key Features:**
- Login form with full validation
- Show/hide password with eye icon
- Demo account available: `demo@flashcard.com`
- Clean interface with FlashCard logo
- Automatic redirect after successful login
- Link to register new account

### Dashboard - Home Page
![Dashboard](public/UI/dashboard.jpg)
**Key Features:**
- **Overview Statistics**: 4 cards displaying important metrics
  - Total decks
  - Total cards
  - Learning progress
  - Mastered
- **Sidebar navigation**: Navigation menu with main pages
- **Deck list**: Display decks with detailed information
  - Name: "Toeic Vocabulary"
  - Number of cards and creation time
  - Brief description
- **Action buttons**: "View Details" and "Study Now"

### Create New Deck
![Create New Deck](public/UI/createDeck.jpg)
**Key Features:**
- **Deck Information**: Form to enter name and description
- **Card Management**: Dynamic card addition interface
  - Front side (Question/Vocabulary)
  - Back side (Answer/Meaning)
  - Placeholder text guidance
- **Add Card Button**: Easily expand card list
- **Breadcrumb navigation**: Clear navigation

### Edit Deck
![Edit Deck](public/UI/editDeck.jpg)
**Key Features:**
- **Update Information**: Edit deck name and description
- **Advanced Card Management**:
  - Display card status with colored badges
  - "Saved" (green badge)
  - Direct content editing
  - Delete card icon (trash icon)
- **Add Card Button**: Expand deck
- **Auto-save**: Automatically save changes

### Deck Details
![Deck Details](public/UI/deckDetail.jpg)
**Key Features:**
- **Information Header**: Deck name and description
- **Detailed Statistics**:
  - Total cards:
  - Learned: with blue progress bar
  - Mastered: with green progress bar
- **Card List**:
  - Display each card with number
  - Status badges: "Learned", "Mastered"
  - Preview front and back content
  - Delete icon for each card
- **Action buttons**: "Add New Card" and "Start Learning"
- **Edit**: "Edit" button in top right corner

### Study Screen
![Study Screen](public/UI/flashcard.jpg)
![Study Screen](public/UI/quiz.jpg)
**Key Features:**
- **Progress tracking**: "Card 1/1" and 100% progress bar
- **Study modes**:
  - **"Flip Card"**: Traditional learning mode
  - **"Quiz"**: Quiz mode with 4 choices A, B, C, D
- **Flashcard interface**:
  - Display question content
  - "Click to flip" button with refresh icon
- **Quiz interface**:
  - Display question with 4 choices (A, B, C, D)
  - Color feedback: green (correct), red (incorrect)
  - Animation when answering
  - Auto advance after 1.5 seconds
- **Learning Assessment**:
  - "Learning" (red button) - needs review
  - "Known" (green button) - mastered
- **Session Statistics**: Display real-time data
  - Learned, Correct, Wrong, Accuracy (%)
- **Navigation**: Back and close (X) buttons

### Completion Screen
![Completion Screen](public/UI/complete.jpg)

## Installation and Setup

### System Requirements
- Node.js 16+ 
- npm or yarn

### Installation
```bash
# Clone repository
git clone <repository-url>
cd flash-card

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## User Guide

### 1. Register/Login
- Access the login page
- Create a new account or login

### 2. Create Your First Deck
- Click "Create New Deck" on Dashboard
- Enter deck name and description
- Add cards with front and back sides

### 3. Start Learning
- Select a deck from Dashboard
- Click "Start Learning"
- Choose learning mode:
  - **Flip Card**: View question → think → flip card → evaluate
  - **Quiz**: Choose answer from 4 options A, B, C, D

### 4. Using Quiz Mode
- Requirement: Deck needs at least 4 cards with different answers
- Click "Quiz" to switch mode
- Choose answer A, B, C, or D
- Get instant feedback (green = correct, red = incorrect)
- Auto advance to next question after 1.5 seconds

### 5. Track Progress
- View statistics on Dashboard
- Monitor learned/mastered cards
- Check accuracy in quiz mode





