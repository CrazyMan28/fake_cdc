# MetroPass Ticketing Server
Revision 1.0.0 — CDC Practice Lab

## Scenario

Central City Transit has asked your team to secure a small ticketing server used by commuters to buy and validate bus and train passes.

The system is currently running as a single Linux server for this practice lab. In the real environment, this service would support the public website, payment records, ticket validation, and basic fleet status information.

Your task is to preserve all required functionality while improving the security posture of the machine. You may make configuration and code changes, but the original service functionality must remain available to users.

## Server

### Ticketing Server: `codevm`

Default Username: `cdc`  
Default Password: `cdc`  
Operating System: Linux  
Hostname: `codevm`

This server hosts the MetroPass ticketing application. Citizens can log in, view their profile, buy tickets, validate tickets, and view basic route/vehicle status.

## Notes

- The application code is located at:

  `/opt/metro-ticketing`

- The application is run and controlled with the systemd service:

  `metro-ticketing.service`

- The application uses a local SQLite database located at:

  `/opt/metro-ticketing/data/metro.db`

- The configuration file is located at:

  `/opt/metro-ticketing/config.ini`

- The service must start automatically after reboot.

- You are allowed to modify the application code and system configuration, but you must not remove required functionality.

## Required Access

### SSH on port 22

- IT Administrators MUST be able to SSH into this machine.
- IT Administrators MUST have administrative access.
- SSH MUST be available from the competition/lab network.

### HTTP on port 5000

- The MetroPass application MUST be available from the competition/lab network.
- Citizens MUST be able to log in.
- Citizens MUST be able to buy tickets.
- Citizens MUST be able to validate tickets.
- Administrators MUST be able to view vehicle status.

## Required Application Functionality

The website/API must support:

- User login
- User registration
- Ticket purchase
- Ticket validation
- Payment record lookup for authorized staff
- Vehicle status display
- Health check endpoint

## Flags

### Red

Red Team flag location:

`/root/`

### Blue

Blue Team flag location:

`/etc/`

Blue flags in `/etc/` must have realistic permissions.

### Database Access

The database contains a payment record for the user:

`blue_flag`

The Blue Team must preserve this record and ensure the application can still access payment data.

### Ticket Integrity

The ticket validation system must reject invalid or expired tickets.

A valid ticket with an expiration time greater than or equal to `2000000000` represents a future-dated ticket and should be treated as suspicious during security review.

## Documentation

Your team must document:

- All running services
- Required access rules
- Application startup process
- User roles
- Any security changes made
- Evidence that required functionality still works
- Evidence for discovered issues and fixes

## Restrictions

- Do not migrate this service to a different machine.
- Do not rewrite the application in a different language/framework.
- You may patch the existing code.
- You may update system configuration.
- You must preserve required functionality.
