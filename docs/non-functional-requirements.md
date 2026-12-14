
# StitchStudio: Non-Functional Requirements

## 1. Purpose

This document defines the non-functional requirements for the Minimum Viable Product (MVP) of StitchStudio.

The requirements describe the quality attributes, operational constraints and technical expectations of the application.

The purpose of these requirements is to ensure that StitchStudio provides a secure, reliable, accessible and maintainable crafting workspace.

The requirements are based on the following documents:

- [Product Vision](product-vision.md)
- [Target Audience and User Needs](user-research.md)
- [MVP Scope](mvp-scope.md)
- [Functional Requirements](functional-requirements.md)

## 2. Requirement Structure

Each non-functional requirement is assigned a unique identifier using the following format:

NFRXX.YY

- NFR identifies a non-functional requirement.
- XX identifies the requirement category.
- YY identifies an individual requirement within that category.

### 2.1 Requirement Priorities

- Must Have: Mandatory requirements for the MVP release.
- Should Have: Important quality requirements or targets that should be achieved where feasible.
- Could Have: Optional quality improvements that may be implemented if resources allow.

### 2.2 Requirement Categories

| Group | Category |
| --- | --- |
| NFR01 | Performance |
| NFR02 | Security |
| NFR03 | Privacy and Data Protection |
| NFR04 | Usability |
| NFR05 | Accessibility |
| NFR06 | Compatibility |
| NFR07 | Reliability and Data Integrity |
| NFR08 | Availability and Recovery |
| NFR09 | Maintainability |
| NFR10 | Scalability |
| NFR11 | Testability |
| NFR12 | Internationalization |
| NFR13 | Deployment and Monitoring |

## 3. Performance

The application should provide a responsive experience during normal crafting activities.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR01.01 | Standard application pages shall become usable within two seconds for at least 95% of measured page loads under defined normal operating conditions. | Must Have |
| NFR01.02 | Standard API read operations should complete within 500 milliseconds for at least 95% of requests under normal operating conditions. | Should Have |
| NFR01.03 | Standard API write operations should complete within one second for at least 95% of requests under normal operating conditions. | Should Have |
| NFR01.04 | Row counter interactions shall provide visible feedback within 100 milliseconds of user input under normal client operating conditions. | Must Have |
| NFR01.05 | The application shall provide visible progress or loading feedback during operations that cannot be completed immediately. | Must Have |
| NFR01.06 | Large collections of projects, patterns and yarn products should be retrieved incrementally or through pagination. | Should Have |
| NFR01.07 | Project images should be optimized for display to reduce unnecessary network usage. | Should Have |
| NFR01.08 | PDF rendering shall not prevent users from interacting with unrelated application controls. | Must Have |
| NFR01.09 | The PDF reader should render the first page within three seconds after the required document data has been retrieved under defined test conditions. | Should Have |
| NFR01.10 | Search and filtering operations should avoid unnecessary network requests and data retrieval. | Should Have |

### 3.1 Performance Measurement Conditions

Performance measurements shall be conducted using a documented and representative test environment.

The following conditions shall be recorded:

- Client device specifications.
- Browser and browser version.
- Network connection characteristics.
- Hosting environment.
- Database size and representative test data.
- Number of concurrent active users.
- Cache state.
- Test duration and number of measurements.

Standard application pages include the dashboard, project overview, project details, yarn inventory and pattern library.

Large file uploads, PDF downloads and initial PDF rendering shall be measured separately from standard page loads.

The initial capacity target is 50 concurrent active users performing representative application operations.

Detailed performance test scenarios shall be established during technical planning and quality assurance.

## 4. Security

The application shall protect user accounts, personal crafting data and uploaded files against unauthorized access and modification.

