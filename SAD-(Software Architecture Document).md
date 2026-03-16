# 1. Introduction & Architecture Goals
The goal of this project is to create a desktop landing page. Although this project will utilize dynamic styling, ensuring responsive web design isn't not within the scope. These guidelines have be interpreted for [The Odin Project's landing page lesson](https://www.theodinproject.com/lessons/foundations-landing-page) 

# 2. Technology Stack and Rationale
| Component | Technology | Rationale |
|---|---|---|
| Markup | HTML 5 | Semantic structure for accessibility |
| Styling | CSS3 | Efficient layout management and alignment with flexbox |

# 3. System Component Hierarchy
The table below shows the component structure of the page based upon the function requirements (FR) found in the [SRS document](https://github.com/lyzboy/cut-above-landing-page/wiki/SRS-(Software-Requirements-Specification)). This strategy will satisfy FR-101 through FR-105.

```mermaid
info
```

```mermaid
graph TD;
  Body((Body)) --> Header[Header: Logo + Nav];
  Body --> Hero[Hero Section: Text + Image];
  Body --> Services[Services Section: W/ Cards]
  Services --> Card1[Card: Image + Text];
  Services --> Card2[Card: Image + Text];
  Services --> Card3[Card: Image + Text];
  Services --> Card4[Card: Image + Text];
  Body --> Mission[Mission Statement + Author];
  Body --> Contact[Contact Section: Text + Button];
  Body --> Footer[Footer Section: Copyright];

```

# 4. Design System (Constants)
This section shall define the system constants for the landing page's design. These colors have been chosen to meet the satisfy NFR-304.

## 4.1 Color Palette

- Primary: #8fb996
- Secondary: #709775

- Text: #3d3d3d
- Text Secondary: #212121

- Button BG: #314531
- Button Text: #f3f3f3
## 4.2 Typography
This site will utilize google fonts Roboto as it's primary text.

Robot -
```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');
```
These fall back fonts wil be used in the order displayed below:

- Arial
- Helvetica
- sans-serif

# 5. File & Directory Structure
The following file structure will be utilized within this project:

```
/
├⎯ index.html
├⎯ style.css
├⎯ assets/
    └⎯ images/
```