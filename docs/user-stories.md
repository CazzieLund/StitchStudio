
# StitchStudio: User Stories

## 1. Purpose

This document defines the user stories for the Minimum Viable Product (MVP) of StitchStudio.

The user stories describe application functionality from the user's perspective and establish acceptance criteria for implementation and verification.

The document is based on:

- [Product Vision](product-vision.md)
- [Target Audience and User Needs](user-research.md)
- [MVP Scope](mvp-scope.md)
- [Functional Requirements](functional-requirements.md)
- [Non-Functional Requirements](non-functional-requirements.md)

## 2. User Story Structure

Each user story follows the following format:

As a [type of user],
I want [functionality],
so that [benefit].

Each user story contains:

- Unique identifier.
- Descriptive title.
- User story statement.
- Priority.
- Related user needs.
- Related MVP feature.
- Related functional requirement group.
- Acceptance criteria.

### 2.1 Identification

User stories are identified using the following format:

USXX.YY

- US identifies a user story.
- XX identifies the associated epic.
- YY identifies an individual user story within the epic.

### 2.2 Priorities

- Must Have: Essential functionality required for the MVP.
- Should Have: Important functionality that should be included where feasible.
- Could Have: Optional functionality dependent on available resources.

### 2.3 User Roles

| Role | Description |
| --- | --- |
| Visitor | An individual who has not authenticated. |
| Registered User | An individual with a StitchStudio account. |
| Crafter | An authenticated user managing knitting or crochet activities. |

The term crafter includes both knitting and crochet users, regardless of experience level.

## 3. Epic Overview

| ID | Epic | MVP Reference | Priority |
| --- | --- | --- | --- |
| EP01 | Authentication and Account Management | MVP01 | Must Have |
| EP02 | Personal Dashboard | MVP02 | Must Have |
| EP03 | Project Management | MVP03 | Must Have |
| EP04 | Personal Yarn Inventory | MVP04 | Must Have |
| EP05 | Personal Pattern Library | MVP05 | Must Have |
| EP06 | Integrated PDF Pattern Reader | MVP06 | Must Have |
| EP07 | Row Counters | MVP07 | Must Have |
| EP08 | Responsive User Interface | MVP08 | Must Have |
| EP09 | Pattern Position Marker | MVP09 | Should Have |
| EP10 | Yarn Encyclopedia | MVP10 | Should Have |
| EP11 | Yarn Comparison | MVP11 | Should Have |
| EP12 | Extended Project Organization | MVP12 | Could Have |
| EP13 | Extended Pattern Organization | MVP13 | Could Have |
| EP14 | Extended Yarn Inventory Organization | MVP14 | Could Have |

## 4. EP01: Authentication and Account Management

### US01.01: Create an Account

As a visitor, I want to create a personal account, so that I can securely store and manage my crafting information.

**Priority:** Must Have

**References:** UN09, MVP01, FR01

**Acceptance Criteria**

- The visitor can register using an email address and password.
- Required registration fields are validated.
- Invalid email addresses are rejected.
- Passwords must satisfy the defined password policy.
- Duplicate accounts cannot be created using the same email address.
- Successful registration provides appropriate feedback.
- Passwords are stored securely.

### US01.02: Sign In and Sign Out

As a registered user, I want to sign in and out of my account, so that I can securely access my personal workspace.

**Priority:** Must Have

**References:** UN09, MVP01, FR01

**Acceptance Criteria**

- The user can sign in using valid credentials.
- Invalid credentials are rejected.
- Successful authentication grants access to the personal workspace.
- The user can sign out.
- Protected functionality requires valid authentication.
- Signing out prevents continued access through the invalidated authentication session.

### US01.03: Reset Password

As a registered user, I want to reset my password, so that I can regain access if I forget my credentials.

**Priority:** Must Have

**References:** UN09, MVP01, FR01

**Acceptance Criteria**

- The user can request a password reset.
- The reset process does not disclose whether an account exists.
- Password reset credentials expire after a defined period.
- Reset credentials cannot be reused after successful completion.
- The new password satisfies the defined password policy.
- The user can authenticate using the updated password.

### US01.04: Manage Account Settings

