
# StitchStudio: MVP Scope

## 1. Purpose

This document defines the scope of the Minimum Viable Product (MVP) of StitchStudio.

The purpose of the MVP is to deliver a functional, reliable and accessible crafting workspace that addresses the fundamental needs of knitters and crocheters.

The initial release should provide meaningful value to users while establishing a sustainable technical foundation for future development.

The scope is based on the product vision and identified user needs documented in:

- [Product Vision](product-vision.md)
- [Target Audience and User Needs](user-research.md)

## 2. MVP Objectives

The primary objectives of the MVP are to:

- Provide a centralized workspace for knitting and crochet activities.
- Enable users to organize and manage crafting projects.
- Simplify pattern storage and retrieval.
- Support project progress tracking.
- Provide an overview of personal yarn inventory.
- Introduce accessible yarn information and comparison tools.
- Deliver a responsive and intuitive user experience.
- Establish a maintainable and extensible foundation for future releases.

## 3. Product Boundaries

The MVP will be delivered as a responsive web application accessible through modern web browsers.

The application will:

- Support knitting and crochet equally.
- Support users of all crafting experience levels.
- Target an international audience.
- Use English as the initial application language.
- Support desktop, tablet and mobile devices.
- Provide private user accounts and personal crafting workspaces.
- Provide all MVP functionality without payment.

Native mobile applications, paid subscriptions and public community functionality are outside the scope of the initial release.

## 4. Prioritization Method

Features are prioritized using the MoSCoW method:

- Must Have: Essential functionality required for the MVP release.
- Should Have: Important functionality that provides significant value but is not essential for release.
- Could Have: Optional functionality that may be included if resources allow.
- Won't Have: Functionality explicitly excluded from the MVP.

Priorities may be adjusted if technical constraints, user feedback or development resources require changes to the initial scope.

## 5. Must Have Features

### MVP01: User Authentication and Account Management

Users should be able to create and securely access a personal account.

Included functionality:

- User registration.
- User login and logout.
- Secure password storage.
- Password reset.
- Basic account settings.
- Access control for personal user data.

Related user needs: UN09, UN10.

### MVP02: Personal Dashboard

Users should have access to a centralized overview of their crafting activities.

Included functionality:

- Overview of ongoing projects.
- Recently accessed projects.
- Summary of project statuses.
- Quick access to projects, patterns and yarn inventory.
- Quick access to frequently used functionality.

Related user needs: UN02, UN03, UN04, UN09.

### MVP03: Project Management

Users should be able to create, organize and manage knitting and crochet projects.

Included functionality:

- Create, view, update and delete projects.
- Project name and description.
- Craft type: knitting or crochet.
- Project status.
- Project images.
- Personal notes.
- Needle or hook size.
- Associated yarn.
- Associated pattern.
- Project start and completion dates.

Supported project statuses:

- Planned.
- In Progress.
- On Hold.
- Completed.

Related user needs: UN02, UN03, UN09.

### MVP04: Personal Yarn Inventory

Users should be able to maintain a digital overview of their available yarn.

Included functionality:

- Add, view, update and delete yarn inventory entries.
- Register yarn manually.
- Record yarn brand and product name.
- Record color and color code.
- Record fiber composition.
- Record yarn weight category.
- Record available quantity.
- Record skein weight and length.
- Record dye lot information.
- Add personal notes.
- Search and filter inventory entries.
- Associate inventory entries with projects.

Manual registration must remain available regardless of yarn encyclopedia availability.

Related user needs: UN04, UN06, UN09.

### MVP05: Personal Pattern Library

Users should be able to organize their saved knitting and crochet patterns.

Included functionality:

- Upload PDF pattern files.
- Save external pattern links.
- Add, view, update and delete pattern entries.
- Record pattern title.
- Record designer or publisher.
- Record craft type.
- Record pattern category.
- Add personal notes.
- Search and filter saved patterns.
- Associate patterns with projects.

Uploaded patterns should remain private and accessible only to their authorized owner.

Related user needs: UN01, UN02, UN09.

### MVP06: Integrated PDF Pattern Reader

Users should be able to access uploaded PDF patterns directly within the application.

Included functionality:

- Display uploaded PDF documents.
- Navigate between pages.
- Zoom in and out.
- Save the current reading page for an associated project.
- Restore the saved reading page when returning to the project.

The reader should provide a practical experience across desktop, tablet and mobile devices.

Related user needs: UN01, UN03, UN09.

### MVP07: Row Counters

Users should be able to track crafting progress using project-specific counters.

Included functionality:

- Create multiple counters within a project.
- Assign custom names to counters.
- Increase counter values.
- Decrease counter values.
- Reset counter values.
- Delete counters.
- Automatically persist counter values.

Counters should retain their values when users leave or reopen a project.

Related user needs: UN03, UN09.

### MVP08: Responsive User Interface

The application should provide a consistent and accessible experience across supported devices.

Included functionality:

- Responsive layouts.
- Consistent navigation.
- Accessible form elements.
- Clear feedback for user actions.
- Loading, empty and error states.
- Keyboard navigation.
- Readable typography and appropriate color contrast.

Related user needs: UN09, UN10.

## 6. Should Have Features

### MVP09: Pattern Position Marker

