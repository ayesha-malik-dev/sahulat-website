SAHULAT WEBSITE

-------------------------------------------------------------------

1. Project Introduction

Sahulat is an everyday services website designed to help users find service providers and manage their daily needs easily.

The website provides different categories of services in one platform.

Main Categories:

1. Home Services
2. Health
3. Bills & Top-ups
4. Education

Project Objective

The main objective of Sahulat is to create a user-friendly platform where customers can explore services, find providers and manage their bookings.

---

2. Technologies Used

Technology| Purpose
HTML5| Creates website structure
CSS3| Designs and styles the website
JavaScript| Adds functionality and interactivity
JSON| Stores structured provider data
VS Code| Used for writing code

---------------------------------------------------------------------

3. Project Folder Structure

My project contains the following files:

- index.html – Main website page
- style.css – Website styling
- providers.json – Provider information
- provider.html – Provider profile page
- README.md – Project documentation
- images/ – Stores website images

--------------------------------------------------------------------

4. HTML Documentation

HTML stands for HyperText Markup Language.

HTML is used to create the structure and content of a website.

Important HTML Tags and Their Uses

1. <!DOCTYPE html>

Tells the browser that the document uses HTML5.

2. <html>

The root element of an HTML document.

3. <head>

Contains page information, metadata and stylesheet links.

4. <meta charset="UTF-8">

Helps the browser display different characters and symbols correctly.

5. <meta name="viewport">

Makes the website display properly on different screen sizes.

6. <title>

Defines the title displayed in the browser tab.

7. <link>

Connects the external CSS file with HTML.

Example:

<link rel="stylesheet" href="style.css">8. <body>

Contains all visible website content.

9. <header>

Creates the top section of the website.

10. <nav>

Contains navigation links such as Home, Services and Providers.

11. <section>

Divides the website into different sections.

12. <div>

Creates containers to group related HTML elements.

13. <span>

Used for styling or grouping small inline text.

14. <h1>, <h2>, <h3>

Used to create headings and subheadings.

15. <p>

Used to write paragraphs and descriptions.

16. <a>

Creates clickable links to other pages or sections.

17. <img>

Displays images on the website.

18. <input>

Creates fields where users can enter information.

19. <button>

Creates clickable buttons.

20. <select>

Creates a dropdown menu.

21. <option>

Defines choices inside a dropdown menu.

22. <footer>

Creates the bottom section of the website.

23. <script>

Connects the JavaScript file with HTML.

Example:

<script src="script.js"></script>---

5. HTML Website Sections

A. Header / Navbar

The header is the top section of the website.

It contains:

- Website Logo
- Home Link
- Services Link
- Providers Link
- My Bookings Link
- Get Started Button

Purpose:
It helps users navigate through different website sections.

B. Hero Section

The Hero Section is the main introductory section of the website.

It contains:

- Main Heading
- Short Description
- Search Input
- Search Button
- Hero Image

Purpose:
It introduces the website and helps users search for services.

C. Service Categories

This section displays four main service categories:

1. Home Services
2. Health
3. Bills & Top-ups
4. Education

Each category contains:

- Category Icon
- Category Name
- Short Description
- Explore Services Link

Purpose:
It helps users discover available services.

D. Provider Listing

This section displays available service providers.

It includes:

- Provider Search
- Service Filter
- Area Filter
- Provider Cards
- Provider Count

Purpose:
It helps users find suitable service providers.

E. Provider Profile

This section or page displays detailed information about a selected provider.

It may contain:

- Provider Name
- Profile Image
- Service Category
- Experience
- Rating
- Price Range
- Areas Served
- Book Now Button

Purpose:
It helps customers learn more about a provider before booking.

F. Booking Form

The Booking Form collects customer information.

It may contain:

- Customer Name
- Phone Number
- Area
- Service Selection
- Date
- Time Slot
- Notes
- Confirm Booking Button

Purpose:
It allows customers to submit service booking details.

G. My Bookings

This section displays customer bookings.

Booking statuses required by the project:

- Pending
- Confirmed
- Completed
- Cancelled

Purpose:
It helps customers view and manage their bookings.

H. Footer

The Footer is the last section of the website.

It contains:

- Website Information
- Quick Links
- Contact Information
- Copyright Information

Purpose:
It provides additional website information and navigation.

---

6. CSS Documentation

CSS stands for Cascading Style Sheets.

CSS is used to design the website and control its appearance.

Important CSS Properties and Their Uses

1. margin

Creates space outside an element.

2. padding

Creates space inside an element.

3. width

Sets the width of an element.

4. height

Sets the height of an element.

5. color

Changes the text color.

6. background

Sets the background color or image.

7. font-size

Changes the size of text.

8. font-family

Defines the font style.

9. font-weight

Controls the thickness of text.

10. text-align

Aligns text left, right or center.

11. display: flex

Arranges elements using a flexible layout.

12. justify-content

Controls the alignment of flex items along the main axis.

13. align-items

Aligns flex items along the cross axis.

14. display: grid

Creates a grid layout for cards and other elements.

15. grid-template-columns

Defines the number and size of grid columns.

16. gap

Creates space between items.

17. border

Adds a border around an element.

18. border-radius

Makes the corners rounded.

19. box-shadow

Adds shadow around an element.

20. position: sticky

Keeps an element visible while scrolling after reaching its sticky position.

21. top

Sets the top position of a positioned element.

22. z-index

Controls the stacking order of elements.

23. cursor: pointer

Changes the mouse cursor to a pointer.

24. transition

Creates smooth visual changes.

25. :hover

Applies styling when the mouse moves over an element.

26. object-fit: cover

Fits an image inside its container while preserving its proportions.

27. box-sizing: border-box

Includes padding and border in an element's specified width and height.

28. @media

Applies CSS rules according to screen size or device conditions.

---

7. CSS Layout Concepts

Flexbox

Flexbox is used to arrange elements in a row or column.

Example:
display: flex;
justify-content: space-between;
align-items: center;

Purpose:
It helps arrange the logo, navbar and buttons in one line.

CSS Grid

CSS Grid is used to create rows and columns.

Example:
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 20px;

Purpose:
It helps display four service category cards in a grid layout.