As a registered user, I want to manage my account settings, so that I can maintain control over my personal account.

**Priority:** Must Have

**References:** UN09, MVP01, FR01

**Acceptance Criteria**

- The user can access their account settings.
- The user can update supported account information.
- Updated information is validated.
- Successful changes persist between sessions.
- Invalid changes provide appropriate feedback.

### US01.05: Protect Personal Crafting Data

As a registered user, I want my crafting information to remain private, so that other users cannot access my personal projects, patterns or yarn inventory.

**Priority:** Must Have

**References:** UN01, UN02, UN04, UN09, MVP01, FR01

**Acceptance Criteria**

- Users can access only resources they are authorized to access.
- Unauthorized resource requests are rejected by the backend.
- Uploaded personal files are protected against unauthorized access.
- Authentication and authorization are enforced independently of the user interface.
- Personal crafting information is private by default.

## 5. EP02: Personal Dashboard

### US02.01: View Ongoing Projects

As a crafter, I want to view my ongoing projects from the dashboard, so that I can quickly continue my crafting activities.

**Priority:** Must Have

**References:** UN02, UN03, MVP02, FR02

**Acceptance Criteria**

- The dashboard displays ongoing projects belonging to the authenticated user.
- Projects display relevant identifying information.
- The user can navigate directly to a displayed project.
- An appropriate empty state is displayed when no ongoing projects exist.

### US02.02: View Project Overview

As a crafter, I want to see a summary of my projects and their statuses, so that I can understand my current crafting activities.

**Priority:** Must Have

**References:** UN02, MVP02, FR02

**Acceptance Criteria**

- The dashboard displays a summary of projects by status.
- Recently accessed or updated projects are available according to the defined dashboard behavior.
- Project information reflects successfully saved changes.
- Only projects belonging to the authenticated user are included.

### US02.03: Access Crafting Tools

As a crafter, I want quick access to my main crafting tools, so that I can navigate my workspace efficiently.

**Priority:** Must Have

**References:** UN01, UN02, UN04, UN10, MVP02, FR02

**Acceptance Criteria**

- The dashboard provides access to project management.
- The dashboard provides access to the yarn inventory.
- The dashboard provides access to the pattern library.
- Available navigation options are clearly identifiable.
- Navigation remains usable across supported device sizes.

## 6. EP03: Project Management

### US03.01: Create a Crafting Project

As a crafter, I want to create a project, so that I can organize the information associated with a knitting or crochet activity.

**Priority:** Must Have

**References:** UN02, MVP03, FR03

**Acceptance Criteria**

- The user can create a project with a name.
- The user can specify knitting or crochet as the craft type.
- The user can provide a description and project status.
- Required information is validated.
- Successfully created projects appear in the project overview.
- The project belongs to the authenticated user.

### US03.02: Browse and View Projects

As a crafter, I want to browse my projects and view their details, so that I can find information about my crafting activities.

**Priority:** Must Have

**References:** UN02, UN03, MVP03, FR03

**Acceptance Criteria**

- The user can view their personal project collection.
- The user can open an individual project.
- Project details display saved project information.
- Projects can be filtered by status and craft type.
- Appropriate empty states are displayed when no matching projects exist.

### US03.03: Update Project Information

As a crafter, I want to update my project information, so that my workspace reflects changes throughout the crafting process.

**Priority:** Must Have

**References:** UN02, MVP03, FR03

**Acceptance Criteria**

- The user can edit supported project information.
- The user can update needle or hook sizes.
- The user can record start and completion dates.
- A completion date cannot precede the start date.
- Valid changes are saved and displayed.
- Invalid changes do not overwrite existing valid information.

### US03.04: Manage Project Status

As a crafter, I want to update the status of my projects, so that I can distinguish between planned, active, paused and completed activities.

**Priority:** Must Have

**References:** UN02, UN03, MVP03, FR03

**Acceptance Criteria**

- The user can select Planned, In Progress, On Hold or Completed.
- The selected status is saved.
- Project status is displayed in relevant project views.
- Dashboard summaries reflect successfully saved status changes.

### US03.05: Record Project Notes

As a crafter, I want to record personal notes within a project, so that I can remember modifications, measurements and important observations.

