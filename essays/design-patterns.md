---
layout: essay
type: essay
title: "Design Patterns Reflection"
# All dates must be YYYY-MM-DD format!
date: 2026-12-04
published: true
labels:
  - Design Patterns
---

### What are design patterns?

In the world of software engineering, design patterns are reusable and proven blueprints or ideas that solve a commonly occuring problem in software design. A design pattern is not literal per se, but moreso an abstract template that describes how to structure classes and objects to solve an issue cleanly.

Imagine design patterns as architectural blueprints for building a house. Say you need people to move safely between two floors, first and second. The 'design pattern' in theory would be like the staircase blueprints. The architect (us software engineers) would adapt that blueprint to every specific house with this same issue. Different houses may have different looking staircases, but they would serve the same purpose of fixing the issue, that being getting people from the first floor onto the second. These design patterns are seen all over the place in real world applications, and are fundamental to the practice of software engineering.


### Design Patterns in Manoa Maintenance

In regards to my group's personal project, Manoa Maintenance, we used a number of design patterns that solved many inconvenient problems:

- `dbActions.ts` hides all prisma calls behind named functions, and UI components like `AddStuffForm.tsx` calls these functions so that the database can change without editing the UI.
- Page guards were implmenented, sending anyone who isn't logged in on certain pages to the sign-in page. adminProtectedPage adds a second check on top as well, sending non-admins to a seperate, non authorized direction. These page guards act like a row of checkpoints.

These problems aren't unique to our codebase. Almost every website project like ours runs into them, so it makes sense to rely on the common solutions developers have already tested. These design patterns allowed me and my team to solve these common problems seamlessly and conveniently, and allowed our team to move forward knowing that our solutions were concrete and will hold up in the future.

We would be wise to pick up from these architects.