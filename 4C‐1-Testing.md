# Testing Outback Nursery home page

## Quality Assurance Testing

* ### Navigation

   **Issue:** Logo Link Redirects and Missing Active States

  **Description:**
  Upon review, it was identified that clicking on the logo did not redirect users to the home page. Additionally, active states were absent across various   page links. 

  **Solution:**
  To rectify the logo redirect issue, the logo image was wrapped within an anchor `<a>` tag with the appropriate home page URL. Furthermore, active states were implemented for all relevant links, ensuring a seamless user experience.

   **Results from W3C Link Checker**

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/c96c78ec-325e-4e87-8d74-3c9ffa26d463)


* ### Functionality

 1. Form Submission and Validation:
The form submission works perfectly, as it does not allow the user to submit the form without entering the details in the appropriate format. Additionally, it displays a success alert message upon successful submission.

2. Button:
All the buttons work perfectly and redirect to the coming-soon page.

3. Image Loading:
No delays or issues with image loading were observed.

4. Hover State:
Issue: The hover state was not implemented into the navigation bar of the Outback Nursery homepage.
Fixed: Hover effects were added, including a change in font color and cursor, to enhance user interaction.

5. Slider Functioning:
Issue: The slider was not functioning correctly, with only the first slide remaining static while the rest moved upon clicking the < >.
Fixed: The issue was resolved by correcting the JavaScript, ensuring smooth movement of all slides.

6. Pagination Functioning:
Pagination worked fine without any issues.

* ### Content

1. Typos: I noticed a small mistake in the class name 'heade__c-navbar-top' in the header section, which was then corrected to 'header__c-navbar-top'. Other than that, no typos were found

2. Images: All the images are accurately placed in relation to the page content.

* ### Brand consistency

  Yes, the brand consistency is maintained throughout the product. I ensure that the same style is applied consistently to buttons, sections with similar flows, and other elements such as links and cards. Additionally, there is uniformity in how buttons, links, and cards function and appear, including the hover effects.

## HTML and CSS code validation

* HTML Validation result of Outback Nursery Home Page [Before]

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/d2ac2564-61a2-4a43-833c-075b294c65a3)

Based on the HTML validation result, it was found that the section of announcement lacks a heading. To address this, I changed the section element to a div element, as recommended.

* HTML Validation result of Outback Nursery Home Page [After]
  
  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/b8039c19-8054-461c-8afe-c135b7c7d4f2)

* CSS Validation result of Outback Nursery Home Page [Before]
  
  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/05b1217b-62e8-48ee-bb5f-d3892f5820e0)

## Performance testing 

* Pingdom Website Speed Test [Before]

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/e18e2feb-a0da-430b-ad98-18150ddd443e)

* Pagespeed Insights - Mobile [Before]

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/7d81e7dd-b5eb-4d06-b4d9-df70a97117f0)

* Pagespeed Insights - Desktop [Before]

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/e937de24-d7f6-473f-9604-e05c964d6553)

### Accessibility testing 

* Before

  ![image](https://github.com/nic-dgl309-2024WI/design-system-nazrinzuwair/assets/144160072/7ddeb8cc-167d-4f4b-ab90-27ab11cd3e6b)