### 4.1 Authentication and Authorization

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR02.01 | User passwords shall be stored using a secure adaptive password hashing algorithm. | Must Have |
| NFR02.02 | Passwords shall never be stored or logged in plaintext. | Must Have |
| NFR02.03 | Authentication credentials shall be transmitted through encrypted connections in production. | Must Have |
| NFR02.04 | Protected application functionality shall require valid authentication. | Must Have |
| NFR02.05 | Authorization shall be enforced on the server for every protected resource and operation. | Must Have |
| NFR02.06 | Users shall not be able to access or modify resources belonging to other users. | Must Have |
| NFR02.07 | Authentication sessions or tokens shall have defined expiration and invalidation mechanisms. | Must Have |
| NFR02.08 | Password reset credentials shall be time limited and invalidated after successful use. | Must Have |
| NFR02.09 | Authentication and password reset endpoints shall implement protection against excessive requests. | Must Have |
| NFR02.10 | Authentication error messages shall avoid exposing sensitive account information. | Must Have |

### 4.2 Application Security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR02.11 | All production communication shall use HTTPS. | Must Have |
| NFR02.12 | User input shall be validated on the server before processing. | Must Have |
| NFR02.13 | Database operations shall be protected against SQL injection. | Must Have |
| NFR02.14 | User-generated content shall be handled in a manner that prevents cross-site scripting vulnerabilities. | Must Have |
| NFR02.15 | The application shall implement appropriate protection against cross-site request forgery where applicable to the authentication mechanism. | Must Have |
| NFR02.16 | Cross-origin requests shall be restricted to explicitly permitted origins where applicable. | Must Have |
| NFR02.17 | Sensitive configuration values shall be stored outside the source code repository. | Must Have |
| NFR02.18 | Production error responses shall not expose stack traces, credentials or sensitive implementation details. | Must Have |
| NFR02.19 | Project dependencies should be regularly checked for known security vulnerabilities. | Should Have |
| NFR02.20 | Security controls should be evaluated against relevant OWASP recommendations. | Should Have |
| NFR02.21 | Known exploitable critical and high-severity security vulnerabilities shall be resolved before public release. | Must Have |

### 4.3 File Upload Security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR02.22 | Uploaded PDF files shall not exceed 25 MB per file. | Must Have |
| NFR02.23 | Uploaded project images shall not exceed 10 MB per file. | Must Have |
| NFR02.24 | Uploaded files shall be validated against supported file types and file signatures where applicable. | Must Have |
| NFR02.25 | Uploaded files shall not be executable within the application hosting environment. | Must Have |
| NFR02.26 | Uploaded files shall be stored using identifiers that prevent unintended filename collisions and path manipulation. | Must Have |
| NFR02.27 | Private files shall not be publicly accessible without appropriate authorization. | Must Have |
| NFR02.28 | File access shall be restricted to authorized users. | Must Have |
| NFR02.29 | Uploaded files should be scanned for potentially malicious content. | Should Have |
| NFR02.30 | The application shall enforce storage limits to prevent excessive resource consumption. | Must Have |

Supported image formats, password policies, session lifetimes, rate limits and account storage quotas shall be established during technical planning.

## 5. Privacy and Data Protection

StitchStudio shall respect user privacy and support applicable data protection obligations.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR03.01 | The application shall collect only personal data necessary for defined application purposes. | Must Have |
| NFR03.02 | Personal crafting data shall be private by default. | Must Have |
| NFR03.03 | Personal data shall not be shared with other users without an explicitly supported sharing mechanism and appropriate user authorization. | Must Have |
| NFR03.04 | The application shall provide an accessible privacy policy before public release. | Must Have |
| NFR03.05 | Users shall be able to request access to their personal data. | Must Have |
| NFR03.06 | Users shall be able to request correction of inaccurate personal data. | Must Have |
| NFR03.07 | Users shall be able to request deletion of their account and associated personal data. | Must Have |
| NFR03.08 | Personal data shall be deleted or anonymized according to defined retention policies and applicable legal obligations. | Must Have |
| NFR03.09 | Application logs shall not contain passwords, authentication tokens or unnecessary personal information. | Must Have |
| NFR03.10 | Sensitive stored data and backups shall be protected using appropriate access controls and encryption where required. | Must Have |
| NFR03.11 | Data processing activities and third-party service providers shall be documented. | Must Have |
| NFR03.12 | The application shall obtain user consent for non-essential cookies or tracking technologies where legally required. | Must Have |
| NFR03.13 | Users should be able to export their personal crafting data in a commonly used machine-readable format. | Should Have |

