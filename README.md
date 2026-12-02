
# FoodBridge 360
### Smart Surplus Food Rescue and Redistribution Management System

## Project Overview
FoodBridge 360 is a Salesforce-based food donation and redistribution management system. It connects food donors such as restaurants, hotels, supermarkets, and caterers with recipient organizations such as NGOs, orphanages, shelters, and community food banks.

The system helps manage surplus food donations, food requests, allocation approvals, volunteer assignments, and pickup and delivery tracking.

## Problem Statement
Large quantities of surplus food are wasted while many people and organizations struggle to access sufficient food. FoodBridge 360 provides a centralized platform to manage surplus food donations and coordinate their distribution to recipient organizations.

## Objectives
- Manage surplus food donation records.
- Maintain recipient organization details.
- Record and track food requests.
- Validate requested and allocated quantities.
- Manage donation allocation approvals.
- Assign volunteers for food collection and delivery.
- Generate and email pickup OTPs to assigned volunteers.
- Track pickup and delivery status.
- Monitor operations through reports and dashboards.

## Salesforce Technologies Used
- Salesforce Developer Edition
- Custom Objects and Fields
- Lookup and Master-Detail Relationships
- Formula Fields
- Roll-Up Summary Fields
- Validation Rules
- Record-Triggered Flows
- Scheduled-Triggered Flow
- Approval Process
- Apex Triggers and Classes
- Apex Test Classes
- SOQL and SOSL concepts
- Queueable Apex
- Interfaces and Polymorphism
- Permission Sets and Role Hierarchy
- Organization-Wide Defaults and Sharing Rules
- Custom Reports and Dashboards

## Custom Objects

| Object | Purpose |
|---|---|
| Food Donation | Stores surplus food donation details and availability. |
| Food Request | Records food requests submitted by recipient organizations. |
| Recipient Organization | Maintains NGO and recipient organization information. |
| Donation Allocation | Tracks quantities allocated from food donations. |
| Volunteer | Stores volunteer contact and availability details. |
| Pickup & Delivery | Tracks volunteer assignments, OTPs, pickup, and delivery status. |

## Key Features

### 1. Food Donation Management
- Create and manage food donation records.
- Store food category, quantity, pickup location, and safe-consumption deadline.
- Track donation status.
- Calculate allocated and remaining quantities using roll-up summary and formula fields.

### 2. Food Request Management
- Record food requests and link them to food donations and recipient organizations.
- Validate requested quantities.
- Update request status based on quantity availability.

### 3. Donation Allocation and Approval
- Create allocation records linked to food donations and food requests.
- Prevent allocations exceeding the remaining donation quantity.
- Submit allocations for approval.
- Update request and donation statuses after approval.

### 4. Volunteer Management
- Maintain volunteer details and availability.
- Assign volunteers to pickup and delivery activities.
- Update volunteer availability based on delivery status.

### 5. OTP-Based Pickup Notification
- Generate a pickup OTP through Apex.
- Send the OTP to the assigned volunteer through an email alert flow.
- Keep the OTP field hidden from the normal record page.

### 6. Pickup and Delivery Tracking
- Track pickup and delivery statuses.
- Record pickup and delivery dates and times.
- Maintain delivery remarks.

### 7. Automation
- Record-triggered flows for request validation and status updates.
- Automatic food donation status updates based on allocated quantity.
- Volunteer availability updates.
- Scheduled flow for food donation expiry status updates.
- Approval process for donation allocations.

### 8. Reports and Dashboard
- Food Donation Summary Report
- Food Request Summary Report
- Donation Allocation Summary Report
- Recipient Organization Summary Report
- Volunteer Availability Report
- Pickup & Delivery Tracking Report
- FoodBridge 360 Dashboard with operational summaries and charts.

## Apex Components

### Triggers
- FoodRequestTrigger
- DonationAllocationTrigger
- PickupDeliveryTrigger

### Handler and Supporting Classes
- FoodRequestHandler
- DonationAllocationHandler
- PickupDeliveryHandler
- PickupOTPHandler
- FoodAllocationService
- FoodAllocationServiceImpl
- FoodAllocationProcessor
- FoodBridgeQueryHelper
- PendingAllocationQueueable

### Test Classes
- FoodRequestHandlerTest
- DonationAllocationHandlerTest
- PickupDeliveryHandlerTest

## Security
- Role hierarchy for project roles.
- Permission sets for different user responsibilities.
- Organization-Wide Default access settings.
- Public groups and sharing rules for record access.
- Object and field-level permissions.

## Sample Workflow
1. A donor creates a Food Donation record.
2. A recipient organization submits a Food Request by creating a request record.
3. The system checks quantity availability.
4. A Donation Allocation record is created and submitted for approval.
5. After approval, the related Food Request and Food Donation statuses are updated.
6. A volunteer is assigned to the pickup and delivery.
7. An OTP is generated and emailed to the assigned volunteer.
8. Pickup and delivery statuses are updated.
9. Reports and dashboards provide operational visibility.

## Testing
Apex test classes are provided for the main request, allocation, and pickup/delivery handlers. Validation rules, approval processing, and automation flows are tested using Salesforce records and Flow Debug.

## Project Scope and Limitations
- Distance and estimated collection time are entered manually.
- Food availability depends on the information entered by donors.
- The safe-consumption deadline is user-provided and is not an automated food-safety certification.
- The project does not include live GPS tracking, AI-based matching, SMS notifications, or external API integrations.

## Future Enhancements
- GPS-based volunteer tracking.
- Automated donor-recipient matching.
- Mobile application for volunteers.
- SMS and WhatsApp notifications.
- Integration with external food donation platforms.

## Author
**Rajeswari Ankem**

## License
This project is intended for academic and learning purposes.
