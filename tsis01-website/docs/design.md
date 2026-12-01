## 3. UML Models

### 3.1 Use Case Diagram

![Use Case Diagram](evidence/uml-usecase.png)

**Description:** The diagram shows the main interactions between the Visitor and the Personal Website. The Visitor can view all sections (Home, Education, Achievements, Subjects, Activities, Future Plans, Contacts) and switch the language between KZ, RU, and EN.

### 3.2 Activity Diagram — Switch Language

![Activity Diagram](evidence/uml-activity.png)

**Description:** This diagram illustrates the workflow when a user switches the language. It starts with clicking the language button, then JavaScript reads the `data-lang` attribute, loads translations from `script.js`, updates all elements with `data-i18n`, saves the choice in `localStorage`, and finally updates the `<html lang="...">` attribute.

### 3.3 Component Diagram

![Component Diagram](evidence/uml-component.png)

**Description:** The component diagram shows the structure of the website hosted on InfinityFree. The main `index.html` file connects to `style.css`, `script.js`, and the `assets/` folder. It also uses Bootstrap CDN for styling and `localStorage` for saving the language preference.