**Priority:** Must Have

**References:** UN02, UN03, MVP03, FR03

**Acceptance Criteria**

- The user can enter project notes.
- Existing notes can be updated or removed.
- Notes are associated with the correct project.
- Successfully saved notes persist between sessions.
- Notes support Unicode text.

### US03.06: Manage Project Images

As a crafter, I want to add images to my projects, so that I can document my progress and completed work.

**Priority:** Must Have

**References:** UN02, UN03, MVP03, FR03

**Acceptance Criteria**

- The user can upload multiple images to a project.
- Uploaded images must satisfy file validation requirements.
- Individual images cannot exceed 10 MB.
- The user can select a project cover image.
- The user can view and remove project images.
- Images remain associated with the correct project.

### US03.07: Associate Yarn with a Project

As a crafter, I want to associate multiple yarns and colors with a project, so that I can keep track of the materials I use.

**Priority:** Must Have

**References:** UN02, UN04, MVP03, FR03, FR04

**Acceptance Criteria**

- The user can associate yarn entries from their personal inventory with a project.
- Multiple yarn entries can be associated with the same project.
- Associated yarn information is displayed within the project.
- Associating yarn does not automatically deduct inventory quantities.
- Yarn associations can be removed when no unresolved consumption records prevent removal.
- Removing an association does not delete the inventory entry.

### US03.08: Associate Patterns with a Project

As a crafter, I want to associate multiple saved patterns with a project, so that I can access all relevant instructions in one place.

**Priority:** Must Have

**References:** UN01, UN02, MVP03, FR03, FR05

**Acceptance Criteria**

- The user can select patterns from their personal pattern library.
- Multiple patterns can be associated with a project.
- Associated patterns are accessible from the project.
- Pattern associations can be removed.
- Removing an association does not delete the original library entry.

### US03.09: Delete a Project

As a crafter, I want to delete projects that I no longer need, so that I can maintain an organized workspace.

**Priority:** Must Have

**References:** UN02, MVP03, FR03

**Acceptance Criteria**

- The user can initiate project deletion.
- Permanent deletion requires explicit confirmation.
- The consequences of deletion are communicated before confirmation.
- Confirmed deletion removes the project and its project-specific resources.
- Associated yarn inventory and pattern library entries are preserved.
- Previously consumed yarn is not automatically restored.
- Cancelling the confirmation leaves the project unchanged.

## 7. EP04: Personal Yarn Inventory

### US04.01: Register Yarn Manually

As a crafter, I want to register yarn in my personal inventory, so that I know which materials I already own.

**Priority:** Must Have

**References:** UN04, MVP04, FR04

**Acceptance Criteria**

- The user can manually create a yarn inventory entry.
- Supported information includes brand, product name, color and color code.
- The user can record fiber composition and yarn weight category.
- The user can record quantity, skein weight and yarn length.
- Dye lot information and personal notes can be recorded.
- Invalid quantities are rejected.
- Successfully saved entries appear in the personal inventory.

### US04.02: Browse and Search Yarn Inventory

As a crafter, I want to search and filter my yarn inventory, so that I can quickly find suitable materials without searching through physical storage.

**Priority:** Must Have

**References:** UN04, UN06, MVP04, FR04

**Acceptance Criteria**

- The user can browse their personal inventory.
- The user can search using supported yarn information.
- The user can filter inventory entries using supported properties.
- Search results contain only matching personal inventory entries.
- An appropriate empty state is displayed when no entries match.

### US04.03: Update Yarn Information

As a crafter, I want to update my yarn inventory entries, so that my inventory remains accurate when my materials change.

**Priority:** Must Have

**References:** UN04, MVP04, FR04

**Acceptance Criteria**

- The user can edit supported yarn information.
- Inventory quantities cannot become negative.
- Updated information is validated.
- Successfully saved changes are displayed.
- Invalid changes do not overwrite existing valid information.

### US04.04: Record Yarn Consumption

As a crafter, I want to record how much yarn I have used in a project, so that my inventory is automatically kept up to date.

**Priority:** Must Have

**References:** UN02, UN04, MVP04, FR03, FR04

**Acceptance Criteria**

