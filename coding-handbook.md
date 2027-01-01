# ☁️ Melly's Coding Handbook

*A little reference guide for building Melly Likes Clouds.*

This is my personal collection of code snippets, explanations, and things I've learned while creating my website.

I don't need to memorize everything. I can come back here whenever I need a reminder.

---

# 1. Understanding website files

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `style.css` | Website appearance and styling |
| `journal.md` | My development journal |
| `coding-handbook.md` | My coding reference |
| `entry-2027-01-01.html` | An individual diary entry |

**HTML** builds the structure.

**CSS** controls the appearance.

---

# 2. HTML — Building blocks

HTML elements usually have an opening tag and a closing tag.

Example:

`<p>This is a paragraph.</p>`

| Code | Purpose |
|---|---|
| `<h1></h1>` | Main page heading |
| `<h2></h2>` | Section heading |
| `<h3></h3>` | Smaller heading |
| `<p></p>` | Paragraph |
| `<strong></strong>` | Bold importance |
| `<em></em>` | Emphasis / italics |
| `<a href=""></a>` | Link |
| `<img src="" alt="">` | Image |
| `<section></section>` | Groups related content |
| `<article></article>` | Individual entry or article |
| `<header></header>` | Introductory area |
| `<footer></footer>` | Bottom of a page |
| `<hr>` | Horizontal divider |
| `<br>` | Line break |
| `<ul></ul>` | Unordered list |
| `<ol></ol>` | Numbered list |
| `<li></li>` | List item |
| `<div></div>` | General-purpose container |

## Useful HTML examples

### A heading and paragraph

`<h2>Currently curious about...</h2>`

`<p>I've been learning about plants.</p>`

### A link to another page

`<a href="index.html">Back home</a>`

### An image

`<img src="images/clouds.jpg" alt="Clouds in the afternoon sky">`

### A list

`<ul>`
`  <li>Plants</li>`
`  <li>Books</li>`
`  <li>Clouds</li>`
`</ul>`

---

# 3. CSS — Styling the website

CSS follows this general pattern:

`selector { property: value; }`

For example:

`h1 { color: green; }`

This tells the browser to make the text inside h1 headings green.

| Property | What it changes |
|---|---|
| `color` | Text color |
| `background-color` | Background color |
| `font-size` | Text size |
| `font-family` | Font style |
| `font-weight` | Thickness of text |
| `font-style` | Normal or italic |
| `text-align` | Text alignment |
| `letter-spacing` | Space between letters |
| `line-height` | Space between text lines |
| `margin` | Outside spacing |
| `padding` | Inside spacing |
| `border` | Border around an element |
| `border-radius` | Rounded corners |
| `box-shadow` | Shadow effect |
| `max-width` | Maximum width |
| `width` | Element width |

## CSS examples

### Change text color

`h1 { color: #283629; }`

### Change background

`body { background-color: #d8c8ad; }`

### Add spacing

`main { padding: 30px; }`

### Add a border

`main { border: 1px solid #a88d72; }`

### Round corners

`main { border-radius: 5px; }`

### Center text

`text-align: center;`

---

# 4. Understanding selectors

Selectors tell CSS which HTML elements to style.

| Selector | Meaning |
|---|---|
| `p` | All paragraph elements |
| `h1` | All main headings |
| `.entry-preview` | Elements with this class |
| `#main-content` | Element with this ID |
| `body` | The entire page body |
| `a:hover` | A link when hovered over |

**Important:** A period means class.

Example:

HTML: `<section class="welcome-note">`

CSS: `.welcome-note { ... }`

The names must match.

---

# 5. Colors and reusable variables

We can define colors once and reuse them throughout the stylesheet.

Example from my website:

` :root {`
`    --forest: #283629;`
`    --walnut: #514034;`
`    --parchment: #d8c8ad;`
`    --rose: #c58f91;`
`    --plum: #292326;`
`    --ink: #302b27;`
`}`

Then use them like this:

`h1 { color: var(--forest); }`

`body { color: var(--ink); }`

This means I can change a color in one place and update everything that uses that variable.

---

# 6. Connecting pages

To link to another page in the same website:

`<a href="entry-2027-01-01.html">Read entry</a>`

To return to the homepage:

`<a href="index.html">Back to the cabinet</a>`

The filename inside `href` must match the actual file name.

---

# 7. Adding photographs

A simple image:

`<img src="images/my-photo.jpg" alt="Description of the photo">`

The `src` tells the browser where the image is.

The `alt` describes the image for accessibility and when the image cannot load.

We can eventually organize images in an `images` folder.

---

# 8. Reusable diary entry structure

This is a basic template for future entries:

`<article class="entry-preview">`

`    <p class="entry-date">January 1, 2027 · PERSONAL NOTES</p>`

`    <h3>A little beginning</h3>`

`    <p>Write your thoughts here.</p>`

`    <a href="entry-2027-01-01.html">Read entry</a>`

`</article>`

I can reuse this structure and change the date, title, text, and link.

---

# 9. Responsive design

Responsive design helps a website adapt to different screen sizes.

Example:

`@media (max-width: 600px) {`

`    main { padding: 20px; }`

`}`

This tells the browser to use smaller padding when the screen is 600 pixels wide or less.

---

# 10. Useful reminders

- HTML creates structure; CSS creates appearance.
- A class starts with a period in CSS.
- An ID starts with a hashtag in CSS.
- Opening and closing tags need to match.
- File names and links must match exactly.
- CSS rules can override earlier rules if they target the same element.
- Save and commit changes in GitHub to publish them.
- You can experiment without needing to understand everything immediately.

---

# 11. My learning log

As I learn, I'll add new concepts here.

| Date | What I learned |
|---|---|
| January 1, 2027 | Created my first homepage and stylesheet. |
| January 1, 2027 | Created my first separate diary entry. |
| | |

**Reminder to myself:**

I am allowed to learn slowly, make mistakes, experiment, and change my mind. This website is a record of my progress, not a test of how much I already know.