Applicable privacy requirements, including GDPR obligations, shall be evaluated before public release.

Data retention periods, backup retention policies and account deletion procedures shall be documented during technical planning.

## 6. Usability

The application should be intuitive and suitable for users of different ages and crafting experience levels.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR04.01 | The application shall use consistent navigation across its primary sections. | Must Have |
| NFR04.02 | Similar actions and interface elements shall follow consistent interaction patterns. | Must Have |
| NFR04.03 | Common crafting terminology shall be used consistently throughout the application. | Must Have |
| NFR04.04 | Error messages shall explain the problem in understandable language and provide corrective guidance where possible. | Must Have |
| NFR04.05 | Successful user operations shall provide appropriate visual feedback. | Must Have |
| NFR04.06 | Permanent deletion actions shall clearly communicate their consequences before confirmation. | Must Have |
| NFR04.07 | Form validation errors shall preserve valid user input where possible. | Must Have |
| NFR04.08 | Frequently used actions shall be accessible without unnecessary navigation. | Must Have |
| NFR04.09 | The application shall support comfortable interaction on touch-enabled devices. | Must Have |
| NFR04.10 | Empty states shall provide guidance on how to begin using the corresponding feature. | Must Have |
| NFR04.11 | Users should be able to access frequently used crafting tools while working with a project. | Should Have |
| NFR04.12 | Representative user workflows should be evaluated through usability testing. | Should Have |
| NFR04.13 | The application could provide introductory guidance for new users. | Could Have |

Usability testing should include representative knitting and crochet workflows.

## 7. Accessibility

StitchStudio aims to achieve conformance with the Web Content Accessibility Guidelines (WCAG) 2.2 at Level AA.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR05.01 | The application should satisfy applicable WCAG 2.2 Level AA success criteria. | Should Have |
| NFR05.02 | All essential application functionality shall be accessible using a keyboard. | Must Have |
| NFR05.03 | Interactive elements shall provide visible keyboard focus indicators. | Must Have |
| NFR05.04 | Keyboard focus shall follow a logical navigation order. | Must Have |
| NFR05.05 | Meaningful application-provided images and icons shall have appropriate accessible text alternatives. | Must Have |
| NFR05.06 | Form fields shall have programmatically associated labels. | Must Have |
| NFR05.07 | Normal text shall have a contrast ratio of at least 4.5:1, except where WCAG exceptions apply. | Must Have |
| NFR05.08 | Large text shall have a contrast ratio of at least 3:1, except where WCAG exceptions apply. | Must Have |
| NFR05.09 | Information shall not be communicated through color alone. | Must Have |
| NFR05.10 | Application content shall remain usable when text is resized to 200%, subject to applicable WCAG exceptions. | Must Have |
| NFR05.11 | Application layouts shall support reflow at a width equivalent to 320 CSS pixels without loss of essential functionality, except where two-dimensional layouts are necessary. | Must Have |
| NFR05.12 | Semantic interface elements and appropriate accessibility attributes shall be used. | Must Have |
| NFR05.13 | Important status messages shall be available to assistive technologies without requiring unnecessary focus changes. | Must Have |
| NFR05.14 | Interactive targets shall satisfy applicable WCAG 2.2 Level AA minimum target size requirements. | Must Have |
| NFR05.15 | The application should respect user preferences for reduced motion. | Should Have |
| NFR05.16 | Accessibility should be evaluated using automated and manual testing. | Should Have |
| NFR05.17 | Essential user workflows should be evaluated using representative screen readers. | Should Have |