- The user can record consumption for yarn associated with a project.
- Consumption is recorded in grams.
- Consumption must be greater than zero.
- The corresponding inventory quantity is reduced automatically.
- Consumption exceeding the available quantity is rejected.
- Consumption registration and inventory adjustment are completed as one consistent operation.
- Failed operations leave both the inventory and consumption records unchanged.

### US04.05: Correct Yarn Consumption

As a crafter, I want to correct or remove previously recorded yarn consumption, so that mistakes do not permanently affect my inventory.

**Priority:** Must Have

**References:** UN04, MVP04, FR04

**Acceptance Criteria**

- The user can view relevant consumption records.
- Existing consumption records can be corrected.
- Corrections adjust inventory quantities according to the difference.
- Removing a consumption record restores the corresponding quantity.
- Corrections that would create negative inventory quantities are rejected.
- Consumption and inventory adjustments preserve transactional consistency.

### US04.06: Delete Yarn Inventory Entries

As a crafter, I want to remove yarn entries that I no longer need, so that my inventory remains relevant.

**Priority:** Must Have

**References:** UN04, MVP04, FR04

**Acceptance Criteria**

- The user can initiate deletion of an inventory entry.
- Permanent deletion requires confirmation.
- Entries referenced by projects or consumption records cannot be deleted while those references prevent deletion.
- The user receives an explanation when deletion is prevented.
- Successful deletion does not affect unrelated inventory entries.

## 8. EP05: Personal Pattern Library

### US05.01: Upload a PDF Pattern

As a crafter, I want to upload PDF patterns to my personal library, so that I can keep my purchased and downloaded patterns in one place.

**Priority:** Must Have

**References:** UN01, MVP05, FR05

**Acceptance Criteria**

- The user can upload a supported PDF file.
- Individual PDF files cannot exceed 25 MB.
- The user can provide pattern information.
- Invalid or unsupported files are rejected.
- Successfully uploaded patterns appear in the personal library.
- Uploaded documents are private and protected against unauthorized access.

### US05.02: Save an External Pattern Link

As a crafter, I want to save links to online patterns, so that I can easily find instructions without searching through browser bookmarks.

**Priority:** Must Have

**References:** UN01, MVP05, FR05

**Acceptance Criteria**

- The user can create a pattern entry containing an external URL.
- Supported URLs use HTTP or HTTPS.
- The user can provide identifying pattern information.
- Invalid URLs are rejected.
- Saved links can be opened from the pattern library.
- Saving a link does not imply ownership or availability of external content.

### US05.03: Manage Pattern Information

As a crafter, I want to update information about my saved patterns, so that I can keep my library accurate and organized.

**Priority:** Must Have

**References:** UN01, MVP05, FR05

**Acceptance Criteria**

- The user can edit the pattern title.
- Designer or publisher information can be recorded.
- Craft type and category can be updated.
- Personal notes can be maintained.
- Successfully saved changes persist between sessions.

### US05.04: Browse and Search Patterns

As a crafter, I want to search and filter my saved patterns, so that I can quickly find the instructions I need.

**Priority:** Must Have

**References:** UN01, MVP05, FR05

**Acceptance Criteria**

- The user can browse their personal pattern library.
- Patterns can be searched using supported information.
- Patterns can be filtered using supported properties.
- Only matching patterns belonging to the authenticated user are displayed.
- Appropriate empty states are provided.

### US05.05: Delete Saved Patterns

As a crafter, I want to remove patterns that I no longer need, so that my library remains organized.

**Priority:** Must Have

**References:** UN01, MVP05, FR05

**Acceptance Criteria**

- The user can initiate pattern deletion.
- Permanent deletion requires explicit confirmation.
- The user is informed when a pattern is associated with existing projects.
- Confirmed deletion removes the pattern and its associated project references and reading positions.
- Existing projects are preserved.
- Unrelated patterns remain unchanged.

## 9. EP06: Integrated PDF Pattern Reader

### US06.01: Read PDF Patterns

As a crafter, I want to read my PDF patterns directly within StitchStudio, so that I do not need to switch between different applications.

**Priority:** Must Have

**References:** UN01, UN03, MVP06, FR06

**Acceptance Criteria**

