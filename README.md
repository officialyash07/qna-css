<link rel="stylesheet" href="./style.css">

# SECTION 1 – CSS BASICS (Fundamentals)

1.  What is CSS?

    CSS (Cascading Style Sheets) is a stylesheet language used to control the look and layout of HTML elements on a webpage.

    ```css
    p {
        color: white;
        background-color: black;
    }
    ```

    Explanation:
    HTML structures the content, CSS defines how it looks — colors, sizes, spacing, and layout.

2.  What are the different types of CSS?

    **Inline CSS** – Inside the HTML element.

    **Internal CSS** – Inside `<style>` in `<head>`.

    **External CSS** – Linked using a .css file.

    **Inline**

    ```html
    <p style="color:red;">Hello</p>
    ```

    **Internal**

    ```html
    <style>
        p {
            color: blue;
        }
    </style>
    ```

    **External**

    ```html
    <link rel="stylesheet" href="style.css" />
    ```

3.  What is the Box Model in CSS?

    Every HTML element is considered a box consisting of:

    **content → padding → border → margin**

    ```css
    div {
        width: 200px;
        padding: 10px;
        border: 2px solid black;
        margin: 20px;
    }
    ```

    Explanation:
    The total space taken = width + padding + border + margin.
    Understanding this is crucial for layout control.

4.  What are selectors in CSS?

    Selectors are patterns used to select and style HTML elements.

    **Examples:**

    **| Universal |**

    ```css
    * {
        margin: 0;
    }
    ```

    **| Element |**

    ```css
    h1 {
        color: red;
    }
    ```

    **| Class |**

    ```css
    .box {
        padding: 10px;
    }
    ```

    **| ID |**

    ```css
    #main {
        background: yellow;
    }
    ```

    **| Attribute |**

    ```css
    input[type="text"] {
        border: 1px solid #ccc;
    }
    ```

5.  Explain the difference between `class` and `id`.

    `class`: reusable, can apply to multiple elements.

    `id`: unique, used for one element only.

    ```css
    #header {
        background: black;
    }

    .title {
        font-size: 20px;
    }
    ```

6.  What is the difference between relative, absolute, fixed, and sticky positioning?

    ```css
    .relative {
        position: relative;
        top: 20px;
    }
    .absolute {
        position: absolute;
        top: 10px;
        left: 10px;
    }
    .fixed {
        position: fixed;
        top: 0;
    }
    .sticky {
        position: sticky;
        top: 0;
    }
    ```

Explanation:

`relative` – Moves relative to its normal position.

`absolute` – Positioned relative to nearest positioned ancestor.

`fixed` – Fixed to viewport, doesn’t move on scroll.

`sticky` – Behaves like relative until scroll reaches a threshold, then sticks.

7. What is `z-index`?

    It defines the stacking order of elements. Elements with a higher z-index appear above those with a lower one.

    ```css
    .modal {
        position: absolute;
        z-index: 1000;
    }
    ```

8. Difference between `display: none;` and `visibility: hidden;`

    `display: none;` removes element from layout flow.

    `visibility: hidden;` hides it but keeps its space.

9. What is specificity in CSS?

    Specificity determines which CSS rule takes precedence when multiple rules target the same element.

    Specificity hierarchy:
    Inline > ID > Class > Element

10. What are pseudo-classes and pseudo-elements?

    Pseudo-classes target states, pseudo-elements target parts of an element.

    **pseudo-class**

    ```css
    a:hover {
        color: red;
    }
    ```

    **pseudo-element**

    ```css
    p::first-line {
        font-weight: bold;
    }
    ```

# SECTION 2 – INTERMEDIATE CSS

11. What are combinators in CSS?

    They define relationships between selectors.

    ```css
    /*descendant*/
    div p {
        color: red;
    }

    /*child*/
    div > p {
        color: blue;
    }

    /*adjacent sibling*/
    div + p {
        color: green;
    }

    /*general sibling*/
    div ~ p {
        color: purple;
    }
    ```