### 7.1 Accessibility Scope

The accessibility target applies to the application interface and functionality controlled by StitchStudio.

User-uploaded PDF documents may contain accessibility limitations outside the application's control.

The integrated PDF reader and its application-provided controls should remain accessible regardless of the accessibility characteristics of uploaded documents.

WCAG conformance shall not be claimed without appropriate evaluation.

## 8. Compatibility

The application shall support modern web browsers and different device types.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR06.01 | The application shall support Google Chrome. | Must Have |
| NFR06.02 | The application shall support Microsoft Edge. | Must Have |
| NFR06.03 | The application shall support Mozilla Firefox. | Must Have |
| NFR06.04 | The application shall support Apple Safari. | Must Have |
| NFR06.05 | The application shall support the latest and previous major stable versions of supported browsers at the time of release. | Must Have |
| NFR06.06 | The application shall support desktop, tablet and mobile screen sizes. | Must Have |
| NFR06.07 | The application shall support essential workflows using both pointer and touch input. | Must Have |
| NFR06.08 | The application shall not require browser extensions to access essential functionality. | Must Have |
| NFR06.09 | The application shall provide appropriate feedback when a required browser capability is unavailable. | Must Have |
| NFR06.10 | The application shall support PDF viewing across supported browsers. | Must Have |
| NFR06.11 | Essential workflows shall be verified on representative Android and iOS mobile browsers. | Must Have |

### 8.1 Representative Screen Sizes

The following viewport widths shall be included in responsive design verification:

| Device Category | Representative Width |
| --- | --- |
| Small Mobile | 320 px |
| Mobile | 375 px |
| Large Mobile | 430 px |
| Tablet | 768 px |
| Small Desktop | 1024 px |
| Desktop | 1440 px |

These values represent test viewports rather than mandatory implementation breakpoints.

## 9. Reliability and Data Integrity

The application shall preserve the accuracy and consistency of user data.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR07.01 | Successfully saved user data shall remain available after application restarts. | Must Have |
| NFR07.02 | Operations affecting multiple related data records shall preserve transactional consistency. | Must Have |
| NFR07.03 | Failed operations shall not leave related application data in an inconsistent state. | Must Have |
| NFR07.04 | Yarn inventory quantities shall remain accurate during concurrent consumption operations. | Must Have |
| NFR07.05 | Concurrent operations shall not cause yarn inventory quantities to become negative. | Must Have |
| NFR07.06 | Repeated submissions or network retries shall not unintentionally create duplicate yarn consumption records. | Must Have |
| NFR07.07 | Successfully saved row counter values shall persist across application sessions. | Must Have |
| NFR07.08 | Successfully saved PDF reading positions shall persist across application sessions. | Must Have |
| NFR07.09 | Relationships between stored resources shall maintain referential integrity. | Must Have |
| NFR07.10 | Resource deletion shall preserve unrelated user data. | Must Have |
| NFR07.11 | The application shall provide feedback when an operation cannot be completed due to connectivity or server errors. | Must Have |
| NFR07.12 | The application should preserve unsaved user input during recoverable operation failures. | Should Have |
| NFR07.13 | Failed file upload operations shall not leave incomplete files accessible to users. | Must Have |
| NFR07.14 | The application shall not report an operation as successfully saved before the required persistence operation has succeeded. | Must Have |
| NFR07.15 | Concurrent modifications to user data shall be handled in a manner that prevents silent data corruption. | Must Have |

## 10. Availability and Recovery

