# Report and project revisions

## Tasks

* Develop Outback Nursery homepage for both desktop and mobile by following the revised wireframe designed previously. 
* Develop a Coming Soon webpage for both desktop and mobile where it acts as the page for all the redirections of the CTA and nav links. 
* Develop design system pages with appropriate HTML code that a developer could copy and paste into their code with a visual example of each component (i.e., card, accordion, navbar). 
* Conduct Quality Assurance Testing on Outback Nursery homepage, including HTML and CSS code validation, Performance testing, and Accessibility testing.

## Feedback

1. Git
   * Some commits are quite large. Consider breaking them down into smaller, more focused commits for better readability and maintainability.
   * The commit messages are properly formatted, providing clear insights into the changes made.

2. Code
   * Some namespaces are missing. For instance, the header could be considered a component, so using the "c" namespace would be appropriate. For example, "header__c-navbar-link" is not correct.
   * Your BEM implementation is commendable. It's evident that you have a good understanding of how to structure classes using this methodology.
   * Avoid using justified text, as it can negatively impact readability and accessibility.
   * Ensure labels are added to forms for better accessibility, aiding users who rely on screen readers.
   * Consider adjusting the top navigation for better center alignment and logo placement, enhancing visual balance.
   * Reduce column widths on the accordion and text sections of the design system for improved readability and aesthetics.

## Revisions

1. Some very large commits

   - I refrained from making alterations to this section due to the complexity of amending previously committed git commits. However, I ensured that any new git commits made are succinct and straightforward for better comprehension.

2. Missing some namespaces

   - I rectified the namespace issue by ensuring that most of the classes follow a structured naming convention. Specifically, I focused on updating the classes related to the sidebar within the <aside> element, as well as addressing the container of the design system. This adherence to namespaces helps maintain consistency and organization within the codebase.

3. BEM conventions in header section

   - I corrected the BEM conventions in the header section of the Outback Nursery Homepage by updating the class names to adhere to the Block Element Modifier (BEM) methodology. Specifically, I assigned the class "c-header" to the <header> element, denoting it as the block. Nested elements within the header, such as the wrapper, navbar, and navbar items, were appropriately named using double underscores "__" to indicate elements of the block. For instance, the wrapper element was updated to 'c-header__wrapper-width', the navbar element to 'c-header__navbar', and each navbar item to 'c-header__navbar-item'. This adherence to BEM conventions enhances code organization and maintainability.

4. Text Alignment Updates

   - To comply with the guideline of avoiding justified text, I've adjusted the text alignment of main paragraphs across the pages. Each paragraph is now left-aligned for improved readability and consistency.
     Here are the updates made:

   - **Left-aligned paragraphs**: The CSS properties for text alignment have been set to "left" for elements such as `.c-journey__description`, `.c-faq__answer`, `.c-newsletter__description`, `.c-hero__content p`, `.c-services__text`, and `.c-giftcertificate__content`.

   - **Mobile optimization**: Some paragraphs have been centered aligned for better readability on mobile devices, ensuring a seamless user experience across various screen sizes.

5. Add labels to form for accessibility

   - To enhance accessibility, I've added descriptive labels to the form fields. Additionally, I've updated the placeholders to provide clearer instructions for users, further improving the user experience.


6. Adjust top nav center alignment and logo placement

   - I've made enhancements to the top navigation bar to improve its visual appearance and alignment. In desktop view, I've adjusted the navigation bar to align center horizontally, providing a more balanced layout. Additionally, I've ensured that the navigation links are vertically centered within the navigation bar, enhancing the overall symmetry and aesthetics. 

7. Reduce column widths on accordion

   - In order to improve the layout and readability of the accordion component, I've reduced the width of each accordion item in desktop view. Additionally, I've repositioned the arrow icon to the right of the accordion heading text for a more intuitive and visually pleasing design.

8. Reduce column widths for text on design system

   - I've optimized the layout of the typography page by reducing the width of the column displaying text content.

## Reflection

  - **What did you learn?**

     I learned about the importance of following BEM and namespacing, and how doing so correctly improves code readability. Additionally, I learned how to use utility classes to minimize repetitive coding. Sketching wireframes as a guide in website development helped streamline my coding process. Moreover, I understood how using Chrome Developer Tools aids in troubleshooting issues, making coding more efficient.

  - **What would you do differently?**

     Next time, as my first step in coding, I will put effort into typing class names accurately by following BEM and namespacing, as this was the main struggle I faced.

  - **Was anything unclear in the instructions?**

     Certain instructions were unclear to me personally, requiring significant time to understand the actual requirements. Additionally, they were not always direct.

  - **Did anything really ‘click’ for you in this part of your project?**

     Yes, I understood how actual companies and teams work on a project through team discussions. I realized the importance of other developers' ideas in developing an outstanding project. Also, developing the project step by step, starting with wireframes, helped me understand the flow of web development.

  - **How are you feeling about your project overall?**

     I am feeling very happy and confident about my development skills. Additionally, I identified areas for improvement through this project to enhance my career prospects.

  - **Any concerns?**

     I hope that if we had more time for coding instead of discussions, we could have developed more skills and learned more from the lecturer.

## Bonus Revisions

1. FAQ Section

   - I added a new FAQ section to the Outback Nursery Homepage, which was not originally included in the wireframe design. This addition enhances user experience by providing valuable information and addressing common queries.

2. Updated Call-to-Action (CTA)

   - I revamped the existing call-to-action (CTA) elements with more appropriate ones, ensuring they effectively prompt user engagement. 

3. SEO Optimization

   - I optimized the content included across the website for search engine optimization (SEO). This effort resulted in achieving an 80 score in Pagespeed Insight testing, improving website visibility and performance.

4. Design System Alignment Updates

   - I implemented proper alignment adjustments for both desktop and mobile views on the design system pages. These enhancements ensure a consistent and visually pleasing layout across different devices, enhancing user experience and usability.