12. Explain Flexbox.

    Flexbox makes it easy to align, distribute, and order items within a container.

    ```css
    .container {
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    ```

    Explanation:
    It works on a one-dimensional axis (row or column) for alignment and spacing.

13. What are CSS Grid layouts?

    Grid provides two-dimensional control for layout.

    ```css
    .grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 10px;
    }
    ```

    Explanation:
    You can define rows and columns explicitly — perfect for full-page layouts.

14. What are media queries?

    Media queries make layouts responsive based on device width/height.

    ```css
    @media (max-width: 600px) {
        body {
            background: pink;
        }
    }
    ```

15. What are CSS variables?

    They allow reusable values with -- syntax.

    ```css
    :root {
        --main-color: #3498db;
    }

    h1 {
        color: var(--main-color);
    }
    ```

16. Explain `em`, `rem`, and `px`.

    `px`: absolute pixel value.

    `em`: relative to parent font size.

    `rem`: relative to root font size.

17. What are transitions and animations in CSS?

    **Transitions:**

    ```css
    button {
        transition: background 0.3s ease;
    }
    button:hover {
        background: red;
    }
    ```

    **Animations:**

    ```css
    @keyframes slide {
        from {
            transform: translateX(0);
        }
        to {
            transform: translateX(100px);
        }
    }
    div {
        animation: slide 2s infinite alternate;
    }
    ```

18. What is the difference between overflow: hidden; and clip-path?

    `overflow` : hidden hides anything outside the element’s box.

    `clip-path` defines a visible region of an element.

19. Explain calc().

    Allows dynamic calculations in CSS.

    ```css
    div {
        width: calc(100% - 50px);
    }
    ```

20. Explain how `min-width`, `max-width` work.

    They define boundaries for element resizing and are crucial for responsive design.

# SECTION 3 – ADVANCED CSS

21. What is BEM methodology?

    BEM stands for Block-Element-Modifier, a naming convention for CSS classes.

    ```css
    .card__title--highlight {
        color: red;
    }
    ```

    Keeps CSS modular and maintainable.

22. Explain `reflow` and `repaint`.

    `Reflow` : recalculates layout.

    `Repaint` : redraws elements visually.

    Minimize them for better performance (e.g., by reducing DOM changes).

23. What are CSS preprocessors?

    Languages like SASS or LESS that extend CSS with variables, nesting, and functions.

    ```css
    $primary: #3498db;
    button {
        background: $primary;
    }
    ```

24. How do you optimize CSS for performance?

    1. Minify and combine files.

    2. Remove unused CSS.

    3. Use efficient selectors.

    4. Use critical CSS loading.

25. Explain `responsive` vs `adaptive` design.

    `Responsive` : adjusts fluidly to screen size.

    `Adaptive` : uses fixed breakpoints for different screens.

26. Difference between `Flexbox` and `Grid`?

    `Flexbox` → 1D (row/column)

    `Grid` → 2D (rows + columns)

27. What is object-fit?

    Used to define how images fit inside containers.

    ```css
    img {
        object-fit: cover;
    }
    ```

28. How do you create a triangle using CSS?

    ```css
    .triangle {
        width: 0;
        height: 0;
        border-left: 50px solid transparent;
        border-right: 50px solid transparent;
        border-bottom: 100px solid red;
    }
    ```

29. Explain CSS filters.

    They apply graphical effects like blur or brightness.

    ```css
    img {
        filter: grayscale(100%);
    }
    ```

30. What is the difference between `::before` and `::after`?

    They add content before or after an element.

    ```css
    button::before {
        content: "★";
    }
    ```

# SECTION 4 – PRACTICAL TASKS

31. Center a div horizontally and vertically.

    ```css
    .container {
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }
    ```

32. Create a responsive 3-column layout using Flexbox.

    ```css
    .container {
        display: flex;
        flex-wrap: wrap;
    }
    .box {
        flex: 1 1 33%;
    }
    @media (max-width: 768px) {
        .box {
            flex: 1 1 100%;
        }
    }
    ```