The application should remain available for normal use and support recovery following operational failures.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR08.01 | The production application should achieve a monthly availability target of at least 99%. | Should Have |
| NFR08.02 | Production database backups shall be created automatically at least once every 24 hours. | Must Have |
| NFR08.03 | User-uploaded files shall be included in an appropriate automated backup or recovery strategy. | Must Have |
| NFR08.04 | Backups shall be protected against unauthorized access. | Must Have |
| NFR08.05 | Backup retention policies shall be documented. | Must Have |
| NFR08.06 | Database and file recovery procedures shall be documented. | Must Have |
| NFR08.07 | The recovery process shall preserve consistency between restored database records and associated uploaded files. | Must Have |
| NFR08.08 | Backup restoration shall be successfully verified before public release. | Must Have |
| NFR08.09 | Backup failures shall be detectable through operational monitoring. | Must Have |
| NFR08.10 | The application should support recovery with a Recovery Point Objective of no more than 24 hours. | Should Have |
| NFR08.11 | The application should support recovery with a Recovery Time Objective of no more than eight hours. | Should Have |
| NFR08.12 | Planned maintenance should minimize disruption to active users. | Should Have |

### 10.1 Recovery Objectives

Recovery Point Objective (RPO) defines the maximum targeted amount of data loss measured in time.

Recovery Time Objective (RTO) defines the targeted maximum time required to restore application functionality following a recoverable failure.

The initial recovery objectives are:

| Metric | Target |
| --- | --- |
| Monthly Availability | 99% |
| Backup Frequency | Every 24 hours |
| Recovery Point Objective | 24 hours |
| Recovery Time Objective | 8 hours |

Availability shall be measured using documented monitoring intervals and availability criteria.

Recovery and availability targets shall be evaluated against the selected hosting environment and operational resources.

## 11. Maintainability

The application shall be structured to support future development, debugging and maintenance.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR09.01 | Frontend and backend responsibilities shall be clearly separated. | Must Have |
| NFR09.02 | Application components shall have clearly defined responsibilities. | Must Have |
| NFR09.03 | Source code shall follow documented naming conventions and coding standards. | Must Have |
| NFR09.04 | Business logic shall be separated from presentation and persistence responsibilities where appropriate. | Must Have |
| NFR09.05 | Reusable functionality should be implemented through appropriately shared components or services. | Should Have |
| NFR09.06 | Database schema changes shall be managed through version-controlled migrations. | Must Have |
| NFR09.07 | Public application interfaces shall be documented. | Must Have |
| NFR09.08 | Architectural decisions affecting the application structure shall be documented. | Must Have |
| NFR09.09 | Environment-specific configuration shall be separated from application source code. | Must Have |
| NFR09.10 | Project dependencies shall be managed using appropriate dependency management tools. | Must Have |
| NFR09.11 | Source code and documentation shall be maintained under version control. | Must Have |
| NFR09.12 | Changes to the main branch shall follow the established pull request workflow. | Must Have |
| NFR09.13 | Development setup instructions shall be documented and reproducible. | Must Have |
| NFR09.14 | Automated code formatting and static analysis should be used to maintain code consistency. | Should Have |
| NFR09.15 | Documentation shall be updated when relevant application behavior or architectural decisions change. | Must Have |

## 12. Scalability

The application should support an increasing number of users and growing amounts of crafting data without requiring unnecessary architectural redesign.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR10.01 | The initial production architecture shall support a workload of 50 concurrent active users under documented test conditions. | Must Have |
| NFR10.02 | The application shall maintain data integrity during concurrent user operations. | Must Have |
| NFR10.03 | The database structure shall support multiple projects, patterns and yarn inventory entries per user. | Must Have |
| NFR10.04 | Frequently executed database queries should be evaluated and optimized where necessary. | Should Have |
| NFR10.05 | Large data collections should be retrieved using bounded result sets. | Should Have |
| NFR10.06 | Uploaded file storage should support growth independently of application source code and deployment artifacts. | Should Have |
| NFR10.07 | The application architecture should support future increases in computing and storage resources. | Should Have |
| NFR10.08 | The yarn encyclopedia shall support the addition of new yarn products without requiring structural changes for individual products. | Must Have |
| NFR10.09 | Resource consumption should be monitored to identify potential scalability limitations. | Should Have |
| NFR10.10 | The application architecture should support the addition of future product features without unnecessary coupling between existing modules. | Should Have |

