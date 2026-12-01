::: {align="center"}
# 🎓 AI Agent for Similar Course Recommendations

### 🤖 Personalized Learning • Intelligent Recommendations • Automated Course Discovery

![Project](https://img.shields.io/badge/Project-CDAC%20PGCP--AC-blue?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Agent-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)

**An intelligent course recommendation platform that helps learners
discover relevant and advanced courses based on their learning
history---and find alternatives when a course is full.**
:::

------------------------------------------------------------------------

## 📌 Overview

The **AI Agent for Similar Course Recommendations** is designed to
analyze participants' completed courses, monitor upcoming training
programmes, and recommend relevant similar or advanced courses.

The system aims to provide personalized learning suggestions
automatically. When a participant attempts to register for a fully
booked course, it can suggest suitable alternative courses with
available seats---helping learners continue their learning journey
without manually searching through the course catalogue.

------------------------------------------------------------------------

## ✨ Key Features

-   📚 **Learning History Analysis** --- Uses participants' completed
    courses as a basis for recommendations.
-   🎯 **Personalized Course Suggestions** --- Recommends similar or
    advanced courses relevant to a learner's background.
-   🗓️ **Upcoming Course Monitoring** --- Tracks upcoming training
    programmes and course information.
-   🤖 **AI-Agent-Based Recommendations** --- Automates the
    identification and generation of relevant course suggestions.
-   🚫 **Full-Course Detection** --- Identifies when a selected course
    has reached its maximum capacity.
-   🔄 **Alternative Course Recommendations** --- Suggests similar
    courses with available seats.
-   👤 **Participant-Friendly Experience** --- Makes course discovery
    and selection easier.

------------------------------------------------------------------------

## 🔍 How It Works

``` mermaid
flowchart TD
    A[Participant Learning History] --> B[Analyze Completed Courses]
    B --> C[AI Recommendation Agent]
    D[Upcoming Courses & Availability] --> C
    C --> E[Recommend Similar or Advanced Courses]
    E --> F{Selected Course Available?}
    F -->|Yes| G[Proceed with Registration]
    F -->|No - Full| H[Find Similar Available Courses]
    H --> I[Suggest Alternatives]
```

1.  The system records the participant's completed courses and learning
    history.
2.  It monitors the upcoming course catalogue and availability.
3.  The recommendation logic identifies similar or advanced learning
    options.
4.  Personalized recommendations are generated.
5.  If a selected course is full, suitable alternatives with available
    seats are suggested.

------------------------------------------------------------------------

## 🧩 Planned Modules

  -----------------------------------------------------------------------
  Module                              Description
  ----------------------------------- -----------------------------------
  👤 Participant Management           Manage participant profiles and
                                      learning history.

  📚 Course Catalogue                 Maintain course details, schedules,
                                      levels, prerequisites, and
                                      capacity.

  📈 Learning History                 Track completed courses for
                                      personalized suggestions.

  🧠 Recommendation Engine            Identify similar and advanced
                                      courses.

  🤖 AI Agent                         Monitor upcoming programmes and
                                      trigger recommendations.

  🪑 Course Availability              Track course capacity and
                                      availability.

  🔄 Alternative Suggestions          Recommend relevant courses when a
                                      selected course is full.

  📊 Dashboard                        Display courses, recommendations,
                                      and registration information.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🛠️ Proposed Technology Stack

> Technology choices are proposed and may be finalized during
> implementation.

  -----------------------------------------------------------------------
  Layer                               Proposed Technologies
  ----------------------------------- -----------------------------------
  Frontend                            React.js

  Backend                             Java, Spring Boot

  Database                            MySQL

  API                                 REST APIs

  Recommendation Logic                Course similarity, learning
                                      history, course level, and
                                      prerequisites

  AI Agent                            Automated monitoring and
                                      recommendation workflow
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🎯 Project Objectives

-   Make course discovery easier and more personalized.
-   Recommend learning opportunities based on completed courses.
-   Help participants identify suitable advanced courses.
-   Automate monitoring of upcoming programmes.
-   Provide alternatives when courses are fully booked.
-   Support a more continuous and guided learning journey.

------------------------------------------------------------------------

## 🚀 Expected Outcome

A web-based intelligent course recommendation application that can help
participants explore upcoming courses, receive personalized
recommendations, and discover suitable alternatives when their preferred
course is unavailable or fully booked.

------------------------------------------------------------------------

## 👥 Project Information

  Item            Details
  --------------- ---------------------------------------------
  Project Title   AI Agent for Similar Course Recommendations
  Qualification   PG Diploma
  Institution     CDAC Hyderabad
  Project Group   Group 12
  Mentor          Ms. G Mamatha

------------------------------------------------------------------------

::: {align="center"}
### 🌱 Learn smarter. Discover better. Keep growing.

**Built as a CDAC PGCP-AC Project**
:::