Users should be able to visually mark their current position within a PDF pattern.

Included functionality:

- Display a movable visual marker within a PDF page.
- Adjust the marker position.
- Save the marker position for an associated project.
- Restore the marker when returning to the pattern.

The marker should not permanently modify the original PDF document.

Saved positions should remain consistent when changing zoom levels or screen sizes.

Related user needs: UN03.

### MVP10: Yarn Encyclopedia

Users should have access to a searchable collection of yarn products and their characteristics.

The initial encyclopedia will contain a limited selection of yarn products.

Included functionality:

- Browse available yarn products.
- Search by brand or product name.
- Filter by relevant yarn characteristics.
- View individual yarn product details.
- Add encyclopedia products to the personal yarn inventory.

Yarn product information may include:

- Brand.
- Product name.
- Fiber composition.
- Yarn weight category.
- Skein weight.
- Length per skein.
- Recommended needle size.
- Recommended hook size, where available.
- Gauge.
- Source information.

The encyclopedia should use a data structure that supports future expansion.

Yarn data must be obtained from sources that permit its intended use.

Related user needs: UN04, UN05, UN06.

### MVP11: Yarn Comparison

Users should be able to manually compare yarn products to identify potential alternatives.

Included functionality:

- Select yarn products for comparison.
- Display yarn characteristics side by side.
- Compare fiber composition.
- Compare yarn weight category.
- Compare gauge.
- Compare skein weight and length.
- Compare recommended needle and hook sizes.

The comparison tool should support informed decisions without guaranteeing that compared yarn products are interchangeable.

Automated substitution recommendations are outside the scope of this feature.

Related user needs: UN05.

## 7. Could Have Features

The following functionality may be included if development resources allow:

### MVP12: Extended Project Organization

- Custom project tags.
- Additional project filtering options.
- Sorting by creation date or last modification date.

### MVP13: Extended Pattern Organization

- Favorite patterns.
- Custom pattern tags.
- Additional sorting and filtering options.

### MVP14: Extended Yarn Inventory Organization

- Yarn storage location.
- Additional inventory sorting options.
- Filtering by available quantity.

These features should not delay the release of essential MVP functionality.

## 8. Out of Scope

The following features are explicitly excluded from the MVP:

### Advanced Yarn Functionality

- Automated yarn substitution recommendations.
- Automated recommendations based on personal yarn inventory.
- Barcode scanning.
- Advanced yarn consumption calculations.
- Large-scale automated yarn data collection.

### Pattern Discovery and Publishing

- External pattern search integrations.
- Public pattern discovery.
- Original pattern creation tools.
- Public pattern publishing.
- Pattern ratings and reviews.

### Community Functionality

- Public user profiles.
- Following other users.
- Comments and messaging.
- Public project sharing.
- Community feeds.

### Commercial Functionality

- Premium subscriptions.
- Payment processing.
- Pattern marketplace.
- Commercial pattern transactions.

### Advanced Platform Functionality

- Native mobile applications.
- Offline functionality.
- Installable Progressive Web Application functionality.
- Multiple application languages.
- Advanced project statistics.
- Automated pattern repetition tracking.

These features may be considered in future releases and documented in the product roadmap.

## 9. MVP Release Criteria

The MVP is considered ready for release when:

- All Must Have features have been implemented.
- Essential user workflows function correctly.
- Users can securely register and access their accounts.
- Users can create and manage crafting projects.
- Users can maintain a personal yarn inventory.
- Users can organize and access saved patterns.
- Users can read uploaded PDF patterns.
- Users can track progress using persistent row counters.
- Personal user data is protected against unauthorized access.
- The application is usable across desktop, tablet and mobile devices.
- Relevant functional and non-functional requirements have been met.
- Essential functionality has been tested.
- No known critical defects remain.
- The application has been deployed to an accessible production environment.
- Project documentation is available and up to date.

Should Have features should be implemented where feasible but must not prevent the release of a functional MVP.

## 10. Risks and Constraints

### 10.1 Development Resources

StitchStudio is initially developed as an individual project.

Development time and available resources may require adjustments to feature scope and implementation complexity.

### 10.2 Yarn Data Availability

Access to reliable and legally usable yarn product information may limit the initial size of the yarn encyclopedia.

The application must remain functional without a comprehensive yarn dataset.

### 10.3 PDF Handling

PDF rendering and persistent visual markers may introduce technical challenges related to document layouts, zoom levels and different screen sizes.

### 10.4 File Storage and Security

User-uploaded images and PDF documents require secure storage, access control, file validation and appropriate storage limitations.

### 10.5 Copyright and Intellectual Property

Uploaded patterns must remain private.

Future public pattern publishing and external data integrations will require additional consideration of copyright, licensing and intellectual property rights.

### 10.6 Internationalization

Although the initial application language is English, future support for additional languages and regional crafting terminology should be considered during development.

## 11. Scope Management

Changes to the MVP scope should be evaluated based on:

- User value.
- Technical complexity.
- Development effort.
- Dependencies.
- Security and privacy implications.
- Alignment with the product vision.

New functionality should be documented and prioritized before implementation.

Features that are not essential to the initial release should be considered for future development rather than expanding the MVP unnecessarily.

Detailed functional requirements, non-functional requirements and user stories will be documented separately.