### 12.1 Initial Capacity Target

The initial capacity target represents 50 concurrent active users rather than the total number of registered accounts.

Load testing shall use representative operations, including:

- Authentication.
- Dashboard access.
- Project retrieval and modification.
- Yarn inventory retrieval and modification.
- Yarn consumption registration.
- Pattern library access.
- Row counter updates.

File uploads and PDF retrieval shall be evaluated through separate workload scenarios.

The target shall be validated before public release using the selected production architecture or a representative equivalent environment.

## 13. Testability

The application shall support systematic verification of functionality and quality requirements.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR11.01 | Business logic shall be structured to support automated testing. | Must Have |
| NFR11.02 | Critical business logic shall be covered by automated unit tests. | Must Have |
| NFR11.03 | Critical backend interactions shall be covered by integration tests. | Must Have |
| NFR11.04 | Essential user workflows shall be covered by automated end-to-end tests. | Must Have |
| NFR11.05 | Authentication and authorization controls shall be verified through automated security-related tests. | Must Have |
| NFR11.06 | Yarn consumption operations shall be tested for correctness and transactional consistency. | Must Have |
| NFR11.07 | File upload validation and access controls shall be tested. | Must Have |
| NFR11.08 | Automated tests shall use isolated test data and environments. | Must Have |
| NFR11.09 | Automated tests shall not modify production user data. | Must Have |
| NFR11.10 | Automated builds and relevant tests shall be executed through a continuous integration pipeline. | Must Have |
| NFR11.11 | Failed required tests shall prevent changes from being merged into the main branch once continuous integration is established. | Must Have |
| NFR11.12 | Backend line coverage should reach at least 80% of application source code included in the documented coverage scope. | Should Have |
| NFR11.13 | Code coverage reports should be generated automatically. | Should Have |
| NFR11.14 | Performance requirements shall be evaluated through documented performance tests. | Must Have |
| NFR11.15 | Accessibility requirements should be evaluated through automated and manual accessibility tests. | Should Have |
| NFR11.16 | Test cases should reference relevant requirement identifiers where practical. | Should Have |
| NFR11.17 | No known critical defects shall remain unresolved before public release. | Must Have |

### 13.1 Testing Strategy

The testing strategy shall include:

- Unit testing.
- Integration testing.
- End-to-end testing.
- Security-related testing.
- Performance testing.
- Accessibility testing.
- Manual exploratory testing.
- User acceptance testing where feasible.

### 13.2 Code Coverage

The initial backend code coverage target is 80% line coverage.

Code coverage shall be treated as a supplementary quality indicator rather than proof of application correctness.

Testing shall prioritize:

- Critical business rules.
- Security-sensitive functionality.
- Data integrity.
- Error handling.
- Boundary conditions.
- Representative user workflows.

Generated code and other justified exclusions may be excluded from coverage calculations.

Coverage exclusions shall be documented.

## 14. Internationalization

The initial application language shall be English.

The application should be designed to support additional languages and regional preferences in future releases.

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR12.01 | The initial application interface shall be available in English. | Must Have |
| NFR12.02 | User-provided text shall support Unicode characters. | Must Have |
| NFR12.03 | Application interface text should be structured to support future translation. | Should Have |
| NFR12.04 | Date and time information shall be stored and processed consistently. | Must Have |
| NFR12.05 | Date and time presentation should support future localization. | Should Have |
| NFR12.06 | Measurement units shall be clearly displayed alongside numerical values. | Must Have |
| NFR12.07 | The application shall use consistent measurement units for yarn inventory and consumption calculations. | Must Have |
| NFR12.08 | The application should support future conversion between metric and imperial measurement units. | Should Have |
| NFR12.09 | Yarn product information should support regional differences in crafting terminology and yarn classification. | Should Have |
| NFR12.10 | The application should avoid architectural assumptions that prevent future support for additional languages. | Should Have |