- The user can open an authorized PDF pattern within the application.
- The document is displayed using the integrated reader.
- The reader supports navigation between document pages.
- Appropriate loading feedback is displayed.
- Documents that cannot be displayed provide understandable error feedback.
- Unauthorized documents cannot be accessed.

### US06.02: Adjust the PDF View

As a crafter, I want to adjust the PDF zoom level, so that I can comfortably read instructions and pattern charts on different devices.

**Priority:** Must Have

**References:** UN03, UN09, UN10, MVP06, FR06

**Acceptance Criteria**

- The user can increase and decrease the zoom level.
- The document remains navigable after zooming.
- Reader controls remain accessible.
- PDF viewing remains usable on supported device sizes.

### US06.03: Resume Reading a Pattern

As a crafter, I want StitchStudio to remember my current pattern page, so that I can continue where I stopped.

**Priority:** Must Have

**References:** UN03, UN09, MVP06, FR06

**Acceptance Criteria**

- The current PDF page is saved for the associated project and pattern.
- Reopening the pattern within the project restores the saved page.
- Different projects using the same pattern maintain independent reading positions.
- Multiple patterns associated with the same project maintain independent reading positions.
- Saved reading positions persist between sessions.

## 10. EP07: Row Counters

### US07.01: Create Multiple Row Counters

As a crafter, I want to create multiple named row counters within a project, so that I can independently track different sections of my pattern.

**Priority:** Must Have

**References:** UN03, MVP07, FR07

**Acceptance Criteria**

- The user can create multiple counters within a project.
- Each counter can have a custom name.
- New counters start at zero.
- Each counter operates independently.
- Counters are associated with the correct project.
- Successfully created counters persist between sessions.

### US07.02: Update Counter Values

As a crafter, I want to increase, decrease or manually change a counter value, so that I can accurately track my progress.

**Priority:** Must Have

**References:** UN03, MVP07, FR07

**Acceptance Criteria**

- The user can increment a counter by one.
- The user can decrement a counter by one.
- The user can manually enter a counter value.
- Counter values must be non-negative integers.
- Updating one counter does not affect other counters.
- Successfully saved values persist between sessions.

### US07.03: Reset and Organize Counters

As a crafter, I want to rename, reset and remove counters, so that I can adapt my tracking tools as my project progresses.

**Priority:** Must Have

**References:** UN03, MVP07, FR07

**Acceptance Criteria**

- Existing counters can be renamed.
- The user can reset a counter to zero.
- Resetting a counter requires confirmation.
- Counters can be permanently deleted after confirmation.
- Resetting or deleting a counter does not affect unrelated counters.

### US07.04: Use Counters While Reading Patterns

As a crafter, I want to access my row counters while reading a pattern, so that I can track progress without repeatedly switching between application views.

**Priority:** Must Have

**References:** UN03, UN10, MVP07, FR06, FR07

**Acceptance Criteria**

- Project counters are accessible while viewing an associated PDF pattern.
- The user can update counter values without leaving the crafting workflow.
- Counter updates do not reset the current PDF reading position.
- Counter values provide responsive visual feedback.
- The interface remains usable across supported screen sizes.

## 11. EP08: Responsive User Interface

### US08.01: Access StitchStudio Across Devices

As a crafter, I want to access my workspace from different devices, so that I can manage my crafting activities wherever I am.

**Priority:** Must Have

**References:** UN09, MVP08, FR08

**Acceptance Criteria**

- The application supports desktop, tablet and mobile layouts.
- Essential functionality remains available across supported device sizes.
- Navigation adapts appropriately to available screen space.
- Successfully saved personal data is available when signing in on another supported device.
- Essential functionality does not require a native mobile application.

### US08.02: Navigate an Accessible Workspace

As a crafter, I want a clear and accessible interface, so that I can use StitchStudio regardless of my crafting experience or accessibility needs.

**Priority:** Must Have

**References:** UN10, MVP08, FR08

**Acceptance Criteria**

- Navigation and interface controls are consistently presented.
- Essential functionality is accessible using a keyboard.
- Interactive elements provide visible focus indicators.
- Forms provide understandable labels and validation messages.
- Information is not communicated through color alone.
- Applicable mandatory accessibility requirements are satisfied.

