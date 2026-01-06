# Prompt Log

## Project
**Project:** Restaurant Menu Page (HTML & CSS)

**Why I chose this project:**  
I chose to build a restaurant menu because it focuses on clarity, readability, and structure. This made it easier to evaluate AI-generated suggestions and decide what actually improved the user experience instead of copying code without thinking.

## Prompt 1 — Initial HTML structure

**My prompt:**  
Create semantic HTML for a restaurant menu page. Include a header with a restaurant name and short tagline, a sticky navigation menu with links to each section, and five sections: Appetizers, Mains, Sides, Desserts, and Drinks. Each section should include four menu items, and each item should have a name, a short description, and a price. Use clean, readable class names and accessible HTML. Output only the HTML.

**AI output summary:**  
The AI generated a complete HTML document with a header, navigation links, and clearly organized menu sections using semantic elements such as `header`, `nav`, `section`, and `article`.

**What I accepted:**  
- The use of semantic HTML elements for structure and accessibility  
- Clear separation of menu sections and menu items  
- Consistent structure for item name, description, and price  

**What I modified and why:**
- I replaced the repeated `.container` class with `.wrap` so the layout wrapper has a simpler, more consistent name that is easier to understand and style.
- I added a footer with hours, location, and an allergy note because a restaurant menu usually needs this contextual information for the reader.
- I added a link to the external stylesheet in the `<head>` so the page can properly load and apply CSS styles.


**Mistakes AI made:**
1. The AI reused a generic class name (`.container`) throughout the page, which does not clearly describe the purpose of each section and makes future styling harder to reason about.
2. The AI did not include a footer with common menu information such as hours and location, which is typically expected on a restaurant menu page.
3. The AI did not include a link to an external stylesheet, meaning the page would not display any CSS without additional manual changes.
 

## Prompt 2 — First draft CSS

**My prompt:**  
Write mobile-first CSS for an editorial restaurant menu layout. Use a centered `.wrap` with a max-width, readable typography, good spacing, and subtle dividers. Make the nav sticky at the top. Make sure anchor links don’t hide section headings when clicked. Include `:focus-visible` styles and a simple skip-link style.

**AI output summary:**  
The AI generated a complete mobile-first stylesheet that handled layout, spacing, typography, sticky navigation, accessibility features, and a responsive two-column layout.

**What I accepted:**  
- The centered `.wrap` layout with a readable max-width  
- Sticky navigation that stays visible while scrolling  
- `scroll-padding-top` to prevent headings from being hidden when clicking anchor links  
- `:focus-visible` styles to support keyboard navigation  
- A responsive grid that adjusts automatically as content increases  

**What I modified (and why):**    
- I refined spacing and visual hierarchy to keep the menu readable and easy to scan as more items were added.

**Mistakes AI made (at least 3):**
1. The borders and dividers are visually heavy in some sections and could be softened for a longer menu.
2. The CSS assumes a single visual theme and does not account for future theme variations.
3. The stylesheet includes no comments explaining layout decisions, which would help readability for other developers.