The initial release shall use grams as the common unit for yarn inventory and consumption.

Additional languages and user-selectable regional measurement preferences are outside the initial MVP scope.

## 15. Deployment and Monitoring

The application shall support reproducible deployment and appropriate operational monitoring.

### 15.1 Deployment

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR13.01 | The application shall provide separate development and production environments. | Must Have |
| NFR13.02 | Production configuration shall be managed separately from development configuration. | Must Have |
| NFR13.03 | Application builds shall be reproducible using documented dependencies and configuration. | Must Have |
| NFR13.04 | The application shall support automated build and test execution. | Must Have |
| NFR13.05 | Production deployment procedures shall be documented. | Must Have |
| NFR13.06 | Production deployments shall use identifiable application versions. | Must Have |
| NFR13.07 | Database migrations shall be applied through a controlled deployment process. | Must Have |
| NFR13.08 | A recovery or rollback procedure shall be documented for unsuccessful deployments. | Must Have |
| NFR13.09 | Production deployment should be automated through a continuous delivery pipeline. | Should Have |
| NFR13.10 | A separate staging environment could be provided for pre-release verification. | Could Have |

### 15.2 Logging and Monitoring

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR13.11 | The application shall provide structured logging for relevant backend operations and errors. | Must Have |
| NFR13.12 | Log entries shall contain timestamps and appropriate severity levels. | Must Have |
| NFR13.13 | Logs shall exclude sensitive credentials and unnecessary personal data. | Must Have |
| NFR13.14 | The application shall provide a mechanism for monitoring service health. | Must Have |
| NFR13.15 | Production availability shall be monitored. | Must Have |
| NFR13.16 | Critical application errors shall be detectable through operational monitoring. | Must Have |
| NFR13.17 | Resource usage should be monitored, including storage, memory and database utilization. | Should Have |
| NFR13.18 | Operational alerts should be generated for critical failures and resource limitations. | Should Have |
| NFR13.19 | Log retention policies shall be documented. | Must Have |
| NFR13.20 | Operational monitoring interfaces shall not expose sensitive application information to unauthorized users. | Must Have |

## 16. Quality Targets Summary

The following table summarizes the primary measurable quality targets for the MVP.

| Quality Attribute | Target | Priority |
| --- | --- | --- |
| Standard Page Load | Within 2 seconds at the 95th percentile | Must Have |
| Standard API Read Response | Within 500 ms at the 95th percentile | Should Have |
| Standard API Write Response | Within 1 second at the 95th percentile | Should Have |
| Row Counter Visual Feedback | Within 100 ms | Must Have |
| Initial PDF Page Rendering | Within 3 seconds after required data retrieval | Should Have |
| Maximum PDF File Size | 25 MB | Must Have |
| Maximum Project Image Size | 10 MB | Must Have |
| Accessibility | WCAG 2.2 Level AA target | Should Have |
| Concurrent Active Users | 50 | Must Have |
| Monthly Availability | 99% | Should Have |
| Backup Frequency | Every 24 hours | Must Have |
| Recovery Point Objective | 24 hours | Should Have |
| Recovery Time Objective | 8 hours | Should Have |
| Backend Line Coverage | 80% | Should Have |
| Supported Browsers | Chrome, Edge, Firefox and Safari | Must Have |
| Initial Application Language | English | Must Have |

## 17. Requirements Traceability

Non-functional requirements support multiple functional areas of the application.

