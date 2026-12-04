# Lab 4 - System Context, Scope and Project Launch
## Project: UniRide

## 1. System Context Diagram - Text Description

Actors outside system:
- Student: Searches route, books ride, views fare, views driver
- Driver: Views bookings, confirms ride, updates status
- Admin: Verifies driver, approves route, views reports
- Parent: Views driver identity and ride status (read-only)

System in middle: UniRide System
- Manages Routes, Bookings, Fares, Drivers, Ride History

Outside systems / Not in system:
- No payment gateway in this version
- No GPS hardware

## 2. Context Diagram in PlantUML words
Student -> UniRide : Book Ride
Driver -> UniRide : Confirm Ride
Admin -> UniRide : Verify Driver
UniRide -> Parent : Show Driver Info

## 3. Scope Statement - In Scope
1. User registration - Student, Driver, Admin
2. Route creation and listing
3. Ride booking and cancellation
4. Fixed fare display before booking
5. Driver verification by Admin
6. Ride history

## Out of Scope
1. Online payment
2. Real-time GPS tracking
3. Inter-city travel
4. Chat between users

## 4. Project Proposal - Semester Project
Title: UniRide - University Ride Sharing System
Problem: Unreliable, expensive, unsafe student travel
Solution: A simple system where students book verified drivers on fixed routes at fixed fares.
Users: Students, Drivers, Admin, Parents
Deliverables: Problem Statement, Stakeholders, Context Diagram, Interviews, Needs, Requirements, Design, Prototype
Timeline: Lab 1-2 Setup + Vision, Lab 3-4 Stakeholders + Context, Lab 5-6 Interviews + Needs, Next Labs - Requirements + Design

## 5. Success Criteria
- Student can book a ride in under 2 minutes
- 100% rides show fixed fare before booking
- 100% drivers verified by Admin before first ride

Author: Zarak Afridi