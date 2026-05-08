# Fitness Coaching Platform

A private Laravel-based fitness coaching and athlete management platform.

This repository is a **public project overview** created for portfolio and resume purposes.  
The source code of the main application is private, but this document describes the platform features, technical stack, architecture, and development scope.

---

## Project Summary

Fitness Coaching Platform is a full-featured web application designed to connect fitness coaches and athletes in a complete digital coaching environment.

The platform allows athletes to discover coaches, book sessions, request personalized training and nutrition programs, track body measurements, communicate in realtime, purchase public programs, and monitor their fitness progress.

Coaches can manage athletes, publish content, sell programs, analyze athlete progress, communicate through realtime chat, receive payments, and request wallet settlements.

---

## Tech Stack

- **Backend:** Laravel
- **Frontend:** TALL Stack
  - Tailwind CSS
  - Alpine.js
  - Laravel
  - Livewire
- **Admin Panel:** Filament
- **Realtime Communication:** Laravel Reverb
- **Architecture:** Service-based architecture
- **UI:** Livewire components
- **Database:** MySQL / PostgreSQL
- **Build Tool:** Vite
- **SEO:** SEO-friendly public pages and blog structure

---

## Main Features

### Exercise Archive

A structured archive of fitness and sports exercises from different disciplines.

Key features:

- Exercise library
- Exercise categorization
- Exercise details
- Ability to share exercises in chat as cards
- Usable in training programs

---

### Coach Directory

Athletes can explore and select coaches based on their profile, expertise, ratings, and available services.

Key features:

- Coach listing
- Coach discovery
- Coach profile pages
- Search-friendly structure
- Rating and review visibility

---

### Professional Coach Profiles

Each coach has a dedicated public profile page.

Coach profiles include:

- Personal and professional information
- Biography
- Specialties
- Services
- Public training programs
- Session booking access
- Custom training program request
- Custom nutrition program request
- Direct chat access
- Coach posts
- Ratings and reviews
- SEO-friendly structure

---

### Private Training Programs

Athletes can request personalized training plans from coaches.

Key features:

- Custom training program requests
- Athlete-specific training plans
- Coach-managed program delivery
- Program assignment to athletes
- Integration with exercises and progress tracking

---

### Public Training Programs

Coaches can create and sell public training programs.

Key features:

- Public program publishing
- Program sales
- Coach-specific program catalog
- Purchase workflow
- Wallet integration

---

### Session Booking

Athletes can book coaching sessions directly from coach profiles.

Key features:

- Session listing
- Booking access from coach profiles
- Athlete-to-coach booking flow
- Integration with financial workflows

---

### Body Measurement Tracking

Athletes can continuously record body measurements and track physical progress over time.

Key features:

- Body measurement registration
- Historical records
- Coach access to athlete progress
- Athlete progress dashboard
- 6-month progress charts
- Historical comparison charts

---

### Fitness and Health Indicators

The platform supports more than **15 fitness and body composition indicators**.

Examples include:

- Weight
- BMI
- Body fat percentage
- Waist size
- Chest size
- Arm size
- Hip size
- Thigh size
- BMR
- TDEE
- Lean body mass
- Fat mass
- Progress-related indicators
- Expandable custom indicators

Each indicator can be stored historically and used for progress analysis.

---

### Charts and Analytics

The platform provides visual analytics for both coaches and athletes.

Key features:

- 6-month progress charts
- Historical comparison charts
- Indicator comparison widgets
- Measurement trend analysis
- Athlete progress visualization
- Coach-side monitoring tools

---

### Realtime Chat

Realtime messaging is powered by **Laravel Reverb**.

Key features:

- Direct chat between athlete and coach
- Realtime message delivery
- Image sending
- Sending posts as chat cards
- Sending exercises as chat cards
- Sending sessions as chat cards
- Group chat between athletes
- Group discussions

---

### Coach Posts

Coaches can publish posts and interact with athletes.

Key features:

- Coach post creation
- Likes
- Comments
- Posts displayed on coach profiles
- Posts shareable in chat

---

### Ratings and Reviews

Athletes can rate and review coaches.

Key features:

- Coach rating system
- Review submission
- Reputation building
- Better coach discovery

---

### Support Ticket System

A support ticket system is included for handling user issues.

Key features:

- User support tickets
- Ticket status tracking
- Admin support management
- Communication between users and support team

---

### Custom Nutrition Programs

Athletes can request personalized nutrition plans from coaches.

Key features:

- Nutrition plan request
- Coach-side nutrition plan management
- Athlete access to assigned nutrition plans
- Integration with coaching workflow

---

### Wallet and Commission System

The platform includes a wallet system for coaches.

When an athlete pays for a coach service, the platform commission is calculated automatically.

Default commission model:

- **10% platform commission**
- **90% coach wallet credit**

Key features:

- Coach wallet balance
- Transaction tracking
- Commission calculation
- Settlement request by coach
- Admin settlement management

---

### Blog

The platform includes an SEO-friendly blog section.

Key features:

- Fitness and health articles
- SEO-friendly content
- Public blog pages
- Organic traffic growth support

---

### Admin Panel

The admin panel is built with **Filament**.

Admin capabilities include:

- User management
- Coach management
- Athlete management
- Exercise management
- Program management
- Blog management
- Ticket management
- Wallet and transaction management
- Settlement request management
- Ratings and reviews moderation

---

## Architecture

The application follows a service-based architecture to keep business logic clean and maintainable.

Main architectural concepts:

- Laravel backend
- TALL Stack frontend
- Livewire interactive components
- Filament admin resources
- Service classes for business logic
- Reverb-powered realtime communication
- SEO-friendly public pages
- Modular and expandable feature structure

