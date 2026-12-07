# NLIC Connect
### Church engagement and discipleship management system
**James Pinto | Grand Canyon University | CST-451 / CST-452 | December 2026**

[Live application](https://13.185.79.7/) · [User guide](USER_GUIDE.md) · [System administrator guide](ADMIN_GUIDE.md)

## Project overview
New Life in Christ Ministries needed a centralized way to connect visitors, members and leaders. NLIC Connect brings public church information, livestream access, events, prayer, volunteering and discipleship progress into a single responsive web application. Its New Life Path is a collaborative participation journey, not a measurement of spiritual worth. The release is a controlled capstone deployment; real member onboarding is not yet recommended.

![Public homepage](assets/home.png)

## Key functionality
| Audience | Capabilities |
|---|---|
| Visitor | Home, About, Watch Live, registration and login |
| Member | Personalized dashboard, event RSVPs and cancellations, public/private prayer requests, volunteer signup, four-step New Life Path |
| Leader | Member capabilities plus event and volunteer management, rosters, discipleship review and confidential prayer access |
| Administrator | Leadership capabilities plus aggregate reporting, member directory, role and activation management |

## Technical architecture
![Deployed architecture](assets/architecture.svg)
React JSX/Vite serves a responsive single-page application. Nginx serves compiled assets and proxies same-origin REST calls to a Java 17/Spring Boot backend bound to loopback. Spring Security enforces session-based authentication, CSRF protection and role authorization. Spring Data JPA connects to MySQL on Amazon RDS over certificate-verified TLS. Production credentials are external to the source and backend package. EC2 runs the application as a dedicated non-root systemd service. Resi provides external video delivery. Git branches isolate development and release fixes.

## Data design
```mermaid
erDiagram
 USERS ||--o{ USER_ROLES : assigned
 ROLES ||--o{ USER_ROLES : defines
 USERS ||--o{ EVENT_REGISTRATIONS : registers
 EVENTS ||--o{ EVENT_REGISTRATIONS : contains
 USERS ||--o{ PRAYER_REQUESTS : submits
 USERS ||--o{ NEW_LIFE_PATH_PROGRESS : tracks
 NEW_LIFE_PATH_STEPS ||--o{ NEW_LIFE_PATH_PROGRESS : defines
 USERS ||--o{ VOLUNTEER_SIGNUPS : signs_up
 VOLUNTEER_OPPORTUNITIES ||--o{ VOLUNTEER_SIGNUPS : contains
 MEDIA_RESOURCES { bigint media_id }
```
Conceptual relationship view: the schema contains 11 tables; media resources are shown independently here, and this illustration is not a substitute for the full physical DDL.

## Selected implementation code
From `SecurityConfig.java`: the public wall is available only to authenticated users; retrieval of all prayers requires leadership. UI visibility is not the authorization boundary.
```java
.requestMatchers(HttpMethod.GET,
        "/api/prayer-requests/public").authenticated()
.requestMatchers(HttpMethod.GET,
        "/api/prayer-requests",
        "/api/prayer-requests/**").hasAnyRole("ADMIN", "LEADER")
```
From `PrayerRequestService.java`: the public wall queries only active public records and converts them to a privacy-safe DTO.
```java
return prayerRequestRepository
    .findByPrivacyLevelAndStatusOrderByCreatedAtDesc("PUBLIC", "ACTIVE")
    .stream()
    .map(prayerRequest -> new PublicPrayerRequestResponse(
        prayerRequest.getPrayerRequestId(), prayerRequest.getTitle(),
        prayerRequest.getRequestText(), prayerRequest.getCreatedAt()))
    .toList();
```
New Life Path uses a pending-review state so self-reported completion does not count until leadership approves it. The four-step progress indicator supports participation rather than ranking faith.

## Development and verification
- CST-451: proposal, requirements, design, database model and initial implementation.
- CST-452: authentication and invalid-input testing, role management, event controls, leadership review, volunteer management, dashboards, public pages, deployment and acceptance testing.
- Local backend regression: 96 tests passed, no failures, errors or skips in the recorded run. Production packaging skipped tests and was not a second regression run.
- Frontend lint: zero warnings and errors after the prayer fix; production build succeeded. The December 6 npm audit reported zero known findings after dependency updates.
- AWS: verified HTTPS, HTTP redirect, private RDS connectivity with TLS 1.3, application health, desktop and phone access. The student reported successful cloud functional retesting after the confidential prayer correction.

## Challenges and design tradeoffs
An initial database connectivity timeout was resolved through a dedicated EC2/RDS security group pair. A later JDBC authentication failure was resolved by synchronizing the application credentials; certificate verification remained enabled. A dependency audit initially reported four high-severity findings; compatible package upgrades resolved the reported findings. Final acceptance exposed a UI defect: leadership could retrieve private prayer records from the secured API but the page requested only public records. A separate role-aware confidential section corrected the gap without exposing private requests to members.

## Access and running locally
Use the live public site above for visitor features. For a controlled member/leadership demonstration, watch the screencast (add the actual recording link below); do not use real prayer information in test accounts. For local development, obtain instructor-authorized source access, install Java 17, Node.js compatible with the Vite lockfile and MySQL, initialize `database/nlic_connect_schema.sql` then `database/nlic_connect_reference_data.sql` in an empty `nlic_connect` database, configure the local backend from `application-example.properties`, run `backend/mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`), then run `npm ci` and `npm run dev` in `frontend`. Set a public HTTPS Resi embed URL in `frontend/.env.local` if needed. Do not commit credentials. The API proxy routes development requests to localhost:8080.

## Limitations and future improvements
The IP-based TLS certificate is short-lived; renewal simulation passed but actual future renewal has not been observed. The EC2 public IP is not fixed. Backup restoration, formal performance/load and accessibility testing, exhaustive browser coverage and live Resi playback remain unverified. The current privacy model supports public and leadership-only private requests; a separate anonymous submission mode is not implemented. General event attendance tracking and a full content-management system are future improvements. Prioritize a stable domain, monitored backups and operational review before real member onboarding.

## Final demonstration
**Replace this sentence with your actual 5–10 minute recording link before submission.**
