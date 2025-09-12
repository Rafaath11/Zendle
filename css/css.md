# Notes for Cascading Style Sheet:

- The main aspect of css is the box model - CSS views every element as a box (like a invisible box that is around a element).
- Block and Inline elements; Block elements take the full width of the page, Inline elements take the necessary width only!
  - sometimes we can see that when inline elements are nested inside of the block element they take the full widht of the page even though they are inline elements because, The block elements share their properties with the inline elements that are nested inside them!\
- **CSS Properties**:

  - Content:
    - Text that exists inside the box - Font Size, Font weight, Background Color, etc..
    - The "Box" Itself - width of the box, Border, margin, etc..
    - Layout - Flexbox, Grid, position, etc..
  - Css is larger than html! - look out for more resources like mdn docs.
  - **Theory** - mastering theory is key to understanding why elements are styled the way they are!
  - **Fiddly** - getting layouts to look how you intended across all devices can be challenging.

- **Text syling**:
  - Font weight ranges from 100 to 900; 100 being the lowest and 900 being the boldest.
  - 400 is normal(default for text), 500 is medium and 700 is bold(default for headings).
- **Font weight Guidance** :
  - Headings should be 500-900 and other text 300-400 (default=400)
  - text-decoration: underline blue dotted; - This is used to underline a text.
    - line-through,overline,underline(default for anchor elements),none(default for most elements).
    - Color values can be named hex, rgb and hsl.
    - we can add style of the line using dotted(style value).
    - double,dotted,wavy,solid(default value),dashed.
  - Rule of thumb - Use Text Decoration to remove anchor tags underline!
  - Insted of styling with text decoration it is more effective to style using color and font-weights!
    - Just like internet explored it is used to download chrome the main use of text-decoration in modern websites is to remove itself!
- **Font style** : The style of the font that is displayed on the screen when the website is live - font-style: italic;
  - Other properties(values) are normal, italic, oblique, oblique 10deg.
  - degrees are used to curve the text in the required deg, it can be subtle like 10 deg or more curved like 30 deg.
- **Text-transform**: This is used to transform the values into any case in the styling. Without worring about the type errors which have mistaken uppercase or lowercase.
  - text-transform: uppercase; - More values are none, uppercase, lowercase, capitalize!
- **Text-transform Guidance** - best to stick with sentence case = first letter of the first word in a sentence is uppercase. ex: The first letter is only capital rest is small!
  - Some studios and websites keep all the letters capital to show the product breaks the rules and is daring for change. This can impact the user to see it as bold statement!
- **List-style** - sets a style to the list! = list-style: disc;
- Some other styles for list are == none, disc(default for unordered list), circle, square, decimal(default for ordered list).
- **List style Guidance** - (_IMP_) Always set list-style to none when they are used for sturctural purpose.
  - WE CAN REMOVE THE DOTS FROM THE LIST WHEN WE ARE ADDING LINKS IN THE WEBSITE!
  - List is used for navigation, or keeping all the links together so that it can be structed accordingly in the webpage.
- **Text Spacing** :
  1. Text-align is the property used to align a text == text-align = center; Other values are left(default value), right, center and justify.
  2. Left align is considered easier to read for paragraphs of texts.
  3. Center alignment is often used for headings and shorted piece of text!
  4. Justfy makes every line in a paragraph takes up full width of the containing box - we can do this by nexting the text inside a div.
  - The text align varies for block elements and inline elements:
  1. for block elements - as the block elements occupies the whole width of the page it is free to move anywhere.
  2. The text align does not work in the inline elements as it does not have space to move until it is nested inside a block element such as the div.
- **Text-align Guidance**: Dont justify text, Long blocks of text should be left-aligned and do not center large blocks of text.
- **Lineheight** : line height sets height of text and is commonly used to set distance between multiple lines of text.
  - line height: 1.5; other values are unitless, percentage, pixels, ems.
  - Unitless that is written above is a number that multiplies the font size. Which is commonly used here.
- **Line-height Guidance:** - headings should be below 1.5 and regular text 1.5-2 to improve readability.
  - For many headings we use line height below 1.5 like 1.2 as the large text need some height not more whereas the paragraph text are given more line height like 1.6 or 1.7 which should range from 1.5 - 2.
- **Letter-Spacing:** - sets the horizontal space between the characters
  - letter-spacing: 8px; other properties are pixels(commonly used), percentages and ems.
  - No unitless values!
- **letter spacing guidance:**
  - We often apply a small negative px value to headings to improve readability.
- **Font-size**: sets the size of the text.
  - font-size: 16px;
  - Two types of values units are used here
    1. _Absoulte units_ - size is fixed and does not change in relation to parent elements.
    - px(commonly used), pt, in , cm, mm.
    - Think of the parent element as a balloon and the relative units as a wire which is tied around it, if we cannot inflate the balloon or it will be popped!
    2. _Relative units_ - size is based on the size of the parent element and adjusts propotionally to changes in the parent element.
    - %, em, rem, vh, vw
    - Think of the parent element as a ballon and the units that are using as a rubber band tied around it, if we inflate the balloon the rubber band also expands.
    - brief about pixels - 1:21:02.
- **Font-size guidance**: regular text should be 16px - 32px; Headings can be greater > 60px.
  - _Type Scale_ - can provide a structured hierarchy of font sizes to create visual consistency and limit choices.
  - Major 3rd and minor 3rd are best to use in the project as they are bold and subtle not too small or too large.
  - A scale factor is used to determine the hiearchy of the fonts in this type scale we use a scale factor of 1.25 that means =
    - When we have a value of 16px then we need to multiply it by 1.25 that will result in the next font size 20px and so on this continues.
    - 16 for anchor tags and 20px for paragrahps above 60 for headings and so on. The headings from above 60 - h1 and below that h2, below that h3 ... h6 and then p tags and then anchors, 12px for small texts in the footer.

<hr>

1. In the project it is best practice to set the font weight to the values required, here in this project i have set the font weights for heading - 700, p - 400, a - 400 which are default but i have mentioned it to later change the weight depending upon the project.
2. Always set text-decoration to none!