33. Make a sticky navbar.

    ```css
    nav {
        position: sticky;
        top: 0;
        background: #333;
    }
    ```

34. Create a hover effect button.

    ```css
    button {
        background: #3498db;
        transition: 0.3s;
    }
    button:hover {
        background: #2980b9;
    }
    ```

35. Create a circular image.

    ```css
    img {
        width: 100px;
        height: 100px;
        border-radius: 50%;
    }
    ```

36. Build a grid photo gallery.

    ```css
    .gallery {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
        gap: 10px;
    }
    ```

37. Animate a loading spinner.

    ```css
    .loader {
        border: 4px solid #ccc;
        border-top: 4px solid #333;
        border-radius: 50%;
        width: 40px;
        height: 40px;
        animation: spin 1s linear infinite;
    }
    @keyframes spin {
        to {
            transform: rotate(360deg);
        }
    }
    ```

38. Responsive typography.

    ```css
    h1 {
        font-size: clamp(1.5rem, 5vw, 3rem);
    }
    ```

# QUICK REVISION SHEET

**Box Model** :
content → padding → border → margin

**Positioning**:
static | relative | absolute | fixed | sticky

**Display**:
block | inline | inline-block | flex | grid

**Selectors**:
element | class | id | attribute | pseudo

**Units**:
px | % | em | rem | vw | vh

**Responsive**:
@media (max-width: value)

**Flexbox**:
display:flex; justify-content; align-items;

**Grid**:
display:grid; grid-template-columns;

**Animation**:
@keyframes, animation, transition

**Optimization**:
Minify, lazy load, remove unused CSS

**BEM**:
.block\_\_element--modifier

# CSS Practice Resources & Interview Question Links

## 1. CSS Practice & Coding Playgrounds

### CodePen

Practice CSS by building live projects and animations.

Great for Flexbox, Grid, and hover effect challenges.

Many interviewers love when candidates showcase CodePen demos.

### CSSBattle

Fun, gamified way to practice your CSS skills.

Recreate designs using the shortest possible CSS.

Tests your deep understanding of positioning and shapes.

### Frontend Mentor

Offers real-world challenges with mockups.

Great for portfolio-quality practice.

Includes HTML + CSS + JS tasks with responsive design.

### Flexbox Froggy

Interactive game to learn Flexbox layout concepts.

### Grid Garden

Fun game for learning CSS Grid properties through farming tasks.

## 2. CSS Interview Questions & Quizzes

### InterviewBit – CSS Interview Questions

Comprehensive question bank (basic → advanced).

Covers box model, flexbox, grid, and performance optimization.

### GeeksforGeeks – CSS Interview Questions

Detailed explanations and examples.

Ideal for 0–3 years experience candidates.

### W3Schools – CSS Exercises

Beginner-friendly exercises and interactive code challenges.

### TutorialsTeacher – CSS Interview Q&A

Focuses on conceptual and syntax-based interview questions.

## 3. CSS Challenge & Portfolio Practice

### DevChallenges.io

Full frontend projects to practice responsive CSS.

Great for showcasing in a portfolio.

### FrontendPractice.com

Real website clones (Netflix, Slack, etc.) for CSS layout practice.

Ideal to prepare for practical interview rounds.

### 100 Days CSS Challenge

Daily design challenges to master advanced CSS transitions, grids, and animations.

### LeetCode Frontend (CSS Focused)

Some CSS-specific layout and DOM manipulation tasks.

## 4. In-Depth Learning Resources

### MDN Web Docs – CSS Guide

The official CSS documentation.

Essential for deep understanding of modern CSS.

### CSS-Tricks

Articles and tutorials for intermediate & advanced developers.

Real-world snippets for interview problem-solving.

### Smashing Magazine – CSS Articles

Professional insights into CSS architecture, performance, and responsive techniques.

### Kevin Powell’s YouTube Channel

Fantastic free tutorials on mastering modern CSS and animations.

### Web.Dev – CSS Learning Path

From Google Developers — covers best practices and performance-focused CSS design.