### US08.03: Receive Clear Application Feedback

As a crafter, I want understandable feedback when interacting with the application, so that I know whether my actions have been completed successfully.

**Priority:** Must Have

**References:** UN10, MVP08, FR08

**Acceptance Criteria**

- Loading states are displayed when appropriate.
- Successful operations provide visible feedback.
- Failed operations provide understandable error messages.
- Empty states provide guidance where appropriate.
- Failed persistence operations are not presented as successfully saved.

## 12. EP09: Pattern Position Marker

### US09.01: Mark the Current Pattern Position

As a crafter, I want to place a visual marker on my PDF pattern, so that I can identify the row or section I am currently working on.

**Priority:** Should Have

**References:** UN03, MVP09, FR09

**Acceptance Criteria**

- The user can display a visual marker within the PDF reader.
- The marker can be repositioned vertically.
- The marker does not modify the original PDF document.
- The marker remains associated with the relevant document page.
- The marker can be hidden or removed.

### US09.02: Restore the Pattern Marker

As a crafter, I want my pattern marker to be saved, so that I can resume my work at the correct position.

**Priority:** Should Have

**References:** UN03, UN09, MVP09, FR09

**Acceptance Criteria**

- The marker position is saved relative to the PDF content.
- The saved position is associated with the correct project and pattern.
- Reopening the pattern restores the saved marker.
- Zooming does not cause the marker to lose its intended content position.
- Supported screen size changes preserve the intended marker position.
- Different projects maintain independent marker positions.

## 13. EP10: Yarn Encyclopedia

### US10.01: Browse the Yarn Encyclopedia

As a crafter, I want to browse a collection of yarn products, so that I can learn about different yarns and their characteristics.

**Priority:** Should Have

**References:** UN05, MVP10, FR10

**Acceptance Criteria**

- The encyclopedia displays available yarn products.
- Products display identifying brand and product information.
- Individual product details can be opened.
- Available information sources are documented.
- Missing product information is clearly identified.

### US10.02: Search and Filter Yarn Products

As a crafter, I want to search and filter yarn products, so that I can find yarns with characteristics relevant to my project.

**Priority:** Should Have

**References:** UN05, MVP10, FR10

**Acceptance Criteria**

- The user can search using supported product information.
- Products can be filtered using supported yarn properties.
- Search and filter results contain matching products.
- Active filters can be adjusted or removed.
- An appropriate empty state is displayed when no products match.

### US10.03: View Detailed Yarn Information

As a crafter, I want to view detailed yarn properties, so that I can make informed decisions about suitable materials.

**Priority:** Should Have

**References:** UN05, MVP10, FR10

**Acceptance Criteria**

- Available fiber composition is displayed.
- Available yarn weight category is displayed.
- Available skein weight and length are displayed.
- Available recommended needle or hook sizes are displayed.
- Available gauge information is displayed.
- Measurement units are clearly identified.
- Missing information is not presented as verified product data.

### US10.04: Add Encyclopedia Yarn to Personal Inventory

As a crafter, I want to add yarn products directly from the encyclopedia to my personal inventory, so that I do not need to enter all product information manually.

**Priority:** Should Have

**References:** UN04, UN05, MVP10, FR04, FR10

**Acceptance Criteria**

- The user can initiate creation of an inventory entry from an encyclopedia product.
- Available product information is prefilled.
- The user can provide personal quantity and color information.
- Required inventory information is validated.
- The created entry belongs to the authenticated user.
- Editing the personal entry does not modify the shared encyclopedia product.

## 14. EP11: Yarn Comparison

### US11.01: Compare Yarn Products

As a crafter, I want to compare multiple yarn products side by side, so that I can evaluate potential alternatives to a recommended yarn.

**Priority:** Should Have

**References:** UN05, MVP11, FR11

**Acceptance Criteria**

- The user can select between two and four yarn products.
- The comparison displays supported yarn characteristics side by side.
- Fiber composition, yarn weight category, gauge, skein weight and length are displayed when available.
- Measurement units are clearly identified.
- Missing product information is clearly indicated.
- The comparison does not guarantee that selected yarns are interchangeable.

