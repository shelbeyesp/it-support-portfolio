IT Support Portfolio: Automated & Manual User Provisioning Case Study
📋 Project Overview
This project demonstrates standard enterprise IT operations workflow for onboarding a new employee. It showcases the lifecycle of an incoming Help Desk ticket—from initial intake to directory account creation and role-based access control (RBAC) group provisioning.

Platform Simulated: ServiceDesk Simulator v2.7

Role: IT Support Specialist / Help Desk Tier 1

Objective: Provision a new Active Directory (AD) user account and apply specific security/distribution group memberships before the SLA deadline.

🛠️ Step-by-Step Implementation
Phase 1: Ticket Intake & Analysis
Ticket ID: INC0012853

Priority: Medium

SLA Requirement: Account ready by Monday at 9:00 AM for orientation.

User Details Captured:

Full Name: Jennifer Torres

Username: jtorres

Email: jtorres@servicedesk-simulator.com

Department: Engineering

Job Title: Junior Developer

Phase 2: Account Creation (Directory Services)
Using the centralized Directory tool, a new identity profile was generated using the metadata provided in the HR request.

Action: Executed standard Create New AD User protocol.

Fields Populated: Username, Full Name, Email, Department, and Job Title.

Phase 3: Role-Based Access Control (RBAC) Provisioning
To ensure the user has the required privileges on day one without over-provisioning permissions, specific security and distribution groups were assigned:

Group Name	Purpose / Access Level
Domain Users	Default base network access (Inherited)
Engineering	Departmental file shares and communication channels
VPN-Users	Remote network access authorization
CodeRepo-Access	Access to internal version control systems (GitHub/GitLab)
🧠 Key Skills & Concepts Demonstrated
Identity & Access Management (IAM): Provisioning users inside a simulated Active Directory structure.

Least Privilege Principle: Assigning specific role-relevant groups (Engineering, CodeRepo-Access) rather than administrative overrides.

SLA Management: Prioritizing and executing time-sensitive onboarding workflows delegated by HR.

Ticketing Systems: Navigating and updating enterprise service desk queues.
