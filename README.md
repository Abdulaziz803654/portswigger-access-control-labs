PortSwigger Web Security Academy – Access Control Labs

Overview

This repository contains my write-ups for three Access Control labs completed on PortSwigger Web Security Academy.

The purpose of these labs was to understand how access control vulnerabilities occur and how they can be identified and exploited using Burp Suite.

Labs Completed

1. User Role Controlled by Request Parameter

- Learned how changing a client-controlled role parameter can lead to unauthorized administrator access.
- Practiced intercepting and modifying HTTP requests and responses using Burp Suite.

2. User ID Controlled by Request Parameter with Unpredictable User IDs

- Learned how insecure direct object references can expose another user's account information.
- Practiced modifying user ID parameters and analyzing server responses.

3. URL-Based Access Control Can Be Circumvented

- Learned how URL-based access restrictions can be bypassed.
- Practiced using the "X-Original-URL" header in Burp Suite Repeater.

Tools Used

- Burp Suite
- Web Browser
- PortSwigger Web Security Academy

Key Learnings

- Understanding broken access control.
- Identifying authorization weaknesses.
- Intercepting and modifying HTTP requests.
- Using Burp Suite Proxy and Repeater.
- Understanding the importance of server-side authorization checks.

Evidence

Each lab includes a short write-up and a screenshot showing the lab activity and solution.

Disclaimer

All activities were performed in authorized PortSwigger Web Security Academy practice labs for educational purposes.
