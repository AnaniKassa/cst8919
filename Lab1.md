# About me 
### Full name: Anani Thierry Kassa
### Student ID: 041140713


AWS Console Steps

### 1. Sign in to the AWS Management Console

### 2. Navigate to:

• IAM → Users / Roles
![alt text](1.PNG)
• IAM → Roles
![alt text](2.PNG)
• CloudTrail → Event history
![alt text](3.PNG)
• Security Hub (if enabled)
![alt text](4.PNG)

### 3. In CloudTrail:

• Filter by Event name = ConsoleLogin
![alt text](5.PNG)
• Identify:

• User / role

• Timestamp

• Source IP
![alt text](6.PNG)

### 4. Locate:

• One Create / Update / Delete action on any resource
![alt text](7.PNG)

### 5. AWS CLI

- Run IAM, 
![alt text](8.PNG)
- CloudTrail
![alt text](9.PNG)
- policy-related commands to generate audit activity.
![alt text](10.PNG)

### 6. Reflections

Visibility is a prerequisite for security enforcement because effective protection depends on understanding what exists and what is happening within a system. Without visibility into users, resources, and activities, it is impossible to detect misconfigurations, enforce policies, or respond to incidents in a timely manner. In cloud environments, visibility through logging and monitoring enables accountability, supports compliance, and forms the foundation for proactive security enforcement rather than reactive fixes.
