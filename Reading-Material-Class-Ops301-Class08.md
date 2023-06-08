# RADIUS Authentication


### Computer Network - AAA

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
     - Authentication: An example is when you go to the bank to withdraw money from your account. The bank clerk would ask you for your identification, maybe ask for your date of birth or even phone number to verify that they can verify who you say you are. The same is with networking, the system verifies your credentials and the network administrator is the bank clerk who control what things you can access or not.

     - Authorization: An example would be when you go to the hospital, you can see doors that require a a smart card to be able to enter. This allows for them to be able to access restricted areas that patients or individuals who are not a part of the staff not be able to go to. In Networking, after the authentication, the network resources have enforced policies which gives the user access to certain things and restrictions on others depending on who you are client/customer/user/employee etc.

     - Accounting: Imaging going to laser tag or a ATV rides, while you are doing this event certain things can apply like a timeframe of the event, a guide may be required, and only certain things you can due based on the package selected. In Accounting, the network has monitorization just like a guide, and keeps track of how long you are in the network resource, what is to be accounted for and then to whom this report should be given too.

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
     - The administrator should use a local database of the device as a backup to implement AAA.

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
     - Network Access Server (NAS): Authenticate and authorize remote users who are attempting to access the network
     - Access Control Serve (ACS): Enforce security policies and control access to network devices, systems, and applications

          ![image](https://github.com/nsiramarco/Code-Fellows-Reading-301/assets/57773017/9b6bd090-24af-4bea-9e4e-7b56181c6987)


### RADIUS Concepts

1. What are the benefits of using RADIUS for authentication and authorization?
     - RADIUS provides centralized authentication, authorization, and accounting for remote users connecting to a network. It offers enhanced security, scalability, and interoperability, allowing for seamless management of user access and tracking of user activities across multiple network devices and services.

2. What is RADIUS and what does it stand for?
     - Remote Authentication Dial-In User Service (RADIUS) is a protocol that allows remote users to connect to a network by verifying their credentials with a central server also ensures secure access to the requested system or service.

3. Research: What encryption algorithms does RADIUS use?
     - MD5 and SHA-1 for integrity checking of messages exchanged between client and server
     - TLS for establishing secure communication channels and can employ encryption algorithms like DES, 3DES, and AES to encrypt sensitive data like user passwords


#### References

[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

[RADIUS Concepts](https://archive.is/27Y19)

[Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)

[Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)

[RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)

[Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)