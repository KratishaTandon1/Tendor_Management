## Tender Management System
A robust, full-stack web application designed to streamline the procurement process between organizations and vendors. This system automates tender floating, vendor bidding, and administrative selection, ensuring transparency and efficiency in service procurement.

## 🚀 Overview

The Tender Management System is built to handle the lifecycle of a tender—from creation by an administrator to the final assignment to a vendor. It features a dual-interface system (Admin & Vendor) with secure authentication and real-time status tracking.

## Key Features
## 🛡️ Administrative Portal
Vendor Management: Onboard and manage the empaneled list of trusted vendors.

Tender Lifecycle: Create, publish, and track various tenders (Construction, Maintenance, Software, etc.).

Bid Evaluation: View all incoming bids for a specific tender and select the most suitable candidate.

System Oversight: Full visibility into the notice board and tender statuses.

## 🤝 Vendor Portal
Marketplace View: Access all currently active tenders and their deadlines.

Bidding System: Submit professional bids against tenders (limited to one bid per tender to ensure fairness).

Status Tracking: Real-time feedback on bid status (Pending, Accepted, or Rejected).

Personal Dashboard: Comprehensive history of all previous bids and outcomes.

## 🛠️ Tech Stack
Frontend: HTML5, CSS3, JavaScript, Bootstrap (Responsive Design)

Backend: Java (JDK 8+), Servlets, JSP

Database: MySQL (Relational Schema)

Data Access: JDBC

Build Tool: Apache Maven

Server: Apache Tomcat v8.0+

## 📊 Database Schema
The system relies on a structured relational database to maintain data integrity. Key tables include:

vendor: Stores credentials and company profiles.

tender: Details regarding the project, type, budget, and location.

bidder: Links vendors to tenders with specific bid amounts and status.

tenderstatus: Final assignment tracking.

## ⚙️ Local Setup Instructions
Prerequisites
Eclipse IDE for Enterprise Java Developers

MySQL Server & Workbench

Apache Tomcat v8.0+

Step-by-Step Installation
Clone the Repository:

Bash
git clone https://github.com/YOUR_USERNAME/Tender-Management-System.git
Database Configuration:

Open your MySQL terminal.

Run the SQL scripts provided in the /database folder to initialize the schema and dummy data.

Update src/main/resources/dbdetails.properties with your local MySQL username and password.

Maven Build:

Right-click project > Run As > Maven Build.

Set Goal: clean install.

## Deployment:

Add the project to your Tomcat Server in Eclipse.

Update the server port to 8083 (or your preferred port) in the Server settings.

Run on Server.

Accessing the App
URL: http://localhost:8083/tendermanagement/

Admin Credentials: Admin / Admin



📈 Future Improvements
Payment Gateway: Integrating a security deposit system for bidders.

Encryption: Upgrading to BCrypt for password hashing.

Email Notifications: Automated alerts for vendors when new tenders are floated.