### US11.02: Modify a Yarn Comparison

As a crafter, I want to change the products included in a comparison, so that I can evaluate different alternatives efficiently.

**Priority:** Should Have

**References:** UN05, MVP11, FR11

**Acceptance Criteria**

- The user can remove products from the comparison.
- Additional products can be selected up to the supported maximum.
- The displayed comparison reflects the current selection.
- A maximum of four products can be compared simultaneously.
- Comparison actions do not modify encyclopedia or inventory data.

## 15. EP12: Extended Project Organization

### US12.01: Organize Projects Using Tags

As a crafter, I want to assign personal tags to my projects, so that I can organize them according to my own preferences.

**Priority:** Could Have

**References:** UN02, MVP12, FR12

**Acceptance Criteria**

- The user can assign supported tags to projects.
- Existing project tags can be removed.
- Projects can be filtered using assigned tags.
- Tag changes do not modify unrelated projects.

### US12.02: Sort Projects

As a crafter, I want to sort my projects, so that I can find relevant activities more efficiently.

**Priority:** Could Have

**References:** UN02, MVP12, FR12

**Acceptance Criteria**

- Projects can be sorted using supported criteria.
- Supported criteria include creation and modification dates.
- The displayed project collection reflects the selected sorting option.
- Sorting does not modify stored project information.

## 16. EP13: Extended Pattern Organization

### US13.01: Favorite Saved Patterns

As a crafter, I want to mark saved patterns as favorites, so that I can quickly find patterns I particularly like.

**Priority:** Could Have

**References:** UN01, MVP13, FR13

**Acceptance Criteria**

- The user can mark a saved pattern as a favorite.
- Favorite status can be removed.
- Favorite patterns can be identified in the library.
- Favorite patterns can be filtered.
- Favorite status persists between sessions.

### US13.02: Organize Patterns Using Tags

As a crafter, I want to assign personal tags to saved patterns, so that I can organize my library according to my interests.

**Priority:** Could Have

**References:** UN01, MVP13, FR13

**Acceptance Criteria**

- The user can assign supported tags to saved patterns.
- Existing tags can be removed.
- Patterns can be filtered using assigned tags.
- Tag changes do not modify unrelated patterns.

### US13.03: Sort Patterns

As a crafter, I want to sort my saved patterns, so that I can browse my library in a meaningful order.

**Priority:** Could Have

**References:** UN01, MVP13, FR13

**Acceptance Criteria**

- The user can select supported sorting criteria.
- The displayed library reflects the selected sorting option.
- Sorting does not modify stored pattern information.

## 17. EP14: Extended Yarn Inventory Organization

### US14.01: Record Yarn Storage Locations

As a crafter, I want to record where my yarn is physically stored, so that I can find specific materials without searching through multiple storage containers.

**Priority:** Could Have

**References:** UN04, MVP14, FR14

**Acceptance Criteria**

- The user can record a storage location for an inventory entry.
- Existing storage locations can be updated or removed.
- Storage location information is displayed within relevant inventory details.
- Storage location changes persist between sessions.

### US14.02: Sort and Filter Yarn Inventory

As a crafter, I want additional sorting and filtering options, so that I can manage larger yarn collections efficiently.

**Priority:** Could Have

**References:** UN04, UN06, MVP14, FR14

**Acceptance Criteria**

- Inventory entries can be sorted using supported criteria.
- The user can filter entries using supported quantity-related properties.
- The displayed inventory reflects the selected sorting and filtering options.
- Sorting and filtering do not modify stored inventory information.

## 18. Cross-Cutting Acceptance Criteria

The following criteria apply to all implemented user stories where relevant.

### 18.1 Security and Privacy

- Authentication and authorization requirements are satisfied.
- Personal resources are protected against unauthorized access.
- Sensitive information is not exposed through logs or error responses.
- User input is validated on the server.
- Uploaded files satisfy applicable security requirements.

### 18.2 Usability and Accessibility

- Interface elements follow established design conventions.
- Essential functionality is accessible across supported devices.
- Loading, empty, success and error states are handled appropriately.
- Applicable mandatory accessibility requirements are satisfied.
- The application aims to satisfy WCAG 2.2 Level AA.