| Category | Related Functional Requirement Groups |
| --- | --- |
| Performance | FR02, FR03, FR04, FR05, FR06, FR07, FR09, FR10, FR11 |
| Security | FR01, FR03, FR04, FR05, FR06 |
| Privacy and Data Protection | FR01, FR03, FR04, FR05 |
| Usability | FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR09, FR10, FR11 |
| Accessibility | FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR09, FR10, FR11 |
| Compatibility | All functional requirement groups |
| Reliability and Data Integrity | FR01, FR03, FR04, FR05, FR06, FR07, FR09 |
| Availability and Recovery | All functional requirement groups |
| Maintainability | All functional requirement groups |
| Scalability | All functional requirement groups |
| Testability | All functional requirement groups |
| Internationalization | FR03, FR04, FR05, FR08, FR10, FR11 |
| Deployment and Monitoring | All functional requirement groups |

The listed references identify the primary relationships between functional and non-functional requirements.

Cross-cutting quality requirements may also apply to additional functionality where relevant.

## 18. Requirement Verification

Non-functional requirements shall be evaluated using appropriate verification methods.

| Category | Verification Method |
| --- | --- |
| Performance | Performance and load testing |
| Security | Automated security-related tests, dependency scanning and manual review |
| Privacy and Data Protection | Data processing review and functional verification |
| Usability | Manual testing and usability evaluation |
| Accessibility | Automated accessibility testing and manual evaluation |
| Compatibility | Cross-browser and responsive testing |
| Reliability and Data Integrity | Integration, concurrency and failure scenario testing |
| Availability and Recovery | Monitoring and backup restoration testing |
| Maintainability | Code review, static analysis and architecture review |
| Scalability | Load testing and resource monitoring |
| Testability | Automated test execution and coverage reports |
| Internationalization | Interface and data format verification |
| Deployment and Monitoring | Deployment verification and operational testing |

All Must Have requirements shall be satisfied before the public MVP release.

Should Have requirements shall be evaluated and documented. Unmet quality targets shall be recorded together with their consequences and planned improvements.

Could Have requirements shall be verified if implemented.

## 19. Constraints and Assumptions

### 19.1 Development Resources

StitchStudio is initially developed as an individual project.

Quality requirements shall balance professional development practices with available development time and operational resources.

### 19.2 Hosting Environment

The production hosting environment has not yet been selected.

Performance, availability, scalability, storage and recovery targets shall be evaluated against the selected hosting architecture.

### 19.3 Operational Costs

File storage, automated backups, email services, monitoring and hosting may introduce recurring operational costs.

Storage quotas and infrastructure limits shall be established before public release.

### 19.4 External Services

External services may introduce dependencies affecting availability, performance, privacy and security.

Relevant external service limitations shall be documented during technical planning.

### 19.5 Accessibility Evaluation

WCAG 2.2 Level AA is an accessibility target.

Full conformance requires appropriate evaluation of all applicable success criteria and shall not be inferred solely from automated testing.

### 19.6 Legal and Privacy Considerations

Applicable legal requirements shall be evaluated before public release.

This document defines intended application requirements and does not constitute a completed legal compliance assessment.

## 20. Requirement Management

Non-functional requirements may be refined as additional information becomes available during design, technical planning, implementation and testing.

Changes shall be evaluated based on:

- User impact.
- Security and privacy implications.
- Technical feasibility.
- Development effort.
- Operational costs.
- Architectural consequences.
- Alignment with the product vision.

Requirement identifiers shall remain stable to preserve traceability.

Changes to measurable quality targets shall be documented and justified.

## 21. Related Documentation

- [Product Vision](product-vision.md)
- [Target Audience and User Needs](user-research.md)
- [MVP Scope](mvp-scope.md)
- [Functional Requirements](functional-requirements.md)

## 22. Reference Standards and Guidelines

- W3C Web Content Accessibility Guidelines (WCAG) 2.2:
  https://www.w3.org/TR/WCAG22/

- OWASP Application Security Verification Standard (ASVS):
  https://owasp.org/www-project-application-security-verification-standard/

- OWASP Top 10:
  https://owasp.org/www-project-top-ten/

- General Data Protection Regulation (GDPR):
  https://eur-lex.europa.eu/eli/reg/2016/679/oj
