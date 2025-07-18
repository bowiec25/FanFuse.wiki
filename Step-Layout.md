Welcome to the FanFuse wiki!

Here is the plan put together by Gemini.

Project Blueprint: The Unified Sports Fan App
This document outlines a strategic, phased approach to building your application. The goal is to start with a functional core (the MVP) and progressively add the complex features you've envisioned.
Phase 1: The Foundation & The First Feature (The MVP)
This is the most critical phase. The goal here is to set up your technical foundation and build one core feature completely. We'll start with the Forum, as it primarily relies on user-generated content and will teach you the fundamental skills needed for all other features without the immediate complexity of external data feeds.
Technology Stack:
Frontend (Website): React. This is a modern, powerful JavaScript library for building user interfaces. It's component-based, which makes managing a complex app easier. Crucially, learning React now will make it much easier to build the mobile app later using React Native.
Backend & Database: Google Firebase. This is a "Backend-as-a-Service" platform. For a beginner, this is a game-changer. It provides:
Firestore: A real-time database to store all your app's data (user posts, votes, events, etc.).
Authentication: An easy way to handle user sign-up and login.
Hosting: A simple way to deploy and host your live website.
Using Firebase means you don't have to build and manage your own server, which is a massive undertaking.
Styling: Tailwind CSS. A utility-first CSS framework that allows you to design beautiful, responsive websites directly within your HTML/JSX code, without writing separate CSS files.
Step-by-Step Plan for Phase 1:
Environment Setup:
Install Tools: You'll need Node.js (which includes npm, the package manager) and a code editor like VS Code (Cursor is great as it's a fork of VS Code).
Create Your React App: Use a tool called Vite to quickly set up a new React project. It's faster and more modern than the older create-react-app.
Install Tailwind CSS: Follow a guide to integrate Tailwind CSS into your React project. This involves creating a couple of configuration files.
Firebase Project Setup:
Go to the [Firebase Console](https://console.firebase.google.com/).
Create a new project (e.g., "ultimate-fan-app").
Within your project, set up three core services:
Firestore Database: Create a new database. Start in test mode for now, which allows open read/write access (we'll add security rules later).
Authentication: Enable the "Email/Password" sign-in method.
Web App Registration: Register a new "Web app" in the project settings. Firebase will give you a configuration object (a snippet of code with API keys). You'll copy this into your React app to connect it to Firebase.
Building Feature #3: The Reddit-Style Forum
User Authentication: Create "Login" and "Sign Up" pages in your React app. Use the Firebase Authentication library to connect these pages to your Firebase backend. This will allow users to create accounts and log in.
Data Modeling in Firestore: Think about how to store the forum data. In Firestore, you'll create "collections" (like folders) and "documents" (like files).
Create a posts collection.
Each document in posts will represent a single discussion topic and could have fields like: title, content, authorId, authorEmail, createdAt, voteCount.
Create a votes sub-collection inside each post document. Each document here could represent a single user's vote, like { userId: "...", voteType: "up" }.
Building the UI:
Create a component to display a list of all posts from the posts collection in Firestore.
Create a form that allows a logged-in user to create a new post, which adds a new document to the posts collection.
Add "upvote" and "downvote" buttons to each post. When a user clicks, it should update the voteCount on the post document and add a record to the votes sub-collection to prevent them from voting twice. This real-time voting is where Firestore shines.
Phase 2: Expanding Core Functionality
With the forum built, you now have the core skills for reading and writing to a database. Now we can build the other features using mock/manual data.
Building Feature #1: The Newsfeed
Data Model: Create a new collection in Firestore called articles. Each document can have fields like headline, body, source, imageUrl, publishedAt, category (e.g., "General News", "Business", "Viral").
Admin Panel (Simple Version): At first, you will be the only one creating news articles. You can add them directly into the Firebase console UI. Later, you can build a simple, password-protected "Admin" page on the website to add new articles.
UI: Create a new page in your app that fetches and displays all documents from the articles collection, styled to look like a professional newsfeed.
Building Feature #4: The Calendar
Data Model: Create a events collection in Firestore. Each document will be a sporting event with fields like eventName, sport, date, broadcasterInfo (text field), ticketingLink (URL).
UI: Build a calendar page. You can start with a simple list view, grouped by date. Users can click on an event to see a details page with the broadcaster and ticketing link. Again, you will manually populate this data in the Firebase console to start.
Phase 3: Advanced Features & Real Data Integration
This is where your app goes from a great prototype to the "ultimate" app you envision.
Building Feature #2: Athlete Pages
Data Model: Create an athletes collection. Each document has name, sport, team, profileImageUrl, etc.
The Challenge of Aggregation: This is the hardest part of your entire project. Aggregating social media and news automatically requires using APIs (Application Programming Interfaces).
What is an API? It's a service that lets your app request data from another platform (like X/Twitter, or a sports data provider).
The Reality: Most good, reliable APIs for sports data and social media are not free. They can be very expensive.
Starting Strategy: Start by manually creating a few athlete pages. You can have a field in their document for manualUpdates where you can paste links to recent interviews or social media posts. This proves the concept.
Long-Term Strategy: Research sports data APIs like Sportradar or The Odds API. Plan to integrate one of these in the future when the app is more mature. This would be a significant development step.
Deploying Your Website
Use Firebase Hosting. With a few simple commands in your terminal, you can deploy your React app to the web for anyone to see.
Phase 4: The Mobile App
Once your website is functional and has gained some traction, you can tackle the mobile app.
Leveraging Your Work:
Because you built the website in React, you can now use React Native to build the iOS and Android apps.
React Native allows you to write most of your app's logic once in JavaScript and share it across both platforms.
Crucially, your React Native mobile app will connect to the exact same Firebase backend as your website. All your data, users, and posts will be instantly available on the mobile app without any changes to the database.
This plan provides a realistic, step-by-step path from where you are now to the incredible app you've envisioned. The key is to start small, master the fundamentals with the Forum, and build outwards from there.