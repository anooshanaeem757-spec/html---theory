# html---theory
A Curated collection of HTML theoretical concepts, definitions, and code examples for beginners and interview preparation. 
# HTML Theoretical Questions

## Q1. What is HTML and what is the difference between HTML and HTML5?

HTML is a markup language used to create webpages and structure content on the internet.

HTML5 is the latest version of HTML. It supports modern features like audio, video, semantic tags, and better browser support.

Example:
```html
<h1>Hello World</h1>
```
## Q2. What are semantic HTML tags? Why are they important?

Semantic tags describe the meaning of content clearly.

They help browsers and developers understand the webpage structure.

Example:

```html
<header>
<section>
<footer>
```
## Q3. What is the difference between div and span tags?

<div> is a block-level element while <span> is an inline element.

Example:

```html
<div>This is div</div>
<span>This is span</span>
inline element.</span>
```
##Q4. Purpose of DOCTYPE in HTML?

DOCTYPE tells the browser which HTML version is used.

Example

<!DOCTYPE html>


## Q5. Difference between id and class?
id is unique (one element only)
class can be used for multiple elements 

Example

<p id="unique">Hello</p>
<p class="text">Hello</p>
```
##Q6. How to create a form in HTML?

Forms are created using <form> tag.
Example

<form>
  <input type="text" placeholder="Name">
  <input type="email" placeholder="Email">
  <button>Submit</button>
</form>
```

## Q7. How do you create a form in HTML? Which input types are commonly used?

HTML forms are used to collect user data.

Common Input Types
text
email
password
radio
checkbox
submit
Example
<form>
  <input type="text" placeholder="Enter name">
  <input type="email" placeholder="Enter email">
  <input type="password" placeholder="Enter password">
  <input type="submit" value="Submit">
</form>
```
## Q8. What are meta tags in HTML and why are they used?

Meta tags provide information about the webpage to browsers and search engines.

Uses
SEO optimization
Character encoding
Responsive design
Example
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="HTML tutorial website">
``
##Q9. Explain the purpose of the alt attribute in the <img> tag.

The alt attribute provides alternative text for an image if the image cannot load. It also improves accessibility for screen readers.

Example
<img src="cat.jpg" alt="Cute white cat">
``
## Q10. How do you make an image clickable in HTML?

You can make an image clickable by placing it inside an <a> tag.

Example
<a href="https://example.com">
  <img src="image.jpg" alt="Example Image">
</a>
``
## Q11. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?
Format	Features
JPG	Good for photos, compressed
PNG	Supports transparency
SVG	Vector format, scalable
WebP	Modern format with better compression
Example
<img src="photo.webp" alt="WebP Image">
``
## Q12. What are semantic tags introduced in HTML5 such as <header>, <footer>, <section>, and <article>?

These tags provide meaningful structure to web pages.

Tags and Their Purpose
<header> → Top section of webpage
<footer> → Bottom section
<section> → Groups related content
<article> → Independent content block
Example
<header>
  <h1>My Website</h1>
</header>

<section>
  <article>
    <h2>Blog Post</h2>
  </article>
</section>

<footer>
  <p>Copyright 2025</p>
</footer>
``
## Q13. What is the difference between <script>, async, and defer in HTML?
<script>

Loads and runs JavaScript immediately.

async

Downloads script in parallel and runs it immediately after downloading.

defer

Downloads script in parallel but runs after HTML is fully loaded.

Example
<script src="app.js"></script>

<script async src="app.js"></script>

<script defer src="app.js"></script>
``
## Q14. How do you embed audio and video in HTML5?

HTML5 provides <audio> and <video> tags for multimedia.

Example
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<video controls width="400">
  <source src="movie.mp4" type="video/mp4">
</video>
``
## Q15. What is the difference between relative paths and absolute paths in HTML?
Relative Path

Points to a file relative to the current folder.

Absolute Path

Uses the full URL of the file.

Example
<!-- Relative Path -->
<img src="images/photo.jpg">

<!-- Absolute Path -->
<img src="https://example.com/photo.jpg">
``
## Q16. What are data attributes in HTML (data-*)? Where are they used?

Data attributes store custom information inside HTML elements.

Uses
Store extra data
Used with JavaScript
Useful for dynamic websites
Example
<button data-user="Ali">Click Me</button>
``
## Q17. What is the purpose of the viewport meta tag in responsive web design?

The viewport meta tag helps webpages adjust properly on different screen sizes.

Example
<meta name="viewport" content="width=device-width, initial-scale=1.0">
``
## Q18. How can you improve SEO using HTML?
Ways to Improve SEO
Use semantic HTML tags
Add proper headings
Use meta descriptions
Add alt text to images
Use meaningful titles
Example
<title>Learn HTML Basics</title>

<meta name="description" content="Complete HTML tutorial for beginners">
``
## Q19. What are accessibility best practices in HTML?

Accessibility makes websites usable for all users, including people with disabilities.

Best Practices
Use semantic tags
Add alt text to images
Use labels in forms
Maintain proper heading order
Ensure keyboard navigation
Example
<label for="email">Email</label>
<input type="email" id="email">
``
## Q20. What is the difference between <strong> vs <b> and <em> vs <i> tags?
Difference
Tag	Purpose
<strong>	Important text
<b>	Bold text only
<em>	Emphasized text
<i>	Italic text only
Example
<p><strong>Warning!</strong> Save your work.</p>

<p><b>Bold Text</b></p>

<p><em>Important Note</em></p>

<p><i>Italic Text</i></p>
