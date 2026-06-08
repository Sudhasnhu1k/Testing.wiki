### 1. What is DOCTYPE HTML? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

The doctype in HTML is a declaration that tells a web browser which version of HTML a document is written in. It's also known as the document type declaration (DTD). It helps the browser render the page correctly by ensuring compatibility with the HTML standards.
* Ensures consistent rendering of web pages across different browsers.
* Prevents browsers from switching to "quirks mode" (an outdated rendering mode for older websites).
* Establishes a foundation for modern web development practices.

### 2. What are semantic elements in HTML5? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)
Semantic elements in HTML5 clearly describe their meaning and purpose to both developers and browsers. They indicate the role of the content enclosed within the tags. Non-semantic: <div> and <span> do not provide information about their content.
Semantic: <header>, <footer>, <article>, etc., explicitly define their purpose.

* header>: Represents the introductory section of a document or a section, usually containing navigation links or a logo.
* footer>: Contains footer information like copyright details, links, or contact info.
* article>: Represents self-contained content like a blog post or a news article.
* section>: Represents a group of related content with a common theme, often with a heading.
* nav>: Represents a section of the document intended for navigation links.
* aside>: Represents content related to the main content, such as sidebars, ads, or callouts.
* main>: Represents the primary content of a document.

* Advantages:

1. Improved Accessibility: Assistive technologies (e.g., screen readers) better understand the structure and purpose of content.
1. Enhanced SEO: Search engines can efficiently index content due to its explicit structure.
1. Improved Code Readability: Developers can easily identify the purpose of each section.

### 3. difference between block and inline elements? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)
<html>
<body>
<!--StartFragment--><p data-start="2499" data-end="2516"><strong data-start="2499" data-end="2514">Definition:</strong></p><ul data-start="2517" data-end="2709"><li data-start="2517" data-end="2614"><strong data-start="2519" data-end="2538">Block Elements:</strong> Always start on a new line and take up the full width of their container.</li><li data-start="2615" data-end="2709"><strong data-start="2617" data-end="2637">Inline Elements:</strong> Do not start on a new line and only take up as much width as necessary.</li></ul><p data-start="2711" data-end="2742"><strong data-start="2711" data-end="2742">Examples of block elements:</strong></p><ul data-start="2743" data-end="2908"><li data-start="2743" data-end="2785"><code data-start="2745" data-end="2752">&lt;div&gt;</code>: A container for other elements.</li><li data-start="2786" data-end="2818"><code data-start="2788" data-end="2793">&lt;p&gt;</code>: Represents a paragraph.</li><li data-start="2819" data-end="2856"><code data-start="2821" data-end="2834">&lt;h1&gt; - &lt;h6&gt;</code>: Represents headings.</li><li data-start="2857" data-end="2908"><code data-start="2859" data-end="2870">&lt;article&gt;</code>, <code data-start="2872" data-end="2883">&lt;section&gt;</code>, <code data-start="2885" data-end="2895">&lt;header&gt;</code>, <code data-start="2897" data-end="2907">&lt;footer&gt;</code>.</li></ul><p data-start="2910" data-end="2942"><strong data-start="2910" data-end="2942">Examples of inline elements:</strong></p><ul data-start="2943" data-end="3120"><li data-start="2943" data-end="2994"><code data-start="2945" data-end="2953">&lt;span&gt;</code>: A container for text or inline content.</li><li data-start="2995" data-end="3027"><code data-start="2997" data-end="3002">&lt;a&gt;</code>: Represents a hyperlink.</li><li data-start="3028" data-end="3066"><code data-start="3030" data-end="3037">&lt;img&gt;</code>: Represents an inline image.</li><li data-start="3067" data-end="3120"><code data-start="3069" data-end="3079">&lt;strong&gt;</code>, <code data-start="3081" data-end="3087">&lt;em&gt;</code>, <code data-start="3089" data-end="3094">&lt;b&gt;</code>, <code data-start="3096" data-end="3101">&lt;i&gt;</code>: For text styling.</li></ul>

<!--EndFragment-->
</body>
</html>
### 4. Datalist tag? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

The <datalist> tag is used to provide an autocomplete feature for input fields by defining a list of predefined options. It enhances the user experience by suggesting valid values.

### 5. difference between class and id attributes? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

* The class attribute is used to assign one or more class names to an element, which can be shared among multiple elements.
* The id attribute assigns a unique identifier to a single element.

### 6. Tag and Element Diff [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)
* Tag: A tag is a part of HTML syntax used to define elements. Tags are enclosed in angle brackets.
* Element: An element consists of a start tag, content, and an end tag. For example, <p>This is a paragraph.</p> is a paragraph element.

### 7. Attributes in HTML? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)
Attributes provide additional information about HTML elements. They are included within the opening tag and usually come in name-value pairs, like name=”value”.

For example, in <a href=”https://www.example.com”>Link</a>, href is an attribute specifying the URL of the link.

### 8. Data attributes in HTML? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

Data attributes in HTML are custom attributes that start with data- and allow you to store extra information on HTML elements. They are often used to embed custom data that can be accessed via JavaScript.

 `<div data-user-id="12345" data-role="admin">User Info</div>`

