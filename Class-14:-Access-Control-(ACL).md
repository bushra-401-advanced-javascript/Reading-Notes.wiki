# Access Control (ACL)

- Access Controls are the selective restriction of resources, and are implemented everywhere in computer systems
- Websites have limited access to pages based on the credentials of a user. APIs restrict access to internal and external developers differently
- Websites limit the access to pages based on the user privileges
- API's restrict access for internal and external developers differently
- In RESTful API's, it's important to limit access based on credentials, this is called Access Control

## User types and roles:

- Admin: 
  create categories, content, manage user accounts, and run reports
- editor:
  create, edit and delete existing content, but not see or manage user accounts  
- guest
  access (read) content   
- user (logged in users):
  access (read) content and apply a thumbs-up/down to content, but not change the actual content 

## Role-Based Access Control (RBAC):

- RBAC is an approach to restricting system access to authorized users

### Client Layer (Frontend):

- Initiate a login process

- Store login tokens as cookies

- Manage login state

### API Layer (Backend):

- Manage the login cycle with the front end.

- Maintain the user's database.

- Authenticate users (basic and bearer)

- Create, manage and apply role bassed access controls (RBAC)