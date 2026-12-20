### Identity and Access Management

[[#^9efe07|IAM]] provides identification, authentication, and authorization for users and computers. It includes directory services and repositories, access management tools, and auditing and reporting systems.
* [[#^25582b|Unique subject]]: every unique subject has an account, Ex. personnel, endpoints, servers, software, and roles
* [[#^2c8478|Roles]]: define what resources an asset can access based on its function. Usually Windows groups

The risks of IAM are user accounts, privileged accounts, and shared accounts, in that order.

### Multifactor Authentication

[[#^e90e87|MFA]] proves an identity using more than one of these factors:

| Factor | Examples |
| --- | --- |
| Something you know | Password |
| Something you have | Smart cards, RSA key fobs, RFID tags |
| Something you are | Fingerprints, retina scans, voice prints |
| Something you do | How you sign your name, draw a pattern, or say a catchphrase. Unreliable, so don't use it as a single factor |
| Somewhere you are | Geotagging or geofencing |

Combining a password with something you have is a form of 2FA.

### Password Attacks

Weak passwords: default passwords left unchanged, common phrases, dictionary words, and anything under 8 characters. Strong passwords use uppercase, lowercase, numbers, and special characters, with a minimum of 12 characters.

* [[#^a968a3|Dictionary attack]]: tries every word in a word list
* [[#^52a59e|Brute force attack]]: tries every possible combination. Longer, more complicated passwords fight this
* [[#^c04603|Hybrid attack]]: a combo of the two

### Security Principles

* [[#^68fb15|Least privilege]]: users get the lowest level of permissions needed to do their job

| Model | Who decides access |
| --- | --- |
| [[#^3598b9\|DAC]] | The owner of the resource |
| [[#^e94fc2\|MAC]] | The system, based on labels. Ex. the military |
| [[#^aaeade\|RBAC]] | The system, based on roles, Ex. departments |

### Glossary

Identity and Access Management (IAM): A security process that provides identification, authentication, and authorization mechanisms for users and computers. Includes directory services and repositories, access management tools, and auditing and reporting systems. ^9efe07

Unique Subject: Every unique subject is associated with an account. Can be personnel, endpoints, servers, software, or roles. ^25582b

Roles: Support the identities of various assets by defining the resources an asset has permission to access, based on the function the asset fulfills. Usually Windows groups. ^2c8478

Multifactor Authentication (MFA): Proves an identity using more than one method: something you know, have, are, do, or somewhere you are. ^e90e87

Dictionary Attack: Guesses a password by checking every word or phrase in a word list. ^a968a3

Brute Force Attack: Tries every possible combination until it guesses the password. Fight it with longer, more complicated passwords, with a minimum of 12 characters. ^52a59e

Hybrid Attack: A combination of a dictionary attack and a brute force attack. ^c04603

Least Privilege: A user should have the lowest level of permissions needed to complete their job. ^68fb15

Discretionary Access Control (DAC): Access is determined by the owner of the resource, giving granular control. The challenges are that every object has to have an owner, and each owner must set access rights appropriately. ^3598b9

Mandatory Access Control (MAC): The computer system decides who gets access to what objects. Users are assigned a label, and if the label matches the file, they can access it. They must also have a need to know: even with top secret clearance, you may not have a need to know. Used by the military. ^e94fc2

Role-Based Access Control (RBAC): Controlled by the system, but focuses on a set of permissions tied to a role instead of an individual's permissions. Ex. assigning access by department. ^aaeade

### Related Notes

* [[Authentication Methods]]
* [[Security Fundamentals]]
* [[Zero Trust Architecture]]