`const div = document.querySelector('div');`
`console.log(div.dataset.userId); // Outputs: 12345`
`console.log(div.dataset.role);   // Outputs: admin`

### 8. Margin and Padding? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

* Margin is used to create space around elements and padding is used to create space around elements inside the border.
* We can set the margin property to auto but we cannot set the padding property to auto.
* In Margin property we can allow negative or float number but in padding we cannot allow negative values.
* Margin and padding target all the 4 sides of the element. Margin and padding will work without the border property also. The difference will be more clear with the following example.

### 9. CSS Box Model? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

The CSS box model is a container that contains multiple properties including borders, margin, padding, and the content itself. It is used to create the design and layout of web pages. It can be used as a toolkit for customizing the layout of different elements. The web browser renders every element as a rectangular box according to the CSS box model.
Box-Model has multiple properties in CSS. 

* borders
* margins
* padding
* Content

### 10.  Display: none and visibility: hidden? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

Both of the property is quite useful in CSS. The visibility: “hidden”; property is used to specify whether an element is visible or not in a web document but the hidden elements take up space in the web document. The visibility is a property in CSS that specifies the visibility behavior of an element and display: “none” property is used to specify whether an element is exist or not on the website.

### 11. Z-index [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

The z-index property is used to displace elements on the z-axis i.e in or out of the screen. It is used to define the order of elements if they overlap with each other.

### 12. CSS flexbox? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

It is basically a layout model that provides an easy and clean way to arrange items within a container. Flexbox is different from the block model which is vertically biased and the inline which is horizontally biased.

Flexbox was created for small-scale layouts and there’s another standard called grids which are geared more towards larger-scale layouts, It works similar to the way to Twitter bootstrap grid system works. Flexbox is responsive and mobile-friendly. To start with flexbox firstly create a flex container. To create a flex container set the display property to flex.

![image](https://github.com/user-attachments/assets/3197e757-3e66-45d0-a3aa-77c63d518071)
![image](https://github.com/user-attachments/assets/4f958b6a-4058-4a11-a965-70b9a3474b70)
![image](https://github.com/user-attachments/assets/c8ab5af8-156e-428b-a438-659c82afc1bc)


### 13. flexbox and grid? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

 Dimensionality and Flexibility:

 * Flexbox offers greater control over alignment and space distribution between items. Being one-dimensional, Flexbox only deals with either columns or rows.
8 The grid has two-dimension layout capabilities which allow flexible widths as a unit of length. This compensates for the limitations in Flex.
 
Alignment:

* Flex Direction allows developers to align elements vertically or horizontally, which is used when developers create and reverse rows or columns.
* CSS Grid deploys fractional measure units for grid fluidity and auto-keyword functionality to automatically adjust columns or rows.

 Item Management

* Flex Container is the parent element while Flex Item represents the children. The Flex Container can ensure balanced representation by adjusting item dimensions. This allows developers to design for fluctuating screen sizes.
* Grid supports both implicit and explicit content placement. Its inbuilt automation allows it to automatically extend line items and copy values into the new creation from the preceding item.

### 14. @keframes used for? [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

Keyframes are the foundations with the help of which CSS Animations works. They define the display of the animation at the respective stages of its whole duration. For example: In the following code, the paragraph changes its color with time. At 0% completion, it is red, at 50% completion it is of orange color and at full completion i.e. at 100%, it is brown.

### 15. Relative, Absolute  [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

Static: The default value. Elements are positioned according to the normal flow of the document and are not affected by top, bottom, left, or right properties.

Relative: The element remains in the normal flow, but its final position is offset relative to its original position. Other elements on the page behave as if the element were still in its original location, so the offset might cause it to overlap other content.

Absolute: The element is removed entirely from the normal document flow. It is then positioned relative to its nearest positioned ancestor (an ancestor with a position other than static). If no positioned ancestor exists, it is positioned relative to the initial containing block (the viewport). The space the element would have occupied is closed up, and surrounding elements flow as if it were not there.

Fixed: This value is similar to absolute, but the element is always positioned relative to the browser's viewport. It stays in the same place on the screen even when the user scrolls the page. This is often used for persistent headers or footers.

### 16. SOLID Principle  [^](https://github.com/Sudhasnhu1k/Testing/wiki/HTML#wiki-pages-box)

SOLID Principles

SOLID is a set of five object-oriented design principles that help developers write clean, maintainable, and scalable code.

SOLID principles make applications easier to maintain, test, and scale.

S- Single Responsibility Principle (SRP)

A class or component should have only one reason to change.

Example (Frontend): A component should either handle UI rendering or business logic not both.

0 Open/Closed Principle (OCP)

Code should be open for extension but closed for modification.

We should be able to add new features without modifying existing tested code.

L- Liskov Substitution Principle (LSP)

A derived class should be replaceable for its base class without breaking functionality.

I Interface Segregation. Principle (ISP)

Avoid large, general-purpose interfaces. Instead, we should use small, specific ones.

D Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.

In Angular, this is commonly achieved using Dependency Injection.
