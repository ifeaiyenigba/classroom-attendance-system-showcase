# Classroom Attendance System — Showcase

A local Windows classroom attendance system, built for Nigerian schools, that turns biometric scans into a clear daily register.

> **Showcase only.** This public repository describes the product's features. It contains no source code, no downloadable archive, no secrets, and no real student data.

## At a glance

- **Status:** In development since December 2026 (ongoing)
- **Role:** Builder
- **Platform:** Local Windows deployment
- **Built for:** Nigerian classes and arms

## Features

- **Read-only biometric pull** — attendance scans are pulled from biometric devices without modifying device records.
- **Classes and arms** — organized around Nigerian class and arm structures.
- **Buildings, floors, and devices** — devices are mapped to the building and floor where they are installed.
- **Daily register** — each student is marked **present**, **late**, or **absent** for the day.
- **Unknown scan mapping** — scans that do not match a known student are surfaced so they can be mapped instead of being lost.

## How it is used

- **Teacher / principal client** — the client side used by teachers and the principal to view attendance.
- **Admin server** — the admin side that manages the system locally.

## Privacy

This showcase contains feature descriptions only. No real student data, credentials, or source code are published here.

## Screenshots


### Dashboard

![Dashboard](dashboard.png)

### Register

![Register](register.png)

### Device

![Device](device.png)