### 18.3 Performance

- Standard application pages satisfy the defined performance requirements.
- User interactions provide appropriate visual feedback.
- Resource-intensive operations provide loading or progress feedback.
- Performance is evaluated under documented test conditions.

### 18.4 Reliability and Data Integrity

- Successfully saved information persists between sessions.
- Invalid operations do not corrupt existing data.
- Related data modifications preserve transactional consistency.
- Failed operations provide appropriate feedback.
- Permanent deletion preserves unrelated resources.

### 18.5 Testing and Documentation

- Relevant automated tests are implemented.
- Acceptance criteria are verified.
- Existing relevant tests pass.
- Documentation is updated where necessary.
- Related non-functional requirements are evaluated.

## 19. Requirements Traceability

| User Need | Related User Stories | Coverage |
| --- | --- | --- |
| UN01: Organize and retrieve saved patterns | US03.08, EP05, EP06, EP13 | Covered |
| UN02: Manage multiple crafting projects | EP02, EP03, EP12 | Covered |
| UN03: Track rows and pattern progress | EP06, EP07, EP09 | Covered |
| UN04: Maintain an overview of available yarn | EP04, US10.04, EP14 | Covered |
| UN05: Compare yarn properties and identify potential substitutes | EP10, EP11 | Covered through manual comparison |
| UN06: Find suitable alternatives within personal inventory | US04.02, US14.02 | Partially covered |
| UN07: Discover relevant patterns and inspiration | Future release | Outside MVP |
| UN08: Publish and share original patterns | Future release | Outside MVP |
| UN09: Access crafting information across devices | EP01, US06.03, US08.01, US09.02 | Covered |
| UN10: Use the application regardless of crafting experience | EP08 and cross-cutting usability criteria | Covered |

Automatic yarn substitution recommendations, public pattern discovery and user-published patterns are outside the initial MVP scope.

Coverage in this table represents planned functionality rather than verified implementation.

## 20. User Story Verification

User stories shall be verified using their individual acceptance criteria, related functional requirements and applicable non-functional requirements.

Verification methods may include:

- Automated unit tests.
- Integration tests.
- End-to-end tests.
- Security-related tests.
- Manual functional testing.
- Accessibility testing.
- Cross-browser testing.
- User acceptance testing.

Acceptance criteria describe the expected behavior of each user story.

Detailed test cases shall be established during implementation and quality assurance.

Functional requirement references identify the relevant requirement groups. Individual requirement identifiers shall be assigned to implementation issues and test cases where appropriate.

## 21. Definition of Ready

A user story is considered ready for implementation when:

- The user need and expected benefit are understood.
- Acceptance criteria are sufficiently clear.
- Related requirements have been identified.
- Relevant design decisions have been established.
- Dependencies have been identified.
- The implementation scope is manageable.
- The story can be verified through appropriate testing.

Larger user stories may be divided into smaller implementation tasks.

## 22. Definition of Done

A user story is considered complete when:

- The required functionality has been implemented.
- All applicable acceptance criteria have been satisfied.
- Related functional requirements have been verified.
- Applicable mandatory non-functional requirements have been satisfied.
- Relevant automated tests have been implemented and pass.
- Error handling and edge cases have been considered.
- Security and accessibility requirements have been evaluated.
- Relevant documentation has been updated.
- Changes have been reviewed through the established pull request workflow.
- Changes have been successfully merged into the main branch.

Optional quality targets that have not been achieved shall be documented where relevant.

## 23. User Story Management

User stories shall be maintained as the product evolves.

Changes may result from:

- User feedback.
- Design evaluation.
- Technical discoveries.
- Implementation constraints.
- Testing results.
- Changes to the MVP scope.
- New or refined product requirements.

User story identifiers shall remain stable to preserve traceability.

Changes affecting existing requirements shall be reflected in the relevant planning documentation.

## 24. Related Documentation

- [Product Vision](product-vision.md)
- [Target Audience and User Needs](user-research.md)
- [MVP Scope](mvp-scope.md)
- [Functional Requirements](functional-requirements.md)
- [Non-Functional Requirements](non-functional-requirements.md)
