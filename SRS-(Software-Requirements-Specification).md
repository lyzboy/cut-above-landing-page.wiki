## 1. Introduction & Scope
The purpose of this document is to define the functional and non-functional requirements for the **A Cut Above** landing page. This system is a static, single-page web application designed to provide a professional online presence for a landscaping company.
### 1.1. Scope
The scope for this project is strictly limited to the front-end presentation of the landing page. Additional features such as authentication, data persistence, and multi-page navigation are out of scope for this project.

### 1.2. Document Conventions
Requirements found within this document are identified using a unique `Type-ID` format (e.g. `US-100`);
- **Type** Prefixes: 
  - User Stories: `US`
  - Functional Requirements: `FR`
  - Non-Functional Requirements: `NFR`
- **ID** Numbering - Requirements are sequentially numbered by increments of 10 for modularity and to allow for future requirement or sub-requirement additions without re-indexing.

## 2. User Stories
The user stories for this project have been interrupted utilizing the lesson curriculum described on [The Odin Project](https://www.theodinproject.com/lessons/foundations-landing-page)'s landing page assignment. As these requirements have been created utilizing a lesson's curriculum, all will have a priority of high. 
| ID | Description | Priority |
| --- | --- | --- |
| US&#8209;100| As a potential customer I want to view a clear business description when I first visit the site so I understand what "A Cut Above" offers. | High |
| US&#8209;110| As a user I want a clear navigation menu to easily navigate the page. | High |
| US&#8209;120| As a potential customer I want a to see available service so I can understand if the company provides the services I require. | High |
| US&#8209;130| As a user I want to know the company's mission statement so I can  determine if "A Cut Above" values the services it provides. | High |
| US&#8209;140| As a potential customer I want to be presented with the company's contact information so I can contact the company if I decide to use their services. | High |

## 3. Functional Requirements (FR)
These requirements have be determined as necessary based upon the provided User Stories. They define what the page does and specifies its layout.

| ID | Description | Parent |
| --- | --- | --- |
| FR&#8209;100| The system shall display a Hero section at the top of the viewport, directly beneath the header | US&#8209;100 |
| FR&#8209;101 | The Hero shall contain a primary heading describing the business's core services. | US&#8209;100 |
| FR&#8209;102 | The Hero shall contain a sub-text section the includes a brief overview of additional services the business provides | US&#8209;100 |
| FR&#8209;103 | The Hero shall include an image relating to the services the business provides | US&#8209;100 |
| FR&#8209;110| The landing page shall have a header section at the top of the page  | US&#8209;110 |
| FR&#8209;111 | The header shall include a navigation with three links. | US&#8209;110 |
| FR&#8209;112 | Each link in the navigation will link to each of the three sections (excluding the hero) on the page | US&#8209;110 |
| FR&#8209;113 | The header shall include the companies name. | US&#8209;110 |
| FR&#8209;120 | The page shall have a services section. | US&#8209;120 |
| FR&#8209;121 | The services section shall contain a heading text with the title "Services". | US&#8209;120 |
| FR&#8209;122 | The services section shall contain contain four (4) cards under the title, each relating to a different service the company provides. | US&#8209;120 |
| FR&#8209;123 | Each services card shall have an image relating to the type of service. | US&#8209;120 |
| FR&#8209;124 | Each services card shall have a text description, underneath the image, that is a brief description of what the service is. | US&#8209;120 |
| FR&#8209;130 | A mission statement section shall appear underneath the services section | US&#8209;130 |
| FR&#8209;131 | The mission statement section shall include text stating the company's mission statement | US&#8209;130 |
| FR&#8209;132 | The mission statement section shall include the text "A Cut Above" next to the mission statement | US&#8209;130 |
| FR&#8209;140 | A contact section shall be located under the mission statement section. | US&#8209;140 |
| FR&#8209;141 | The contact section shall contain a heading text with the word "Contact". | US&#8209;140 |
| FR&#8209;142 | The contact section shall provide the companies contact information. | US&#8209;140 |
| FR&#8209;143 | The contact section shall contain a button labeled "Email" | US&#8209;140 |



## 4. Non-Functional Requirements (NFR)
The non-function requirements will define the constraints and quality attributes of the A Cut Above landing page. These requirements will specify how the page performs under specific conditions ensuring a high-quality user experience across a range of devices.

|ID |Category|Requirement Description|Metic/Goal|
|---|--------|-----------------------|----------|
| NFR&#8209;301 | Performance | On Google Lighthouse (desktop), the system shall achieve a performance score above the specified threshold| Score >= 90 |
| NFR&#8209;302 | Performance | The First Contentful Paint shall occur within an acceptable time frame on desktop | < 1 second |
| NFR&#8209;303 | Performance | The First Contentful Paint shall occur within an acceptable time frame on mobile | < 1.5 seconds |
| NFR&#8209;304 | Accessibility | The system shall adhere to the WCAG 2.1 Level AA standards for color constraint between text and background. | Ratio >= 4.5:1 |