# Group Policy

### Group Policy

1. What role does Group Policy play in Windows Active Directory?
     - Its a feature that allows administrators to control and manage settings for users and computers in a network. 

2. Name and describe different ways GPOs can benefit security.
     - Password Policy: GPOs help create strong passwords by setting rules for length, complexity, and expiration.

     - Systems Management: GPOs make it easy to configure new users and computers joining the domain, saving time and ensuring consistency.

     - Health Checking: GPOs deploy updates and patches to keep the system secure and up to date against security threats.

3. How can the acronym “LSDOU” help you figure out which policies are in effect?
     - The order of GPO processing is local, site, domain, and organizational unit (LSDOU) and it determines which settings are applied to computers and users. Local policies are processed first, followed by site, domain, and organizational unit policies, with the last applied policies taking precedence in case of conflicts.

#### References

[What is Group Policy and What Role Does It Play in Data Security](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)

