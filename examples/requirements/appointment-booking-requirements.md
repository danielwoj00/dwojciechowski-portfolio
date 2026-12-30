# Appointment Booking System Requirements

## Purpose and Scope

This document defines business and functional requirements for patients or customers booking appointments with service providers at a salon, dental office, or clinic.

## Requirements

### REQ-001: Find an Appointment

The system shall allow a customer to select a service, provider, location, date, and available appointment time before submitting a booking.

### REQ-002: Location Search

When a customer searches using a postal code, the system shall show nearby locations that offer the selected service.

### REQ-003: Service Duration and Availability

Available appointment times shall account for the configured duration of the selected service and the provider's published availability.

### REQ-004: Cancellation Deadline

A customer may cancel an appointment without a cancellation fee if the cancellation is made at least 24 hours before the appointment start time. The system shall not accept cancellations made within 24 hours of the start time.

### REQ-005: Booking Confirmation

After a booking is accepted, the system shall assign a unique confirmation number and display the appointment date, start time, service, provider, and location on the confirmation screen. It shall also send these details to the email address provided for the booking.

### REQ-006: Temporary Slot Hold

After a customer selects an available time and proceeds to booking details, the system shall hold that appointment slot for five minutes. If the customer does not complete the booking during that period, the system shall release the slot.

### REQ-007: Booking Interface

The booking interface shall be intuitive and easy to navigate for customers with different levels of technical experience.

### REQ-008: Customer Contact Details

For a guest booking, the customer shall provide a first name, last name, email address, and phone number. The system shall require a syntactically valid email address and a phone number containing 7 to 15 digits.

### REQ-009: Appointment Reminders

The system shall send a reminder to the customer's email address shortly before the appointment.

### REQ-010: Daily Booking Limit

A customer account shall have no more than one active appointment on any calendar day.

### REQ-011: Rescheduling

When a customer selects a replacement date and time for an existing appointment, the system shall update the appointment to the selected date and time.

### REQ-012: Late Cancellation Fee

For appointments canceled less than 24 hours before the start time, the system shall charge a cancellation fee of $25 to the payment method on file. The system shall display the fee before the customer confirms the cancellation.

### REQ-013: Reminder Delivery

The reminder service shall deliver appointment reminders reliably so that customers have sufficient notice to attend.

### REQ-014: Cancellation Availability

Customers shall be able to cancel an appointment at any time before its scheduled start, and the system shall not charge a cancellation fee for cancellations made before the start time.

### REQ-015: Multiple Appointments

A customer may book more than one appointment on the same calendar day, provided the appointment times do not overlap.

### REQ-016: Time Zone Display

The system shall display appointment dates and times in the local time zone of the selected service location. Confirmation emails shall include the time zone abbreviation.
