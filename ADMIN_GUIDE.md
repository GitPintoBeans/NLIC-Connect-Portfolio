# NLIC Connect | System administrator guide (public overview)

## Operational responsibilities
Maintain the EC2 application host, private RDS database, Nginx web server, Spring Boot service, TLS certificate and role assignments. Restrict SSH to authorized operator IPs and keep MySQL accessible only through the application security group. The backend listens on loopback. Avoid publishing private credentials, database records, logs or prayer screenshots.

## Application administration
Use an authorized ADMIN account to review aggregate metrics and member directory. Change a member role or activation only when authorized; avoid self-demotion and maintain an active administrator. LEADER accounts handle events, volunteer opportunities/rosters, New Life Path review and confidential prayer requests. Use fictional QA records for testing.

## Maintenance and troubleshooting
Verify HTTPS and `/api/health` from a browser; health is not proof of every database-dependent workflow. Inspect `systemctl status nlic-connect nginx` and the service journal on the authorized host. Review resource use, database backup recovery points and renewal timer. Keep packages patched, repeat regression tests, and deploy only from a reviewed Git commit. Renew certificates automatically and verify actual renewal; never bypass TLS. Restore backups in an isolated environment before relying on recovery. If database authentication fails, verify credentials through protected channels without logging secrets. If a frontend regression occurs, restore the previous reviewed static build and verify health and role-based access.

## Release limitations
The current AWS public IP may change after stopping the instance. Use a stable address and domain for long-term hosting. Formal backup restore, load testing, accessibility and comprehensive browser verification remain pending. Detailed deployment instructions are provided with the private academic source package.
