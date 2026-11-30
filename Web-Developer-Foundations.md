# Web Developer Studies

### A Complete Guide to Web Development Fundamentals — Compiled from Personal Study Notes

## Index

- Chapter I – The Internet
- Chapter II – The Work Environment and HTML Foundations
- Chapter III – HTML Forms
- Chapter IV – The Structure of a Website
- Chapter V – CSS
- Chapter VI – Flexbox
- Chapter VII – CSS Grid
- Chapter VIII – What Is JavaScript?
- Chapter IX – Variables and Operators
- Chapter X – Data Types
- Chapter XI – Classes, Objects and Strings
- Chapter XII – Comparisons and Conditionals
- Chapter XIII – JavaScript Developer Tools
- Chapter XIV – Function Basics
- Chapter XV – Events vs Properties in JavaScript
- Chapter XVI – Important Function Info
- Chapter XVII – JavaScript Call Stack
- Chapter XVIII – Problem Solving
- Chapter XIX – Understanding Errors
- Chapter XX – Clean Code
- Chapter XXI – Loops
- Chapter XXII – Arrays in JavaScript
- Chapter XXIII – Array Methods in JavaScript
- Chapter XXIV – DOM Manipulation and Events in JavaScript
- Chapter XXV – JavaScript Objects in Depth

---

# Chapter I – The Internet

## How the Internet works

The Internet is a vast network of computers that communicate with one another. To communicate, two computers need to be connected either physically or wirelessly.

Connecting a large number of computers together can be difficult because it requires too many cables. To solve this problem, each computer can be connected to a small network switch. This switch has only one job: it forwards messages to their intended destination. To distinguish between computers, the switch uses MAC addresses, much like a courier delivering a package to the right address. In this case, every Wi-Fi or Ethernet interface has its own MAC address. Switches can also be interconnected, allowing the network to grow much larger. But if you connected ten billion computers to this network, each switch would need to remember up to ten billion MAC addresses.

When an address has been deleted due to inactivity or another malfunction, switches must broadcast the message to all computers on the local network. As the network grows, it becomes increasingly costly to keep track of individual devices and find unknown recipients. The key problem is that our addresses have no hierarchy and no structure—they are just raw addresses. And that's when routers step in.

We divide computers into separate local networks and connect these networks using a device called a router. It uses a different kind of address, an IP address, which is a 4-number sequence like 142.250.190.78. Unlike MAC addresses, which are "fingerprints", IP addresses are "street addresses" and are assigned when a computer connects to a network, identified in the IP address by a shared prefix. A router can therefore store forwarding instructions for a whole group of addresses (e.g., "forward to this router whenever the IP address starts with 142.250") without learning the location of every individual computer in that group. IP and MAC addresses work together for better long-distance and local connectivity. Such a network comes very close to what we call the Internet.

We just need the physical medium (cables) to connect all these routers.

Luckily, such an infrastructure already existed prior to the Internet: the telephone network. To connect our network to the telephone infrastructure, we need a special piece of equipment called a modem. This modem turns the information from our network into information manageable by the telephone infrastructure and vice versa.

The next step is to send the messages from our network to the network we want to reach. To do that, we connect our network to an Internet Service Provider (ISP). An ISP is a company that manages routers, all linked together around the world with fiber-optic cables. The Internet consists of this whole infrastructure of networks.

## Domain names (DNS)

DNS names are aliases for IP addresses, such as google.com for 142.250.190.78.

## Internet and the web

The difference between the web and the internet is that while the internet is an infrastructure, the web is a service built on top of it, where some computers (web servers) can send messages intelligible to web browsers.

## Intranets and Extranets

Intranets are private networks that are restricted to members of a particular organization, used to provide a portal to securely access shared resources, collaborate and communicate. Extranets are very similar to Intranets, except they open all or part of a private network to allow sharing and collaboration with other organizations.

## Web page

A document that can be displayed in a web browser, often called "pages".

It can provide:

- **Style information** – the look;
- **Scripts** – the interactivity of the page;
- **Media** – images, video, sounds.

A web page has its unique URL, or web address, to access the page. A URL is basically HTTP + DNS + path.

## Web site

A collection of web pages grouped all together into a single unit, a "site". This collection of web pages shares the same domain name (DNS).

## Web server

A computer that hosts a website on the internet. All the web pages and their associated files are on the server; it can host multiple websites and share them between many computers at the same time.

## Web service

Software that responds to requests over the Internet to provide data.

## Search engine

A web service that helps you find other websites, pages, or other information.

## Clients and servers

Computers connected to the internet act as clients and servers.

Clients are typical internet users' devices, such as PCs or smartphones, that use software (like a browser) for data exchange. Servers are computers that store data and host services (or applications) to share information with clients.

Data exchange is possible when the following are in place:

1. **Internet connection:** The physical link required to transmit data.
2. **TCP/IP:** Transmission Control Protocol and Internet Protocol. These communication protocols define how data should be transmitted.
3. **DNS:** Domain Name System. The browser finds the IP address of the site by "translating" the domain name so it understands which IP address to send HTTP messages to.
4. **HTTP:** Hypertext Transfer Protocol. An application protocol that defines a language between clients and servers to communicate with each other.

Website files usually consist of:

- **Code:** HTML, CSS, and JavaScript.
- **Assets:** Documents, images, videos, etc.

## So how does the web work?

1. You type a web address in your browser (DNS). The browser, through DNS, finds the IP of the server where the website works and sends an HTTP request message to ask for a copy of the site to be sent to the client. This exchange works using TCP/IP. Such requests are made using a technology called HTTP (Hypertext Transfer Protocol), which uses a language of verbs (GET) to describe what should happen.
2. If the server approves the client's request, it sends a "200 OK" message with all the data and files, which are divided into small chunks called packets. Typically, there is more than one request, occurring one after another.
3. The browser assembles all the chunks and shows the site to you. When all of the resources have been requested, the web browser parses and renders them as required before displaying the result to the user.

### Packets

**Packets** are small parts of data that contain:

- **Header:** IP address of the client and the server, total number of packets, protocol.
- **Payload:** The actual requested data.

### HTTP

**HTTP** (Hypertext Transfer Protocol) is a simple language used to send requests; typically we use GET:

**Request:**

```http
GET /en-US/ HTTP/2
Host: developer.mozilla.org
```

**Response:**

```http
HTTP/2 200
date: Tue, 11 Feb 2025 11:13:30 GMT
expires: Tue, 11 Feb 2025 11:40:01 GMT
server: Google frontend
last-modified: Tue, 11 Feb 2025 00:49:32 GMT
ETag: "65f26b7f6463e2347f4e5a7a2adcee54"
content-length: 45227
content-type: text/html

<!doctype html> ... (the 45227 bytes of the requested web page HTML)
```

- `HTTP/2 200`: version of HTTP and status code;
- `date`, `expires`, etc.: HTTP headers, extra information;
- `<!doctype html>`: the body, which contains the web page.

### Status codes

Status codes are used to understand the server's responses:

- `200`: OK.
- `301`: The content has been moved.
- `400`: The server can't process the request; there could be errors.
- `403`: The server doesn't give the user permission to enter.
- `503`: Maintenance.

---

# Chapter II – The Work Environment and HTML Foundations

## Operating system (OS)

An **operating system (OS)** is **the core system software that manages a computer's hardware and software resources**, acting as an essential bridge between the user, applications, and physical device components. Most web servers run on a Linux environment, in particular the Ubuntu distro (Linux distribution). It is recommended to use the Ubuntu environment for web development. If you are using another OS, you should be aware that some of the instructions in this guide could be different.

## Text editor

A text editor is used to write text. For coding there are multiple recommended text editors, like Visual Studio Code. It includes many tools to write better and cleaner code. For this guide we are using VSCode.

## Command line (or Command Line Interface / CLI)

Humans and computers commonly interact through screen interfaces, better called **graphical user interfaces (GUI)**. With a GUI, we give instructions by clicking a mouse and using menu-driven interaction. While it is simpler and more intuitive to learn, this way scales very poorly for bigger tasks.

A **command line** is a text-based screen where you type text commands to tell your computer's operating system what to do, instead of clicking with a mouse. A shell is a particular program that lets you type commands:

- `ls`: Lists all files and folders in your current directory.
- `cd [folder]`: Changes your current directory (moves into a folder).
- `cd ..`: Moves up from the current directory.
- `pwd`: Shows the path of the directory you are currently in.
- `mkdir [name]`: Creates a new folder.
- `rm [file]`: Deletes a file.
- `cp [source] [dest]`: Copies a file or folder from one place to another.
- `mv [source] [dest]`: Moves or renames a file or folder.
- `cat [file]`: Displays the text content of a file on the screen.

## Version control system

Version control is a system that keeps track of every change to your files. It allows you to revert selected or all files back to a previous state, and vice versa. There are three types:

- **Local version control system:** Your PC with every snapshot of every version of the project. If your PC goes down, the project is lost.
- **Centralized version control system:** A number of computers connected to a single server that contains all the snapshot versions. If the server goes down, goodbye project.
- **Distributed version control system:** Every computer involved in the project shares information and has a copy with all the versions and files.

## Git

Git is the most used version control system; it contains all of your saved text files and different versions of your saves, keeping a historical record of each save. Then you can use your saved projects and publish them online on GitHub to share and collaborate with other developers. So GitHub essentially becomes your personal portfolio.

## HTML foundations

Hypertext Markup Language defines the structure and content of webpages: paragraphs, headings, lists, images, links.

### Creating the HTML file

First of all we need to create the directory of your project to work with.

Make a new folder with the name of your project; within that folder, create a new file and name it **index.html** (web servers by default look for an index.html for the homepage).

Open your text editor (VSCode is recommended), and start from the first line.

### Boilerplate

Every HTML document starts with the boilerplate, the same basic structure that needs to be in place before anything useful can be done.

#### `<!DOCTYPE html>`

A new webpage starts with a doctype declaration, an instruction for the browser that declares which version of HTML it should use to render the document: `<!DOCTYPE html>`. Its purpose is mostly to prevent the browser from switching into "quirks mode", an old rendering mode kept for backward compatibility with older pages: your site would probably still work without this instruction, but it might be displayed inconsistently. It does not have a closing tag.

#### `<html>`

Right below the `<!DOCTYPE html>` instruction we should write `<html lang="en">` with the closing tag `</html>`; everything else about our site goes into this element. This element represents the HTML document that the browser is going to read and show to the clients. The `lang="en"` attribute that we put inside `<html>` represents the language chosen for the page.

#### `<head>`

In the `<html>` element we should include a `<head>` element. The head element is where we put all of the meta information about our website, required to render correctly in the browser, that is not visible in our web page.

#### `<meta>` – Metadata

Metadata is data (information) about data. In the `<head>` element we put `<meta>` tags that are typically used to specify the character set, page description, keywords, author of the document and viewport settings. One of the most important pieces of data that we are going to write is the charset attribute: ***`<meta charset="UTF-8">`***. This is needed to process special symbols and characters from different languages correctly.

There are many important pieces of metadata that you will be adding to your website, one of them is `<meta name>`, where you need to specify the **content** of that data. For example:

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="A short description of the page" />
</head>
```

- **viewport:** tells the browser how to show your page on a mobile device;
- **description:** the text that is shown below your title on a web search engine, like Google;
- **author:** the author of the page;
- **favicon:** a small image displayed next to the page title in the browser tab (it is added with a `<link rel="icon">` element rather than a `<meta>` tag).

Another `<meta>` example: if we want to add a preview of our website on another website, we could use the Open Graph protocol:

```html
<meta property="og:title" content="The Rock" />
<meta property="og:type" content="video.movie" />
<meta property="og:url" content="https://www.imdb.com/title/tt0117500/" />
<meta property="og:image" content="https://ia.media-imdb.com/images/rock.jpg" />
```

#### `<title>` – Browser tab title

In the head element we should add the `<title>My First site</title>` element, used to give the webpages a human-readable title which is displayed in our browser tab.

#### `<body>`

The final element to complete our boilerplate is the `<body>`; it is where all the content that will be displayed to users goes – text, images, lists, links, etc. This element goes in the `<html>` element (**NOT** in the `<head>` element).

The final boilerplate could look like this:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="title" content="My page">
    <meta name="description" content="My first website!">
    <meta name="author" content="Leonid Svetlov">
    <title>Recipes</title>
  </head>

  <body>
  </body>
</html>
```

It is good practice to maintain consistent indentation between nested elements.

### Elements / tags

An HTML element is defined by a start tag, some content, and an end tag.

The HTML element is everything from the start tag to the end tag:

```html
<tagname>Content goes here...</tagname>
```

Most content on the web is text-based, so you will find yourself needing to work with HTML text elements quite a bit. We have different types of elements that can customize your text, like:

- `<p>` paragraphs;
- `<h1>` to `<h6>` headings (from the biggest to the smallest);
- `<strong>` bold element;
- `<br>` breaks the text onto a new line;
- `<em>` italic; etc.

### Boxes

In modern web development, web pages are conceptually built using a system of nested **boxes or containers** like `<div>` and `<span>`. These containers structure and organize all visual elements on the page, from text and images to videos and interactive components.

### Semantic tags

Semantic tags describe the *meaning* of the content they wrap, not just how it looks. Browsers, search engines, and screen readers use them to understand the structure of a page. An HTML document becomes more readable using semantic tags.

The main ones are:

1. `<header>`: introductory content or navigation links at the top of a page or section;
2. `<nav>`: a block of navigation links;
3. `<main>`: the main content of the page (only one per page);
4. `<section>`: a thematic group of content, usually with a heading;
5. `<article>`: a self-contained piece of content that makes sense on its own, like a blog post;
6. `<aside>`: side content related to the main content, like a sidebar;
7. `<footer>`: closing content at the bottom of a page or section, like copyright info or links;
8. `<figure>`: illustration, diagram, photo, blockquote.

### Lists

To write a list of content we have these options:

**Unordered lists** (`<ul>`):

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

**Ordered lists** (`<ol>`):

```html
<ol>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ol>
```

### Attributes

An attribute gives additional information to an HTML element and always goes in the opening tag. An attribute is usually made up of two parts: a name and a value. Not all attributes require a value.

#### Links

To create a link we use an anchor element `<a>`. For a link we need to add the `href` (hypertext reference) attribute to the opening anchor tag. The value of the href attribute is the destination we want our link to go to:

```html
<a href="https://www.theodinproject.com/about">About The Odin Project</a>
```

This method opens the link directly in your current tab. If you want it to be opened in a new tab, you will need to add the `target` attribute. By default your link is set to the `_self` value, which is your current tab; you need to change it to `_blank`:

```html
<a href="https://www.theodinproject.com/about" target="_blank" rel="noreferrer">About The Odin Project</a>
```

The `rel` attribute is used to describe the relation between the current page and the link, and can be set to:

- `noopener`: prevents the new tab from accessing the original page, which would have opened the possibility of phishing attacks like tabnabbing;
- `noreferrer`: same as `noopener` but more secure.

#### Absolute links and relative links

Absolute links are completely other sites that we want to put in our page; relative links are pages of our website. An absolute link includes `scheme://dns/path`; a relative link includes only the path, because it is already in our website, like this:

```html
<a href="./pages/about.html">About</a>
```

### Images and their attributes

#### `src`

Images are void elements that do not include a closing tag. They use the `src` attribute, which tells the browser where the image file is located (like the `href` attribute). It can embed an image using both absolute and relative paths:

```html
<img src="https://theodinproject.com/mstile-310x310.png">
```

#### `alt`

The alt attribute (`alt="title-of-my-image"`) in the image element is used to describe the image on the webpage, only for screen readers, SEO, or as a fallback. It will be used in place of the image if it cannot be loaded:

```html
<img src="https://theodinproject.com/mstile-310x310.png" alt="The Odin Project logo">
```

#### Height and width

It's a good habit to always specify the size of an image, even if you customize it in CSS, to prevent visual errors:

```html
<img src="./images/theodinlogo.png" alt="the-odin-logo" height="310" width="210">
```

#### `srcset` and `sizes`

A web page could be opened by many different devices, on different browsers. Sometimes, when you have a high-quality image, it could have responsive troubles rendering the image on older devices. For that we use the `srcset` and `sizes` attributes to get the right size and quality for the device.

It is also a good habit to use the `<figure>` tag as a container of the image, and `<figcaption>` for its description.

## SVG

SVG (Scalable Vector Graphics) is an image format made of code (XML) instead of pixels. It describes shapes and paths, so it stays sharp at any size and usually has a very small file size. It’s ideal for logos, icons and simple illustrations. Photos should stay JPG/PNG/WebP. 

### How to use it

1. As a normal image 

```html
<img src="logo.svg" alt="Company logo" width="68" height="65">
```

2. As a CSS background

```CSS
.logo {
  background-image: url(logo.svg);
  background-size: contain;
  background-repeat: no-repeat;
}
```

**Always set background-size, or the SVG may get cropped or shrunk.**

3. Inline 

Open the `.svg` file in your text editor, copy the <svg> element and paste it in to your html file:

```html
<svg viewBox="0 0 100 100" width="100" height="100"><circle cx="50" cy="50" r="25" fill="red"/>
</svg>
```

Inline SVG is the one you can style with your normal CSS:

```css
.shape { fill: orange; }
.shape:hover { fill: blue; transition: fill 0.2s; }
```

The downside is that it adds code to your HTML and isn’t cached by the browser.

### Which method to use:

- Show a logo or icon: `<img>`
- Use it as decoration in CSS: `background-image`
- Change colors or add effects: Inline

Making it responsive

```css
img { width: 100%; height: auto; }
```

It scales cleanly without losing quality.

---

# Chapter III – HTML Forms

*The essentials for a beginner.*

## 1. The big picture

A form is a way for the user to give data to a website. Four pieces work together:

1. **`<form>`** is the container. It groups the inputs together and decides where and how their data is sent.
2. **`<input>`** (and `<textarea>`, `<select>`) is the thing the user interacts with: a box to type in, a checkbox to tick.
3. **`<label>`** is the text that explains what the input is for.
4. **A submit button** sends everything.

```html
<form>
  <!-- The container -->
  <label for="name">Name</label>
  <!-- The description -->
  <input type="text" id="name" name="name" />
  <!-- Where the user types -->
  <button type="submit">Send</button>
  <!-- Sends the data -->
</form>
```

When the user presses the button, the browser collects the data as **name=value pairs** and sends it to a server. That is why the `name` attribute matters so much (see section 7).

---

## 2. A complete small form

```html
<form action="/send-message" method="post">
  <p>
    <label for="user-name">Name:</label>
    <input type="text" id="user-name" name="user_name" required />
  </p>
  <p>
    <label for="user-mail">Email:</label>
    <input type="email" id="user-mail" name="user_email" required />
  </p>
  <p>
    <label for="user-msg">Message:</label>
    <textarea id="user-msg" name="user_message"></textarea>
  </p>
  <p>
    <button type="submit">Send</button>
  </p>
</form>
```

What each part does:

| Part | Purpose |
|---|---|
| `action="/send-message"` | The address the data is sent to |
| `method="post"` | How the data is sent (see section 10) |
| `for` + `id` | Connects each label to its control |
| `name` | The name the data gets when it is sent |
| `<p>` around each pair | Just for structure and spacing (`<div>` or `<li>` also work) |

---

## 3. The `<form>` element

- Always start a form with `<form>` and put all its controls inside.
- Set at least `action` and `method`.
- If you leave out `action`, the data goes to the **same page**.
- **Never put a form inside another form.**

---

## 4. The `<label>` element

The `<label>` element represents a caption for an item in a user interface.

### Attributes

`<label>` has only one special attribute, `for`, plus the global attributes that every element has (`class`, `id`, `style`, and so on).

- The value of `for` must be the `id` of the form control the label describes.
- In JavaScript, this attribute is called `htmlFor`.

### How the connection works

- The browser looks for the first element in the page whose `id` matches the `for` value.
- That element must be **labelable**: an element that can have a label, such as `input`, `textarea`, `select` and `button`. If it is not, `for` does nothing.
- If other elements later in the page have the same `id`, they are ignored. (IDs should be unique anyway.)
- One control can have several labels, and each label just uses the same `for` value. This works, but the forms guide advises one label per control, because some assistive technology has trouble with several.

### Two ways to connect a label

**Explicit** (recommended): the label and the input are separate, linked by `for` and `id`.

```html
<label for="age">Age</label>
<input type="number" id="age" />
```

**Implicit**: the input is nested inside the label, so `for` and `id` are not needed.

```html
<label>
  Age
  <input type="number" />
</label>
```

### Quick summary

| Situation | Result |
|---|---|
| `for` matches the `id` of an input | Works |
| `for` matches the `id` of a `<div>` | Does nothing |
| Two elements have the same `id` | Only the first is used |
| Two labels use the same `for` | Both work, and both connect to the same input |

### Why connecting is useful

1. **Clicking or tapping the label activates the control.** This is a bigger target, which helps phone users.
2. **Screen readers read the label aloud** when the user reaches the input.

### Accessibility rules

- **No extra interactive elements inside a label.** Links and buttons inside a label make it hard to activate the input. The only interactive thing allowed inside is the control the label belongs to. If you need a link (for example, "Terms and Conditions"), put it outside the label, ideally before the control, so people can read it first.
- **No headings (`<h1>` to `<h6>`) inside a label.** Assistive technology uses headings to navigate the page, so headings inside labels cause confusion. If you want the label text bigger or bolder, use a CSS class on the label. To give a title to a whole form or a group of fields, use `<legend>` inside a `<fieldset>`.
- **Buttons don't need labels.** An `<input type="button">` with a `value`, and the `<button>` element, already have their own text. Adding a label can confuse assistive technology.

---

## 5. The `<input>` element

`<input>` creates a field where the user gives information: typing text, ticking a box, choosing an option. It has no closing tag, and what it looks like and does depends on its `type`. If you do not specify the type, the default is `text`.

```html
<input type="text" />
```

### The types you'll use most

| type | What it gives you |
|---|---|
| `text` | A one-line text box (the default) |
| `email` | Like text, but checks that the value looks like an email |
| `password` | Text box where the characters are hidden |
| `number` | Only numbers, with up and down arrows |
| `checkbox` | A box you tick on or off (you can tick several) |
| `radio` | A round button: choose **one** option from a group |
| `submit` | A button that sends the form |
| `date` | A date picker |
| `file` | A file picker |
| `hidden` | Invisible, but still sent (for example an ID) |

### The attributes you'll use most

| Attribute | What it does |
|---|---|
| `type` | Which kind of input it is |
| `id` | Unique ID, so a `<label>` can connect with `for` |
| `name` | The name of the data when the form is sent |
| `value` | The starting value (for checkbox and radio, the value that is sent when selected) |
| `placeholder` | Grey hint text inside an empty field |
| `required` | The form cannot be sent if this field is empty |
| `disabled` | The user can't use the field |
| `checked` | Checkbox or radio is already selected when the page loads |
| `min` / `max` | Smallest and largest allowed value (numbers, dates) |
| `minlength` / `maxlength` | Fewest and most characters allowed (text) |

`<input>` has no closing tag, so its starting text goes in the `value` attribute.

### Placeholder is not a label

Plain text next to an input is **not** enough, so always use a `<label>`. The `placeholder` disappears once the user types, and screen readers may not read it. Use it only as a hint (for example "e.g., Mario") and keep a real label.

---

## 6. Other controls: `<textarea>`, `<select>` and buttons

### `<textarea>` (multi-line text)

```html
<textarea name="msg" rows="5" cols="30">Starting text goes here</textarea>
```

- It **has** a closing tag, and the starting text goes **between** the tags.
- `rows` and `cols` set the starting size.

### `<select>` (drop-down list)

```html
<select id="fruit" name="fruit">
  <option value="banana">Big yellow banana</option>
  <option value="cherry" selected>Juicy cherry</option>
  <option value="lemon">Sharp lemon</option>
</select>
```

- The `value` is what gets **sent**. The text between the tags is what the user **sees**. If you leave out `value`, the visible text is sent.
- `selected` picks the starting choice.
- Add `multiple` to the `<select>` to allow several choices.
- `<optgroup label="...">` groups options under a heading.

### Buttons

| Button | What it does |
|---|---|
| `<button type="submit">` | Sends the form (this is the **default** if you give no type) |
| `<button type="reset">` | Clears the form. It is better to avoid it, because it frustrates users |
| `<button type="button">` | Does nothing by itself. You give it a job with JavaScript later |

`<button>` is usually better than `<input type="submit">` because it can contain HTML and is easier to style.

---

## 7. Rules about what gets sent (very important)

1. **No `name`, no data.** Treat `name` as required. An input without a `name` is not sent, even if the user filled it in. The sent data looks like `name=value`.
2. **Checkboxes and radios send data only when selected.** If a checkbox with `name="fruit"` and `value="cherry"` is ticked, the form sends `fruit=cherry`. If it isn't ticked, nothing is sent for it, not even its name. A ticked box with no `value` sends `on`.
3. **Radio buttons share one `name` to form a group.** Choosing one automatically unselects the others. Each still needs its own `id`.
4. **`disabled` fields are not sent.** `readonly` fields are still sent.
5. **`hidden` fields are sent**, even though the user can't see them.

```html
<input type="radio" id="small" name="size" value="small" checked />
<label for="small">Small</label>

<input type="radio" id="large" name="size" value="large" />
<label for="large">Large</label>
```

If "Large" is selected, the form sends `size=large`.

---

## 8. Good structure

- **Every control needs a label** (see section 4).
- **Group radio buttons in a `<fieldset>` with a `<legend>`.** The legend is the question for the whole group:

```html
<fieldset>
  <legend>What is your favorite meal?</legend>
  <p>
    <input type="radio" id="soup" name="meal" value="soup" />
    <label for="soup">Soup</label>
  </p>
  <p>
    <input type="radio" id="pizza" name="meal" value="pizza" />
    <label for="pizza">Pizza</label>
  </p>
</fieldset>
```

- Mark required fields (for example with `*`) and explain the mark **before** the form: "Fields marked * are required."
- Longer forms can be split into sections with `<section>` or `<fieldset>`.

---

## 9. Validation (checking the data in the browser)

HTML can check data **without JavaScript**, using attributes:

| Attribute | Checks |
|---|---|
| `required` | The field must not be empty |
| `type="email"` / `"url"` / `"number"` | The value has the right format |
| `minlength` / `maxlength` | Fewest / most characters (text) |
| `min` / `max` | Smallest / largest value (numbers, dates) |
| `step` | Allowed steps. `number` defaults to 1, so `3.2` is invalid unless you set `step="any"` |
| `pattern` | The whole value must match a regular expression (not for `<textarea>`) |

What happens:

- If a field breaks a rule, the browser **blocks the submit**, shows a message, and focuses the first problem field.
- Invalid fields match the CSS selector `:invalid`, and valid ones match `:valid`, so you can style them:

```css
input:invalid { border: 2px dashed red; }
input:valid   { border: 2px solid black; }
```

- A `radio` group with `required` on any one button means one must be chosen.
- A field that is **not** required and **empty** is not invalid.

> **Warning:** Client-side validation is only for the user's convenience. Anyone can bypass it, so the **server must always check the data again**.

Changing the wording of the error messages needs JavaScript. That comes later.

---

## 10. Sending the data: `action` and `method`

### GET

- Data is added to the **URL**: `https://example.com/?say=Hi&to=Mom`
- Anyone can see it in the address bar.
- Fine for searches. **Never use it for passwords or private data.**

### POST

- Data goes in the **body** of the request, not in the URL.
- Use it for private data, big data, and anything that changes something on the server.

### Sending files

You need three things together:

```html
<form method="post" action="/upload" enctype="multipart/form-data">
  <input type="file" name="myFile" />
  <button>Upload</button>
</form>
```

- `method="post"`
- `enctype="multipart/form-data"`
- an `<input type="file">`

### Security in one sentence

HTML forms are not dangerous by themselves. The danger is in how the **server** handles the data, so the server must never trust what it receives.

If the page and the `action` URL use `https://`, the data is encrypted. This matters most for passwords.

## 11. Quick checklist for building a form

- [ ] `<form action="..." method="...">` around everything
- [ ] Every control has an `id` and a `name`
- [ ] Every control has a `<label for="...">` that matches its `id`
- [ ] Radio buttons in a group share the same `name`
- [ ] Radio or checkbox groups are in a `<fieldset>` with a `<legend>`
- [ ] A submit button exists
- [ ] Required fields are marked with `required` (and explained to the user)
- [ ] Private data uses `method="post"`

## 12. Reference: `<label>` technical summary

You don't need to memorize this, but it is useful to look up.

- **Permitted content:** phrasing content (text and inline elements). No `<label>` inside a label, and no other labelable element except the one it labels.
- **Tags:** both opening and closing tags are required.
- **Permitted parents:** any element that accepts phrasing content.
- **ARIA role:** none by default, and you are not allowed to set one.
- **DOM interface:** `HTMLLabelElement`.
- **Specification:** the HTML standard, section "the label element".

---

# Chapter IV – The Structure of a Website

In a work environment or in group (or solo) projects, the files of a website usually look like this from your MAIN folder:

```text
MyStudySite/
│
├── public/                 # Static assets visible to the browser
│   ├── assets/
│   │   ├── images/         # All media files (img/png, svg, etc.)
│   │   ├── css/            # Stylesheets (style.css, responsive.css)
│   │   └── js/             # Scripts (main.js, utils.js)
│   │
│   ├── index.html          # Home page
│   ├── about.html          # About page
│   ├── contact.html        # Contact page
│   └── sitemap.xml         # SEO file
│
├── pages/                  # Source code for dynamic rendering (if using a
│   │                       # framework) or logical grouping
│   ├── layout/             # Reusable header/footer components
│   └── content/            # Text-heavy pages
│
├── data/                   # Raw data files for analysis
│   └── sample_data.csv     # Example dataset
│
├── docs/                   # Documentation
│   ├── README.md           # Project overview
│   └── guide.md            # Study notes
│
└── config.json             # Configuration settings
```

---

# Chapter V – CSS

If HTML is the structure, CSS is the style that makes our web page look good. ***Cascading Style Sheets*** is a style sheet language used for specifying the presentation and styling of a document written in a markup language.

First of all we need to add a CSS file to our structure. There are three ways to add CSS to HTML: external CSS, internal CSS and inline CSS.

## Ways to add CSS

### External CSS

External CSS is the most common method you will come across; it involves creating a separate file for CSS (`styles.css`, for example) and linking it inside the HTML:

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

First we add the void `link` element, then we add the `rel` attribute, which specifies the relationship between the HTML file and the linked file, and the `href` attribute, which includes the path to find the file.

### Internal CSS

Internal CSS involves adding the style within the HTML file, placing the rules in `<style>` opening and closing tags, which go inside the `<head>` element.

```html
<head>
  <style>
    p { color: red; }
  </style>
</head>
```

### Inline CSS

Inline CSS makes it possible to add styles directly to HTML elements, through the `style` attribute:

```html
<p style="color: green;">Some text</p>
```

## Basic syntax

CSS is made up of various rules; each rule is made up of a selector and a semicolon-separated list of declarations, with each of those declarations being made up of a property-value pair.

```css
div.bold-text {
  font-weight: 700;
}
```

In this rule, `div.bold-text` is the **selector**, `font-weight` is the **property** and `700` is the **value**.

## Selectors

Selectors refer to the HTML elements to which a rule applies; they're what is actually being selected for each rule. The most common are:

- **universal selector:** `*` selects every HTML element;
- **type selector:** `p { color: white; }` (every `p` element is selected);
- **class selector:** if you give an element a `class` attribute, you can choose that particular class to be selected (`class="red"`) → `.red { color: red; }`. Another thing you can do with the class attribute is to add multiple classes to a single element as a space-separated list, such as `class="red blue green"`;
- **ID selector:** the same as the class selector, with the only difference that an element can only have one ID, and it cannot be repeated like the class selector (which you can use on multiple elements). `<div id="blue">Awesome</div>` → `#blue { background-color: blue; }`;
- **grouping selector:** when multiple selectors share the same style declarations, you can just put them one after the other, divided by a comma: `.red, .blue { color: white; }`;
- **chaining selector:** if we have for example two elements with similar classes "this blue" and "this red", you can chain both class selectors together like this: `.this.blue { color: blue; }`.

Or, for example:

```html
<div>
  <div class="right now">Latest Posts</div>
  <p class="right" id="not">
    This is where a preview for a post might go.
  </p>
</div>
```

```css
/* selects only the first div: it is the only one with both classes */
.right.now { color: blue; }
```

### Shorthand properties

Shorthand properties let you set the values of multiple other properties simultaneously; this way you can write more concise stylesheets, making code clearer and saving time.

```css
background-color: black;
background-image: url("images/bg.gif");
background-repeat: no-repeat;
background-position: left top;
```

These four declarations can be shortened to just one:

```css
background: black url("images/bg.gif") no-repeat left top;
```

### Attribute selectors

Attribute selectors are written in square brackets. They select elements based on the value of an HTML attribute (`href`, `src`, `type`...), not on class or id.

| Selector | Meaning |
|---|---|
| `[attr]` | the attribute exists |
| `[attr="v"]` | value is exactly `v` |
| `[attr^="v"]` | value **starts with** `v` |
| `[attr$="v"]` | value **ends with** `v` |
| `[attr*="v"]` | value **contains** `v` anywhere |
| `[attr~="v"]` | `v` is one word in a space-separated list |
| `[attr\|="v"]` | value is `v` or starts with `v-` (e.g. `en-US`) |

**Example:**

```css
a[href^="https"] { color: green; }      /* secure links */
a[href$=".pdf"]  { font-weight: bold; } /* links to PDFs */
img[src*="logo"] { width: 100px; }      /* images with "logo" in the path */
```

Add `i` before the closing bracket to ignore upper/lower case: `[href$=".PDF" i]`.


### Pseudo-classes and pseudo-elements

- **Pseudo-class (`:`)**: selects an element in a certain *state* or *position*.
- **Pseudo-element (`::`)**: selects a *part* of an element, or creates a virtual one.

**Example:**

```css
a:hover { color: red; }               /* when the mouse is over it */
li:first-child { font-weight: bold; } /* only the first li */
p::first-letter { font-size: 2em; }   /* only the first letter */
.note::before { content: "ℹ "; }      /* content generated by CSS */
```

Note: `::before` and `::after` only work if the `content` property is set.

**Most used**

| Selector | Type | What it does |
|---|---|---|
| `:hover` | pseudo-class | mouse is over the element |
| `:focus` | pseudo-class | element is focused (e.g. an input you're typing in) |
| `:active` | pseudo-class | while being clicked |
| `:visited` | pseudo-class | already visited link |
| `:first-child` / `:last-child` | pseudo-class | first / last child of its parent |
| `:nth-child(n)` | pseudo-class | nth child (`2n` = even, `odd` = odd) |
| `:not(selector)` | pseudo-class | excludes whatever matches the selector |
| `:checked` | pseudo-class | selected checkbox/radio |
| `:disabled` | pseudo-class | disabled form field |
| `::before` / `::after` | pseudo-element | inserts content before / after |
| `::first-letter` | pseudo-element | first letter of the text |
| `::first-line` | pseudo-element | first line of the text |
| `::placeholder` | pseudo-element | placeholder text of an input |
| `::selection` | pseudo-element | text highlighted by the user |
| `::marker` | pseudo-element | bullet/number of a list item |

### Descendant combinator

To select nested descendants based on their ancestors, use the descendant combinator, which is represented in CSS by a single space between selectors.

```html
<div class="ancestor">     <!-- A -->
  <div class="contents">   <!-- B -->
    <div class="contents"> <!-- C -->
    </div>
  </div>
</div>

<div class="contents"></div> <!-- D -->
```

```css
.ancestor .contents {
  /* some declarations */
}
```

In the above example, the first two elements with the `contents` class (B and C) would be selected, but the last element (D) wouldn't be.

## CSS properties

The `color` property sets an element's text color, while `background-color` sets, well, the background color of an element. Both of these properties can accept one of several kinds of values: HEX, RGB, HSL and keywords (like "red"). Other common properties are `font-family` (if the font family has spaces between words you need to use quotes like ' or "), `font-size`, `font-weight` (boldness), `text-align`, `height` and `width`.

## The cascade of CSS

The cascade is what determines which rules actually get applied to our HTML. There are different rules that define what comes first.

### Specificity

We have different kinds of specificity that could be on declarations or types of styles. The most specific style is inline, which has the highest specificity compared to selectors, while each type of selector has its own specificity level. A CSS declaration that is more specific will take precedence over less specific ones:

1. ID selectors (the most specific selector);
2. Class selectors;
3. Type selectors.

Specificity will only be taken into account when an element has multiple conflicting declarations targeting it. If comparing specificity doesn't determine a winner, compare the number of selectors in the same category: the rule with more selectors takes precedence.

### Inheritance

Inheritance refers to certain CSS properties that, when applied to an element, are inherited by that element's descendants, even if we don't explicitly write a rule for those descendants. Typography-based properties (`color`, `font-size`, `font-family`, etc.) are usually inherited, while most other properties aren't.

```html
<div id="parent">
  <div class="child"></div>
</div>
```

```css
#parent {
  color: red;
}

.child {
  color: blue;
}
```

Despite the parent element having a higher specificity with an ID, the child element would have the `color: blue` style applied since that declaration directly targets it, while `color: red` from the parent is only inherited.

If, after every other factor has been taken into account, there are still multiple conflicting rules targeting an element, whichever rule was the *last* defined is the winner.

There is also a hierarchy between the web server, the user and the browser, which comes in this order.

## HTML vs DOM

When you use a web browser to request a page, the server returns an HTML document, but the browser parses it and creates a tree of objects. The **Document Object Model (DOM)** is a **programming interface** provided by the browser that represents an HTML (or XML) document as a **tree of objects**.

In simple terms:

- Your HTML file is just text;
- The browser parses this text;
- The browser converts it into a structured object tree;
- That tree is the DOM.

JavaScript does **not** manipulate HTML text directly. Instead, it manipulates the DOM. The DOM is a **live, in-memory representation** of a document that allows programs to read, modify, add, and delete content, structure, and styles.

## The box model

Every single thing on a website is a rectangular box. These boxes can have other boxes inside of them. There are many ways to manipulate the size of these boxes, and the space between them, using padding, border and margin.

- **content box:** the area where your content is displayed; size it using properties like `width` and `height`;
- **padding:** increases the space between the border of a box and the content of the box. Unlike margins, you cannot have a negative padding.

### Border

Borders add space between the margin and the padding. If you are using the standard box model, the size of the border is added to the **width** and **height** of the content box. If you are using the alternative box model, then the bigger the border is, the smaller the content box is, as the border takes up some of that available **width** and **height** of the element box. For styling borders, there are a large number of properties—there are four borders, and each border has a style, width, and color that we might want to manipulate.

To set the properties of each side individually, use:

- `border-top`
- `border-right`
- `border-bottom`
- `border-left`

To set the **width**, **style**, or **color** of all sides, use: `border-width`, `border-style`, `border-color`. To set the width, style, or color of a single side, use one of the more granular longhand properties like `border-top-width`, `border-left-style` and so on.

### Margin

Margin is an invisible space; it increases the space between the borders of a box and the borders of adjacent boxes. Margins can have negative and positive values. Depending on whether two elements whose margins touch have positive or negative margins, the results will be different:

- Two positive margins will combine to become one margin. Its size will be equal to the largest individual margin.
- Two negative margins will collapse and the smallest (furthest from zero) value will be used.
- If one margin is negative, its value will be **subtracted** from the total.

### Element properties

Every element comes with three important factors:

- **Sizing:** `box-sizing`;
- **Layout behavior:** `display` (block, inline, flex, grid, none);
- **Other layout tools:** `float`, `position`.

### Box-sizing

In the standard box model, the property `box-sizing: content-box`, if you set `width` and `height` property values on a box, these values define the `width` and `height` of the **content box**. Any padding and borders are then added to those dimensions to get the total size taken up by the box.

```css
.box {
  width: 350px;
  height: 150px;
  margin: 10px;
  padding: 25px;
  border: 5px solid black;
}
```

The **actual** space taken up by the box will be **410px** wide (350 + 25 + 25 + 5 + 5) and **210px** high (150 + 25 + 25 + 5 + 5).

#### `box-sizing: border-box`

In the alternative box model, any width is the width of the visible box on the page. The content area width is that width minus the width for the padding and border. This is convenient as there is no need to add up the border and padding to get the real size of the box. To turn on the alternative model for an element, set `box-sizing: border-box` on it:

```css
.box {
  box-sizing: border-box;
  width: 350px;
  height: 150px;
  margin: 10px;
  padding: 25px;
  border: 5px solid black;
}
```

## Display

Elements on a webpage lay out in normal flow if you haven't applied any CSS to change the way they behave between each other. For example, `<button>` is by default displayed as `inline-block` and `<img>` as `inline`. The `display` property defines the relationships between multiple boxes in different ways.

**`display: block`**

Displays an element as a block element (like `<p>`). It starts on a new line, and takes up the whole width.

**`display: inline`**

- Respects left & right margins and padding, but **not** top & bottom.
- Cannot have a width and height set.
- Allows other elements to sit to their left and right.

**`display: inline-block`**

- Allows other elements to sit to their left and right.
- Respects top & bottom margins and padding.
- Respects height and width.

Use it if you do not want an item to break onto a new line, but do want it to respect `width` and `height` and avoid the overlapping seen above.

When building a web page, not every piece of content has a specific semantic tag. Sometimes, you just need a container you can style or position. That's where `<div>` (block element) and `<span>` come in.

### Particular elements

For elements, the default behavior is `box-sizing: content-box`, but there are some particular ones that have a different default `display` value:

- `<img>` is **inline**
- `<button>` is **inline-block**
- `<span>` is **inline**
- `<textarea>` is **inline-block**
- `<input>` is **inline-block**
- `<select>` is **inline-block**

### Inner and outer display types

**Block** and **inline** display values are said to be **outer display** types—they affect how the box is laid out in relation to other boxes around it. Boxes also have an **inner display** type, which dictates how elements inside that box are laid out.

You can change the inner display type by setting an inner display value, for example `display: flex;`. The element will still use the outer display type **block**, but this changes the inner display type to **flex**. Any direct children of this box will become flex items and behave according to the **Flexbox** specification.

---

# Chapter VI – Flexbox

## `display: flex`

The main idea behind the flex layout is to give the container the ability to alter its items' width/height (and order) to best fill the available space (mostly to accommodate all kinds of display devices and screen sizes). We use flexbox to organize items into rows or columns. These items will grow or shrink based on rules that you define. Adding a `<div>` will show another box alongside the others, and everything will flex to fit within the available area.

```html
<div class="flex-container">
  <div class="one"></div>
  <div class="two"></div>
  <div class="three"></div>
  <div class="four"></div>
</div>
```

```css
.flex-container {
  display: flex;
}

/* this selector selects all divs inside of .flex-container */
.flex-container div {
  background: peachpuff;
  border: 4px solid brown;
  height: 100px;
  width: 100px;
  /* flex: 1; */
}
```

## Flex containers and flex items

Flex is more than just a property; it is a toolbox of properties where some of them belong on the flex container and some go on the flex items. A **flex container** is any element that has `display: flex` on it. A **flex item** is any element that is inside of that container.

```css
.container {
  background-color: aqua;
  padding: 12px;
  border: 4px solid blue;
  display: flex;
}

.item {
  background-color: peachpuff;
  border: 4px solid salmon;
  height: 48px;
  flex: 1;
  margin: 4px;
}
```

Any element can be at the same time a flex container and a flex item, when you code `display: flex` inside them.

## Flex shorthand

The `flex` declaration is a shorthand for 3 properties that you can set on a flex item; they affect how flex items size themselves within their container, in this case: `flex-grow`, `flex-shrink` and `flex-basis` (`flex: 1 1 0`). So basically these values are needed when you resize your browser window, so that your boxes are going to resize equally.

### `flex-grow`

By default, elements in a Flexbox context will shrink down to their minimum comfortable size along the primary axis. `flex-grow` is a single number value; that value is the grow factor. If you apply `flex: 1` to the divs inside a container, every div will grow the same amount. If you add `flex: 3` to just one div, then that div would grow to 3× the size of the others. The default value is 0. `flex-grow` controls how the **extra space is distributed** when the items are smaller than their container.

### `flex-shrink`

Similar to `flex-grow`, but sets the shrink factor of a flex element. `flex-shrink` only ends up being applied if the size of all flex items is larger than their parent container. The default value is 1. `flex-shrink` controls how **space is removed** when the items are bigger than their container. When you don't want some of your items to shrink, you can set `flex-shrink: 0` on those flex children.

### `flex-basis`

`flex-basis` sets the initial size of a flex item, so any sort of `flex-grow` or `flex-shrink` starts from that baseline width, pegged to the **primary axis**. The initial value of the property is `auto`, which tells the item to check for a width declaration. When you use the `flex` shorthand with a single number (like `flex: 1`), the basis becomes 0%: if you don't set it to `auto`, those items would ignore the item's width, and everything would be sized evenly.

`flex: auto` sets your flex values like this: `flex: 1 1 auto`. `flex: 1` = `1 1 0%`. In practice you will likely not be using complex values for `flex-grow`, `flex-shrink` or `flex-basis`. Generally, you're most likely to use declarations like `flex: 1;` to make divs grow evenly and `flex-shrink: 0` to keep certain divs from shrinking.

## `flex-direction`

The `flex-direction` property enables you to define how flex items are placed in a flex container. The default direction for a flex container is horizontal, or `row`; you can change it to vertical, or `column`, with `flex-direction: column`. This link explores more: <https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex-direction>.

```css
.container {
  display: flex;
  flex-direction: column; /* default: row */
}
```

## Alignment

So, putting `display: flex` in the container and `flex: 1` on the items makes each of the elements grow and shrink equally. But if you want them to stay at the same width, with space between them, you should delete `flex: 1` and add `justify-content: space-between` to the container.

If you want them united in the center you can use `justify-content: center`.

```css
.container {
  display: flex;
  justify-content: space-between; /* or: center */
}
```

Setting `gap` on a flex container adds a specified space between flex items, similar to adding a margin to the items themselves.

We can bunch all the items up in a particular spot (with `flex-start`, `center`, and `flex-end`), or we can spread them apart (with `space-between`, `space-around`, and `space-evenly`).

### `align-self`

Unlike `justify-content` and `align-items`, `align-self` is applied to the *child element*, not the container. It allows us to change the alignment of a specific child along the cross axis.

### Vocabulary

- **justify** — to position something along the **primary axis**.
- **align** — to position something along the *cross axis*.
- **content** — a group of "stuff" that can be distributed.
- **items** — single items that can be positioned individually.

### `min-width`

By setting `min-width: 0px` directly on the Flexbox child, we tell the Flexbox algorithm to overwrite the "built-in" minimum width.

### `flex-wrap`

- `flex-wrap: wrap` gives us two rows of stuff.
- Within each row, `align-items` lets us slide each individual child up or down.
- Zooming out, however, we have these two rows within a single Flexbox context! The cross axis will now intersect **two** rows, not one. And so, we can't move the rows individually; we need to distribute them *as a group*.
- Using our definitions from above, we're dealing with **content**, not **items**. But we're also still talking about the cross axis! And so the property we want is `align-content`.

---

# Chapter VII – CSS Grid

*Grid: foundations.*

> CSS Grid is a **two-dimensional** layout system: it organizes content into **rows and columns**.

## 1. Core Vocabulary

| Term | Meaning |
|------|---------|
| **Container** | The parent with `display: grid` |
| **Items** | The direct children of the container |
| **Track** | A single row or column |
| **Gap / gutter** | The space between tracks |
| **Lines** | Numbered grid lines, starting at **1** |


## 2. Create a Grid

```css
.container {
  display: grid;
}
```

By default you get **one column**, so items stack like normal flow. To see an actual grid, define columns.

## 3. Define Columns

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* three fixed columns */
}
```

You can use any length unit or percentage.

### The `fr` unit (flexible space)

`1fr` = one fraction of the **available** space.

```css
grid-template-columns: 1fr 1fr 1fr;  /* three equal columns */
grid-template-columns: 2fr 1fr 1fr;  /* first column twice as wide */
```

- You can mix `fr` with fixed units: fixed tracks take their space first, then `fr` shares the rest.
- `fr` shares *available* space, so big content inside a track leaves less to share.


## 4. Gaps

```css
gap: 20px;          /* rows and columns */
row-gap: 20px;      /* only between rows */
column-gap: 10px;   /* only between columns */
```

Gaps accept lengths and percentages, but **not `fr`**.


## 5. `repeat()`

```css
grid-template-columns: repeat(3, 1fr);
/* same as: 1fr 1fr 1fr */
```

Syntax: `repeat(count, track-list)`.


## 6. Explicit vs Implicit Grid

- **Explicit grid**: tracks you define with `grid-template-columns` / `grid-template-rows`.
- **Implicit grid**: extra tracks created automatically when content doesn't fit the explicit grid (usually new rows).

Size the implicit tracks with:

```css
grid-auto-rows: 100px;
grid-auto-columns: 100px;
```

## 7. `minmax()`

Set a minimum and a maximum size for a track.

```css
grid-auto-rows: minmax(100px, auto);
```

At least 100px tall, but it grows if the content needs more space. This avoids overflow.

## 8. Responsive Columns Without Media Queries

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 20px;
}
```

**How it works:** the grid creates as many columns of at least 230px as will fit, then shares the leftover space evenly (`1fr`).

## 9. Line-Based Placement

Lines are numbered from **1**. Line 1 is on the left/top in left-to-right languages.

```css
grid-column-start: 1;
grid-column-end: 3;
grid-row-start: 1;
grid-row-end: 2;
```

### Shorthand (`start / end`)

```css
grid-column: 1 / 3;   /* from line 1 to line 3 (spans 2 columns) */
grid-row: 2;          /* row 2 only */
```

**Example: a classic page layout**

```css
.container {
  display: grid;
  grid-template-columns: 1fr 3fr;
  gap: 20px;
}
header { grid-column: 1 / 3; grid-row: 1; }
aside  { grid-column: 1;     grid-row: 2; }
main   { grid-column: 2;     grid-row: 2; }
footer { grid-column: 1 / 3; grid-row: 3; }
```

**Tips**
- `-1` targets the **last line**; negative numbers count backwards from the end.
- Line numbers refer to the **explicit grid** only, not the implicit one.
- Without placement, items are **auto-placed**, one per cell.

## 10. `grid-template-areas`

Name the parts of your layout and draw it in CSS.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 3fr;
  grid-template-areas:
    "header  header"
    "sidebar content"
    "footer  footer";
  gap: 20px;
}

header { grid-area: header; }
aside  { grid-area: sidebar; }
main   { grid-area: content; }
footer { grid-area: footer; }
```

**Rules**
- Every cell must be filled.
- To span multiple cells, **repeat the name**.
- Use `.` for an empty cell.
- Areas must be **rectangular** (no L-shapes).
- An area name can't appear in two separate places.

## 11. Nested Grids & Subgrid

Any grid item can become a grid itself:

```css
main {
  grid-area: content;
  display: grid;
  grid-template-rows: 4fr 3fr 3fr;
  gap: inherit;
}
```

### `subgrid`

The nested grid reuses the **parent's tracks**:

```css
.subgrid {
  grid-column: 1 / 4;
  grid-row: 2 / 4;
  display: grid;
  gap: inherit;
  grid-template-columns: subgrid;  /* inherits the parent's columns */
  grid-template-rows: 2fr 1fr;     /* but defines its own rows */
}
```

## 12. Grid Systems (12 Columns)

```css
.container {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 20px;
}
aside { grid-column: 1 / 4; }    /* 3 columns */
main  { grid-column: 4 / 13; }   /* 9 columns */
```

You don't need a framework: modern browsers support CSS Grid natively.

## 13. Quick Reference

| Property | Purpose |
|----------|---------|
| `display: grid` | Create a grid container |
| `grid-template-columns` / `grid-template-rows` | Define explicit tracks |
| `gap`, `row-gap`, `column-gap` | Space between tracks |
| `repeat()` | Repeat track patterns |
| `fr` | Fraction of available space |
| `minmax(min, max)` | Flexible track size range |
| `auto-fit` | As many columns as fit |
| `grid-auto-rows` / `grid-auto-columns` | Size implicit tracks |
| `grid-column` / `grid-row` | Place items by line numbers |
| `grid-template-areas` | Name the layout (on the container) |
| `grid-area` | Assign an item to a named area |
| `subgrid` | Inherit the parent's tracks |

## 14. Handy Patterns

```css
/* Equal columns */
grid-template-columns: repeat(3, 1fr);

/* Responsive cards */
grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));

/* Rows that grow with content */
grid-auto-rows: minmax(100px, auto);

/* Full-width item */
grid-column: 1 / -1;
```

---

# Chapter VIII – What Is JavaScript?

## How the code works

A computer's processor understands only machine code: sequences of 0s and 1s (binary). Each 0 or 1 is a bit, representing an electrical signal that is off or on. Every instruction and every piece of data, whether text, images or programs, is ultimately stored and processed in this form.

Humans can't write programs comfortably in binary, so we write code in programming languages that are readable to us. This code must be translated into machine code before the processor can act on it.

### What a compiler is

A compiler is a program that translates source code (written in a programming language) into machine code, or into another lower-level form that can be executed. Depending on the language, this translation can happen ahead of time, before the program runs (as in C), or during execution, as in just-in-time (JIT) compilation (as in modern JavaScript engines).

### Compiled vs interpreted

**Compiled (C, C++)**

A program called a compiler translates all your code into machine code once, ahead of time. The result is an executable binary file. Whoever uses it receives only that file, and the processor runs it directly. The source code is no longer needed.

**Interpreted (e.g. JavaScript)**

No binary is produced in advance. The browser already contains a program called a JavaScript engine (Chrome's is called V8), which is itself compiled into machine code. When the browser receives your JavaScript as text, the engine reads it and carries out the corresponding actions as it goes. Your code never becomes a binary of its own: the engine, already in 0s and 1s, does the things your code describes.

**An analogy:** you need someone who only speaks Japanese to follow instructions.

- *Compiled:* you translate the whole instruction manual into Japanese beforehand and hand it over. They read it directly.
- *Interpreted:* you hire an interpreter who stands next to them and translates sentence by sentence while they work. The instructions stay in Italian, but the interpreter turns them into Japanese on the fly.

**So how does the browser understand JavaScript?** The JavaScript engine is already installed in the browser and is made of 0s and 1s. Your JavaScript travels over the network as plain text (which is also 0s and 1s, but only as data, like any text file). The engine then interprets its meaning and turns it into actions the processor can perform.

**Why is JavaScript called "not compiled"?** Because the distinction is about workflow, not physics:

- In C: write, compile, distribute the binary, someone runs it.
- In JavaScript: write, distribute the text, and the engine translates and runs it on the spot, every time.

## JavaScript

JavaScript is a scripting or programming language that allows you to implement complex features on web pages. Without JavaScript, your webpage, with only HTML and CSS, would be a static information page. JavaScript is what makes your website interactive: content updates, interactive maps, animated 2D/3D graphics, scrolling systems, etc. The three layers build on top of one another:

- [HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML) is the markup language that we use to structure and give meaning to our web content, for example defining paragraphs, headings, and data tables, or embedding images and videos in the page.
- [CSS](https://developer.mozilla.org/en-US/docs/Glossary/CSS) is a language of style rules that we use to apply styling to our HTML content, for example setting background colors and fonts, and laying out our content in multiple columns.
- [JavaScript](https://developer.mozilla.org/en-US/docs/Glossary/JavaScript) is a scripting language that enables you to create dynamically updating content, control multimedia, animate images, and pretty much everything else. (Okay, not everything, but it is amazing what you can achieve with a few lines of JavaScript code.)

### Application Programming Interfaces (APIs)

APIs are ready-made sets of code blocks that allow a developer to implement programs that would otherwise be hard or impossible to implement. They work like IKEA ready-made furniture kits: you have already cut panels that you can screw together to make a bookshelf; you don't need to find the wood yourself, get measures, cut all the panels to the right size and shape, etc.

**Browser APIs** are built into your web browser, and are able to expose data from the surrounding computer environment and do useful things for the developer:

- The **DOM (Document Object Model) API** allows you to manipulate HTML and CSS, creating, removing and changing HTML;
- The **Geolocation API** retrieves geographical information, like in Google Maps;
- The **Canvas** and **WebGL** APIs allow you to create animated 2D and 3D graphics;
- **Audio** and **Video APIs** like **HTMLMediaElement** and **WebRTC** allow you to customize things with multimedia, like playing audio and video in the webpage, or showing your webcam and displaying it on someone else's PC.

**Third-party APIs** are not built into the browser by default; you can grab their code from somewhere, like:

- The **Bluesky API** allows you to do things like displaying your latest posts on your website;
- The **Google Maps API** and **OpenStreetMap API** allow you to embed custom maps into your website, and other functionality.

### What is JavaScript doing on your page: brief recap

When you load a web page in a browser, you are running your code (HTML, CSS, JavaScript) inside an execution environment (the browser tab). It takes raw materials (the code) and outputs a product: the web page. It is a common habit to use JavaScript to modify HTML and CSS via the DOM API.

### Browser security

Each browser tab has its own separate blocks of code called "execution environments". So each tab runs separately, and they can't affect each other. This is a good security measure; if this were not the case, then pirates could start writing code to steal information from other websites.

### JavaScript running order

When the browser encounters a block of JavaScript, it generally runs it in order, from top to bottom. This means that you need to be careful about what order you put things in.

## Adding JavaScript to a page

### Internal JavaScript

For the foundations of JavaScript, it is recommended to use internal JavaScript, through the browser. To start, you need to put this at the end of your `<body>`:

```html
<script>
  console.log("Hello, World!")
</script>
```

Your code won't work if the JavaScript is loaded and parsed before the HTML, and errors could happen if you put it before the end of the body.

Save and open it in a live browser, so to begin you should write your code directly in your browser:

- Press F12;
- Find and select the "Console" tab, where you should see the output of our `console.log` statement.

`console.log` is the command to print something to the developer console in your browser.

### External JavaScript

Another way to include JavaScript in a webpage is through an external script:

```html
<script src="javascript.js"></script>
```

External scripts are used for more complex scripts, but for now it is recommended to use the internal method, through the browser.

### Comments

Before you start learning to code, it is good practice to remember to leave comments in your code. Comments do not affect how the code runs, but they can be very useful for giving instructions to other developers and for yourself. To write a comment you will use this form:

```javascript
// I am a comment

/* I am also a comment */
```

---

# Chapter IX – Variables and Operators

Variables are the building blocks of any program: they are storage containers for data in your code.

```javascript
let firstName = "John";
```

- `let` is the declaration. It creates a new name;
- `firstName` is the name of the variable;
- `=` is the assignment operator. It connects the name to a value;
- `"John"` is the value. Because it is surrounded by quotes, its type is a string.

Using `console.log()` you ask a program for an output; in this case it would be:

```javascript
console.log(firstName); // John
```

You can also re-assign variables:

```javascript
firstName = "Ethan";
console.log(firstName); // Ethan
```

We can also declare two variables and copy data from one into the other:

```javascript
let hello = 'Hello world!';
let message;

message = hello;
```

Since the variable has already been declared earlier, we don't need to use `let` again.

If we want a constant variable which will never need to be re-assigned, we can use the `const` keyword:

```javascript
const pi = 3.14;
pi = 10; // TypeError: Assignment to constant variable.
```

If you try to re-assign the constant, an error is going to pop up. In old-school code you will quite probably find `var` instead of `let`, but they are very similar, with some different quirks.

## Variable naming

There are limitations on variable names in JavaScript:

1. The name must contain only letters, digits, or the symbols `$` and `_`.
2. The first character must **not** be a digit.
3. There is a list of reserved words, which cannot be used as variable names, like: `let`, `class`, `return`, `function`.

## Write clean code

A variable name should have a clean, obvious meaning, describing the data that it stores. Variable naming is one of the most important skills in programming. In a real project, most of the time is spent modifying and extending an existing code base, so it is always recommended to make it clear for everybody.

Some good-to-follow rules are:

- Use human-readable names like `userName` or `shoppingCart`.
- Stay away from abbreviations or short names like `a`, `b`, and `c`, unless you know what you're doing.
- Make names maximally descriptive and concise. Examples of bad names are `data` and `value`. Such names say nothing. It's only okay to use them if the context of the code makes it exceptionally obvious which data or value the variable is referencing.
- Agree on terms within your team and in your mind. If a site visitor is called a "user", then we should name related variables `currentUser` or `newUser` instead of `currentVisitor` or `newManInTown`.

For the sake of better readability you should use a single line per variable, and not something like this (that would still run the code):

```javascript
let user = 'John', age = 25, message = 'Hello';
```

You should use one of these multiline variants:

```javascript
let user = 'John';
let age = 25;
let message = 'Hello';
```

```javascript
let user = 'John',
  age = 25,
  message = 'Hello';
```

```javascript
let user = 'John'
  , age = 25
  , message = 'Hello';
```

## Operators

An operator is a special symbol or keyword used to perform operations on values and variables (called **operands**). The most common operators in JavaScript are:

### Arithmetic (math)

- `+` add: `5 + 2 = 7`
- `-` subtract: `5 - 2 = 3`
- `*` multiply: `5 * 2 = 10`
- `/` divide: `5 / 2 = 2.5`
- `%` remainder (modulo): `5 % 2 = 1`
- `**` power: `5 ** 2 = 25`
- `++` add 1: `x++` (x becomes x + 1)
- `--` subtract 1: `x--` (x becomes x - 1)

Numbers in JavaScript use the standard mathematical order of operations, **PEMDAS**: parentheses, exponentiation, multiplication and division, addition and subtraction. Number values are typed in without quote marks.

### Assignment (put a value in a variable)

- `=` : `x = 5` (set x to 5)
- `+=` : `x += 3` (same as `x = x + 3`)
- `-=` : `x -= 3` (same as `x = x - 3`)
- `*=` : `x *= 3` (same as `x = x * 3`)
- `/=` : `x /= 3` (same as `x = x / 3`)

### Comparison (give back true or false)

- `===` strictly equal: `5 === 5 // true`, `"5" === 5 // false`
- `!==` strictly not equal: `5 !== 3 // true`
- `>` greater than: `5 > 3 // true`
- `<` less than: `5 < 3 // false`
- `>=` greater or equal: `5 >= 5 // true`
- `<=` less or equal: `3 <= 5 // true`

### Assignment operators

Assignment operators are operators that assign a value to a variable.

```javascript
let x = 3; // x contains the value 3
let y = 4; // y contains the value 4

x = y;     // x now contains the same value y contains, 4
```

#### Chaining assignments

```javascript
let a, b, c;

a = b = c = 2 + 2;

alert( a ); // 4
alert( b ); // 4
alert( c ); // 4
```

### Increment / decrement

The operators `++` and `--` can be placed either before or after a variable.

- When the operator goes after the variable, it is in "postfix form": `counter++`.
- The "prefix form" is when the operator goes before the variable: `++counter`.

Both of these statements do the same thing: increase `counter` by `1`.

If we'd like to increase a value **and** immediately use the result of the operator, we need the prefix form:

```javascript
let counter = 0;
alert( ++counter ); // 1
```

If we'd like to increment a value but use its previous value, we need the postfix form:

```javascript
let counter = 0;
alert( counter++ ); // 0
```

### [Remainder `%`](https://javascript.info/operators#remainder)

The remainder operator `%`, despite its appearance, is not related to percents.

```javascript
alert( 8 % 3 ); // 2, the remainder of 8 divided by 3
```

### [Exponentiation `**`](https://javascript.info/operators#exponentiation)

The exponentiation operator `a ** b` raises `a` to the power of `b`.

```javascript
alert( 2 ** 2 ); // 2² = 4
```

### String concatenation with binary `+`

If the binary `+` is applied to strings, it merges (concatenates) them:

```javascript
let s = "my" + "string";
alert(s); // mystring
```

Note that if any of the operands is a string, then the other one is converted to a string too.

```javascript
alert( '1' + 2 );     // "12"
alert( 2 + '1' );     // "21"
alert( 2 + 2 + '1' ); // "41" and not "221"
alert( '1' + 2 + 2 ); // "122" and not "14"
```

If the first operand is a string, JavaScript treats the other two operands as strings too. The 2 gets concatenated to '1', so it's like '1' + 2 = "12" and "12" + 2 = "122".

The binary `+` is the **only** operator that supports strings in such a way. Other arithmetic operators work only with numbers and always convert their operands to numbers.

The need to convert strings to numbers arises very often. For example, if we are getting values from HTML form fields, they are usually strings. What if we want to sum them?

The binary plus would add them as strings:

```javascript
let apples = "2";
let oranges = "3";

alert( apples + oranges ); // "23", the binary plus concatenates strings
```

If we want to treat them as numbers, we need to convert and then sum them:

```javascript
let apples = "2";
let oranges = "3";

alert( +apples + +oranges ); // 5
```

#### Concatenation using `+`

You can concatenate normal strings using the `+` operator:

```javascript
const greeting2 = "Hello";
const name2 = "Bob";
console.log(greeting2 + ", " + name2); // "Hello, Bob"
```

However, template literals (using `${}`) usually give you more readable code:

```javascript
const greeting3 = "Howdy";
const name3 = "Ramesh";
console.log(`${greeting3}, ${name3}`); // "Howdy, Ramesh"
```

### Bitwise operators (mostly used in cryptography)

- AND (`&`)
- OR (`|`)
- XOR (`^`)
- NOT (`~`)
- LEFT SHIFT (`<<`)
- RIGHT SHIFT (`>>`)
- ZERO-FILL RIGHT SHIFT (`>>>`)

### Comma operator

The comma operator allows us to evaluate several expressions, dividing them with a comma `,`. Each of them is evaluated but only the result of the last one is returned.

```javascript
let a = (1 + 2, 3 + 4);

alert( a ); // 7 (the result of 3 + 4)
```

**Comma has a very low precedence!** Please note that the comma operator has very low precedence, lower than `=`, so parentheses are important in the example above. Without them: `a = 1 + 2, 3 + 4` evaluates `+` first, summing the numbers into `a = 3, 7`, then the assignment operator `=` assigns `a = 3`, and the rest is ignored. It's like `(a = 1 + 2), 3 + 4`.

---

# Chapter X – Data Types

A data type is a collection or grouping of data **values**, usually specified by a set of possible values, a set of allowed operations on these values, and/or a representation of these values as machine types. The most common types of data are numbers and strings.

## Number type

In JavaScript, the number type cannot safely represent integers larger than (2<sup>53</sup> − 1) or less than −(2<sup>53</sup> − 1). But sometimes, for cryptography perhaps, we would need larger numbers. For that we have the ***BigInt*** type, which goes even further.

## String type

A string, as we said before, is information surrounded by quotes:

```javascript
let str = "Hello";
```

**NOTE:** In some languages, there is a special "character" type for a single character. For example, in the C language and in Java it is called "char". In JavaScript, there is no such type. There's only one type: *string*. A string may consist of zero characters (be empty), one character or many of them.

## Logical type: Boolean

The boolean type has only two values: `true` and `false`.

```javascript
let isGreater = 4 > 1;
alert( isGreater ); // true (the comparison result is "yes")
```

```javascript
let nameFieldChecked = true; // yes, name field is checked
let ageFieldChecked = false; // no, age field is not checked
```

## Special values

### `undefined`

The special value `undefined` means "value is not assigned":

```javascript
let age;

alert(age); // shows "undefined"
```

### `null`

It's a special value which represents "nothing", "empty" or "value unknown".

### Symbol

The `symbol` type is used to create unique identifiers for objects.

## The `typeof` operator

The `typeof` operator returns the type of the operand:

```javascript
typeof undefined // "undefined"
typeof 0 // "number"
typeof 10n // "bigint"
typeof true // "boolean"
typeof "foo" // "string"
typeof Symbol("id") // "symbol"
```

---

# Chapter XI – Classes, Objects and Strings

## The difference between classes, variables and objects

### 1. Variable (recap)

A variable is a name that points to a value:

```javascript
let firstName = "Leo";
```

- `let` is the declaration. It creates a new name.
- `firstName` is the variable, the name itself.
- `=` is the assignment operator. It connects the name to a value.
- `"Leo"` is the value. Because it is surrounded by quotes, its type is a string.

### 2. Classes

A class is a blueprint. It describes what every item built from it will have (properties) and what it can do (methods). A class does not create anything by itself.

```javascript
class House {
  constructor(color, rooms) {
    this.color = color;
    this.rooms = rooms;
  }
  describe() {
    return `A ${this.color} house with ${this.rooms} rooms`;
  }
}
```

### 3. Objects

An object is a real thing built from the blueprint, created with the keyword `new`. Many objects can be built from the same class, and each one lives in its own place in memory.

```javascript
new House("blue", 3);
```

The variable syntax is the same as before. The only difference is that the value on the right side of `=` is now an object instead of a string:

```javascript
const elliotsHouse = new House("blue", 3);
const annasHouse = new House("green", 5);
```

## Strings: a closer look

A JavaScript string is zero or more characters written inside quotes:

```javascript
let str = "Hello";
```

- Double quotes: `"Hello"`
- Single quotes: `'Hello'`
- Backticks: `` `Hello` ``

There is no difference between using single or double quotes. Backticks are "extended functionality" quotes. They allow us to embed variables and expressions into a string by wrapping them in `${...}`, for example:

```javascript
let name = "John";

// embed a variable
alert( `Hello, ${name}!` ); // Hello, John!

// embed an expression
alert( `the result is ${1 + 2}` ); // the result is 3
```

The expression inside `${...}` is evaluated and the result becomes a part of the string. We can put anything in there: a variable like `name`, an arithmetical expression like `1 + 2`, or something more complex.

## Using string methods

JavaScript has two ways to hold a string. Strings can be created as **primitives**, from string literals, or as **objects**, using the [`String()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String) constructor:

```javascript
const string1 = "A string primitive"; // primitive string: just the value
const string2 = new String("A String object"); // string object: container built from blueprint
```

Primitives have no methods, because they're not objects. But you can still write this:

```javascript
"hello".toUpperCase(); // "HELLO"
```

How does that work if `"hello"` isn't an object? When you call a method on a primitive, JavaScript quietly does this behind the scenes:

1. Builds a temporary String object around your value (the "wrapper").
2. Calls the method on that temporary object.
3. Throws the wrapper away and gives you the result.

It's like walking into a shop with a loose item, and the shopkeeper briefly puts it in a box to use their tools on it, then hands you back the result and recycles the box. You never see the box.

- Almost always, use plain strings: `"hello"`. Don't use `new String(...)`.
- Plain strings still have methods because of the automatic wrapping, so you don't need to think about it.
- The same is true for numbers and booleans.

### Basic string methods

All string methods produce a new string without altering the original string. A **method** is a bit of functionality built into the language or specific data types.

| | |
|:-----------------------|:-----------------------|
| String `length`        | String `isWellFormed()` |
| String `charAt()`      | String `toWellFormed()` |
| String `charCodeAt()`  | String `trim()`         |
| String `codePointAt()` | String `trimStart()`    |
| String `concat()`      | String `trimEnd()`      |
| String `at()`          | String `padStart()`     |
| String `[ ]`           | String `padEnd()`       |
| String `slice()`       | String `repeat()`       |
| String `substring()`   | String `replace()`      |
| String `substr()`      | String `replaceAll()`   |
| String `toUpperCase()` | String `split()`        |
| String `toLowerCase()` |                         |

#### `length`

The `length` property returns the length of a string:

```javascript
let text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let length = text.length; // 26
```

#### `charAt()`

The `charAt()` method returns the character at a specified index (position) in a string:

```javascript
let text = "HELLO WORLD";
let char = text.charAt(0); // H
```

#### `charCodeAt()`

The `charCodeAt()` method returns the code of the character at a specified index in a string. The method returns a UTF-16 code (an integer between 0 and 65535).

```javascript
let text = "HELLO WORLD";
let char = text.charCodeAt(0); // 72
```

#### `codePointAt()`

Get the code point value at the first position in a string:

```javascript
let text = "HELLO WORLD";
let code = text.codePointAt(0); // 72
```

#### `concat()`

Joins two or more strings:

```javascript
let text1 = "Hello";
let text2 = "World!";
let text3 = text1.concat(" ", text2); // Hello World!
```

#### `at()`

The `at()` method returns the character at a specified index (position) in a string. It allows the use of negative indexes, while `charAt()` does not.

```javascript
const name = "W3Schools";

let letter = name.at(2);  // S
letter = name.at(-5);     // h
```

#### Property access `[ ]`

```javascript
let text = "HELLO WORLD";
let char = text[0]; // H
```

Property access might be a little unpredictable:

- It makes strings look like arrays (but they are not).
- If no character is found, `[ ]` returns `undefined`, while `charAt()` returns an empty string.
- Property access is read only, but `str[0] = "A"` gives no error in "sloppy mode".

#### `slice(start, end)`

Extracts a part of a string and returns the extracted part in a new string.

```javascript
let text = "Apple, Banana, Kiwi";
let part = text.slice(7, 13); // Banana
```

If you omit the second parameter, the method will slice out the rest of the string. If a parameter is negative, the position is counted from the end of the string.

#### `substring(start, end)`

`substring()` is similar to `slice()`. The difference is that start and end values less than 0 are treated as 0 in `substring()`.

#### `substr(start, length)`

`substr()` is similar to `slice()`. The difference is that the second parameter specifies the length of the extracted part.

**WARNING:** You are strongly advised to use `substring()` or `slice()` instead.

#### `toUpperCase()`

A string is converted to upper case:

```javascript
let text1 = "Hello World!";
let text2 = text1.toUpperCase();
```

#### `toLowerCase()`

A string is converted to **lower** case:

```javascript
let text1 = "Hello World!";       // String
let text2 = text1.toLowerCase();  // text2 is text1 converted to lower
```

#### `isWellFormed()`

The `isWellFormed()` method returns `true` if a string is well formed. Otherwise it returns `false`. A string is not well formed if it contains lone surrogates.

```javascript
let text = "Hello world!";
let result = text.isWellFormed(); // true
```

```javascript
let text = "Hello World \uD800";
let result = text.isWellFormed(); // false
```

#### `toWellFormed()`

The String method `toWellFormed()` returns a new string where all "lone surrogates" are replaced with the Unicode replacement character (U+FFFD).

```javascript
let text = "Hello World \uD800";
let result = text.toWellFormed(); // Hello World �
```

#### `trim()`

The `trim()` method removes whitespace from both sides of a string:

```javascript
let text1 = "      Hello World!      ";
let text2 = text1.trim();
```

#### `trimStart()`

The `trimStart()` method works like `trim()`, but removes whitespace only from the start of a string.

#### `trimEnd()`

The `trimEnd()` method works like `trim()`, but removes whitespace only from the end of a string.

#### `padStart()`

The `padStart()` method pads a string from the start. It pads a string with another string (multiple times) until it reaches a given length.

Pad a string with "0" until it reaches the length 4:

```javascript
let text = "5";
let padded = text.padStart(4, "0"); // 0005
```

```javascript
let text = "5";
let padded = text.padStart(4, "x"); // xxx5
```

#### `padEnd()`

Same as `padStart()` but starts from the end:

```javascript
let text = "5";
let padded = text.padEnd(4, "0"); // 5000
```

#### `repeat()`

The `repeat()` method returns a string with a number of copies of a string.

```javascript
let text = "Hello world!";
let result = text.repeat(2); // Hello world!Hello world!
```

#### `replace()`

```javascript
let text = "Please visit Microsoft!";
let newText = text.replace("Microsoft", "W3Schools"); // Please visit W3Schools!
```

By default, the `replace()` method replaces **only the first** match.

To replace case insensitively, use a **regular expression** with an `/i` flag (insensitive):

```javascript
text.replace(/MICROSOFT/i, "W3Schools");
```

To replace all matches, use a **regular expression** with a `/g` flag (global match):

```javascript
text.replace(/Microsoft/g, "W3Schools");
```

#### `replaceAll()`

The `replaceAll()` method allows you to specify a regular expression instead of a string to be replaced. If the parameter is a regular expression, the global flag (`g`) must be set, otherwise a `TypeError` is thrown.

```javascript
text = text.replaceAll("Cats", "Dogs");
text = text.replaceAll(/Cats/g, "Dogs");
text = text.replaceAll("cats", "dogs");
text = text.replaceAll(/cats/g, "dogs");
```

#### `split()`

A string can be converted to an array with the `split()` method:

```javascript
text.split("")     // Split on characters
text.split(",")    // Split on commas
text.split(" ")    // Split on spaces
text.split("|")    // Split on pipe
```

Using `split("")` is unsafe for strings containing emojis or complex characters. The method splits by UTF-16 code units and will break surrogate pairs.

`split("")` is always **unsafe for emojis**. It will slice right through them and create broken, corrupt code fragments. `split(" ")` is usually safe for words, even if they have emojis inside them, as long as the emoji is not glued right next to a space you are splitting on.

---

# Chapter XII – Comparisons and Conditionals

## Comparisons

In JavaScript they are written like this:

- Greater/less than: `a > b`, `a < b`.
- Greater/less than or equals: `a >= b`, `a <= b`.
- Equals: `a == b`; please note the double equality sign `==` means the equality test, while a single one `a = b` means an assignment.
- Not equals: In maths the notation is `≠`, but in JavaScript it's written as `a != b`.

### [Boolean is the result](https://javascript.info/comparison#boolean-is-the-result)

All comparison operators return a boolean value:

- `true` — means "yes", "correct" or "the truth".
- `false` — means "no", "wrong" or "not the truth".

```javascript
alert( 2 > 1 );  // true (correct)
alert( 2 == 1 ); // false (wrong)
alert( 2 != 1 ); // true (correct)
```

A comparison result can be assigned to a variable, just like any value:

```javascript
let result = 5 > 4; // assign the result of the comparison
alert( result ); // true
```

### Comparing strings

To see whether a string is greater than another, JavaScript uses the so-called "dictionary" or "lexicographical" order. In other words, strings are compared letter by letter. For example:

```javascript
alert( 'Z' > 'A' );    // true
alert( 'Glow' > 'Glee' ); // true
alert( 'Bee' > 'Be' ); // true
```

1. Compare the first character of both strings.
2. If the first character from the first string is greater (or less) than the other string's, then the first string is greater (or less) than the second. We're done.
3. Otherwise, if both strings' first characters are the same, compare the second characters the same way.
4. Repeat until the end of either string.
5. If both strings end at the same length, then they are equal. Otherwise, the longer string is greater.

`'Glow'` and `'Glee'`, for example, are compared character by character:

1. `G` is the same as `G`.
2. `l` is the same as `l`.
3. `o` is greater than `e`. Stop here. The first string is greater.

### [Comparison of different types](https://javascript.info/comparison#comparison-of-different-types)

When comparing values of different types, JavaScript converts the values to numbers.

For example:

```javascript
alert( '2' > 1 );   // true, string '2' becomes a number 2
alert( '01' == 1 ); // true, string '01' becomes a number 1
```

For boolean values, `true` becomes `1` and `false` becomes `0`.

```javascript
alert( true == 1 );  // true
alert( false == 0 ); // true
```

### [Strict equality](https://javascript.info/comparison#strict-equality)

A regular equality check `==` has a problem. It cannot differentiate `0` from `false`:

```javascript
alert( 0 == false ); // true
```

The same thing happens with an empty string:

```javascript
alert( '' == false ); // true
```

This happens because operands of different types are converted to numbers by the equality operator `==`. An empty string, just like `false`, becomes a zero.

What to do if we'd like to differentiate `0` from `false`?

A strict equality operator `===` checks the equality without type conversion.

In other words, if `a` and `b` are of different types, then `a === b` immediately returns `false` without an attempt to convert them.

Let's try it:

```javascript
alert( 0 === false ); // false, because the types are different
```

There is also a "strict non-equality" operator `!==`, analogous to `!=`.

## Conditionals

Conditional statements allow us to represent decisions, from the choice that must be made to the resulting outcome of those choices.

### `if ... else`

If the **condition** returns `true`, run code A, **else** run code B.

```javascript
if (condition) {
  /* code to run if condition is true */
} else {
  /* run some other code instead */
}
```

The keyword `if` is followed by some parentheses, then:

- A condition to test, placed inside the parentheses (typically "is this value bigger than this other value?", or "does this value exist?"). The condition makes use of the comparison operators and returns `true` or `false`.
- A set of curly braces, inside which we have some code — this can be any code we like, and it only runs if the condition returns `true`.
- The keyword `else`.
- Another set of curly braces, inside which we have some more code — this can be any code we like, and it only runs if the condition is not `true` — or in other words, the condition is `false`.

You don't have to include the `else` and the second curly brace block — the following is also perfectly legal code:

```javascript
if (condition) {
  /* code to run if condition is true */
}

/* run some other code */
```

In this case, the second block of code is not controlled by the conditional statement, so it **always** runs, regardless of whether the condition returns `true` or `false`.

If you have multiple `if`s, then the code checks the conditions **one after another**, and the first one that is true wins.

```javascript
let weather = "rainy";
let advice;

if (weather === "sunny") {
  advice = "Wear shorts!";
} else if (weather === "rainy") {
  advice = "Take an umbrella.";
} else if (weather === "snowing") {
  advice = "Stay in with hot chocolate.";
}

console.log(advice);
```

**How it runs, step by step** (with `weather = "rainy"`):

1. Is `weather === "sunny"`? No, skip that block.
2. Is `weather === "rainy"`? Yes, so `advice` becomes `"Take an umbrella."`.
3. JavaScript stops here. It does not check the remaining conditions.
4. `console.log(advice)` prints `Take an umbrella.`

### Default false values

When a value is placed inside `if ( )`, JavaScript asks: "is this value **truthy** or **falsy**?"

There are only a few values that are, by default, false:

- `false`
- `0`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

Everything else is treated as `true`. So you don't have to write an explicit form for every value:

```javascript
if (shoppingDone === true) // explicit
if (shoppingDone)          // shorter, same result
```

### Nesting `if ... else`

You can put an `if ... else` statement inside another one:

```javascript
if (choice === "sunny") {
  if (temperature < 30) {
    para.textContent = `It is ${temperature} degrees outside — nice and sunny. Let's go out to the beach, or the park, and get an ice cream.`;
  } else if (temperature >= 30) {
    para.textContent = `It is ${temperature} degrees outside — REALLY HOT! If you want to go outside, make sure to put some sunscreen on.`;
  }
}
```

1. First, JavaScript checks whether the chosen weather is sunny. If it isn't, everything inside the block is skipped.

   ```javascript
   if (choice === "sunny") { ... }
   ```

2. Only when the weather **is** sunny, JavaScript goes inside and asks a second question: how hot is it?

   ```javascript
   if (temperature < 30) {         // under 30 degrees
   } else if (temperature >= 30) { // 30 degrees or more
   }
   ```

3. Text inside backticks (`` ` ``) is a **template string**. Anything inside `${ }` is replaced by the value of that variable. If `temperature` is 28, the result is: *It is 28 degrees outside — nice and sunny. Let's go out to the beach, or the park, and get an ice cream.*

   ```javascript
   "It is " + temperature + " degrees outside — nice and sunny."
   ```

**Example – the name of JavaScript.** Using the `if..else` construct, write the code which asks: "What is the 'official' name of JavaScript?". If the visitor enters "ECMAScript", then output "Right!", otherwise output: "You don't know? ECMAScript!"

```html
<!DOCTYPE html>
<html>

<body>
  <script>
    'use strict';

    let value = prompt('What is the "official" name of JavaScript?', '');

    if (value == 'ECMAScript') {
      alert('Right!');
    } else {
      alert("You don't know? ECMAScript!");
    }
  </script>
</body>

</html>
```

## Logical operators: AND, OR and NOT

Logical operators are needed when you want to test multiple conditions.

### `&&` — AND

In classical programming, AND returns `true` if both (or more) operands are truthy and `false` otherwise:

```javascript
alert( true && true );   // true
alert( false && true );  // false
alert( true && false );  // false
alert( false && false ); // false
```

```javascript
if (hour == 12 && minute == 30) {
  alert( 'The time is 12:30' );
}
```

```javascript
result = value1 && value2 && value3;
```

The AND `&&` operator does the following:

- Evaluates operands from left to right.
- For each operand, converts it to a boolean. If the result is **false**, stops and returns the original value of that operand.
- If all operands have been evaluated (i.e. all were truthy), returns the last operand.

```javascript
// if the first operand is truthy,
// AND returns the second operand:
alert( 1 && 0 ); // 0
alert( 1 && 5 ); // 5
```

```javascript
// if the first operand is falsy,
// AND returns it. The second operand is ignored
alert( null && 5 ); // null
alert( 0 && "no matter what" ); // 0
```

### `||` — OR

OR allows you to chain together two or more expressions so that one or more of them have to individually evaluate to **true** for the whole expression to return **true**.

```javascript
result = a || b;
```

There are four possible logical combinations:

```javascript
alert( true || true );   // true
alert( false || true );  // true
alert( true || false );  // true
alert( false || false ); // false
```

You can pass multiple conditions with this logic:

```javascript
let hour = 12;
let isWeekend = true;

if (hour < 10 || hour > 18 || isWeekend) {
  alert( 'The office is closed.' ); // it is the weekend
}
```

The OR `||` operator does the following:

- Evaluates operands from left to right.
- For each operand, converts it to boolean. If the result is **true**, stops and returns the original value of that operand.
- If all operands have been evaluated (i.e. all were **false**), returns the last operand.

### `!` (NOT)

The boolean NOT operator is represented with an exclamation sign `!`.

```javascript
result = !value;
```

The operator accepts a single argument and does the following:

1. Converts the operand to boolean type: `true`/`false`.
2. Returns the inverse value.

A double NOT `!!` is sometimes used for converting a value to boolean type:

```javascript
alert( !!"non-empty string" ); // true
alert( !!null ); // false
```

### Precedence

```javascript
alert( null || 2 && 3 || 4 );
```

The precedence of AND `&&` is higher than `||`, so it executes first.

The result of `2 && 3 = 3`, so the expression becomes:

```javascript
null || 3 || 4 // 3
```

### Short-circuit evaluation

Sometimes, people use this feature to execute commands only if the condition on the left part is falsy.

```javascript
true || alert("not printed");
false || alert("printed");
```

```javascript
if (choice === "sunny" && temperature < 86)
if (iceCreamVanOutside || houseStatus === "on fire")
```

You can combine as many logical statements together as you want, in whatever structure:

```javascript
if ((x === 5 || y > 3 || z <= 10) && (loggedIn || userName === "Steve")) {
  // run the code
}
```

A common mistake when using the logical OR operator in conditional statements is to try to state the variable whose value you are checking once, and then give a list of values it could be to return true, separated by `||` (OR) operators. In English you say: "if x is 5 or 7 or 10 or 20". Writing that literally gives:

```javascript
if (x === 5 || 7 || 10 || 20) {
  // run my code
}
```

#### Why it's wrong

The `||` operator splits the line into separate pieces, and each piece is checked **on its own**:

```javascript
x === 5 // a real comparison: true or false
7       // just the number 7, no comparison at all
10      // just the number 10
20      // just the number 20
```

Only the first piece compares anything with `x`. The other three are just numbers sitting alone. And remember truthy and falsy from earlier: the number `7` is not in the falsy list, so JavaScript treats it as **true**. Since `7` is always true, the whole condition is **always true**.

This is the right way:

```javascript
if (x === 5 || x === 7 || x === 10 || x === 20) {
  // run my code
}
```

## `switch`

A `switch` does the same job as a long `if / else if` chain, but it's tidier when you compare **one value against many possible choices**.

```javascript
if (weather === "sunny") {
  advice = "Wear shorts!";
} else if (weather === "rainy") {
  advice = "Take an umbrella.";
} else if (weather === "snowing") {
  advice = "Stay in with hot chocolate.";
} else {
  advice = "No idea, look out the window.";
}
```

With `switch`:

```javascript
let weather = "rainy";
let advice;

switch (weather) {
  case "sunny":
    advice = "Wear shorts!";
    break;
  case "rainy":
    advice = "Take an umbrella.";
    break;
  case "snowing":
    advice = "Stay in with hot chocolate.";
    break;
  default:
    alert( "I don't know such values" );
}

console.log(advice);
```

Let's emphasize that the equality check for `case` is always strict.

**The parts**

- `switch (weather)` is the value being checked. You write it once, instead of repeating `weather ===` every time.
- `case "sunny":` means "if `weather` is exactly `"sunny"`, run the code below". It uses strict comparison, like `===`.
- `break;` means "stop here and leave the switch". Without it, JavaScript keeps running the next cases too, even if they don't match.
- `default:` is the fallback, like the final `else`. It runs only if no case matched. It doesn't need a `break` because it's last.

**How it runs** (with `weather = "rainy"`)

1. Is it `"sunny"`? No, skip.
2. Is it `"rainy"`? Yes, so `advice` becomes `"Take an umbrella."`.
3. `break` makes JavaScript jump out of the switch.
4. `console.log(advice)` prints `Take an umbrella.`

### Grouping of `case`

Several variants of `case` which share the same code can be grouped. For example, if we want the same code to run for `case 3` and `case 5`:

```javascript
let a = 3;

switch (a) {
  case 4:
    alert('Right!');
    break;

  case 3: // (*) grouped two cases
  case 5:
    alert('Wrong!');
    alert("Why don't you take a math class?");
    break;

  default:
    alert('The result is strange. Really.');
}
```

## Ternary operator (or "question mark" operator)

The ternary operator is a **short if/else** on one line. You will use it only when you have **two choices** and the code is short. For more choices, use `if / else if` or `switch`.

```javascript
condition ? valueIfTrue : valueIfFalse
```

Read the `?` as "then" and the `:` as "otherwise".

With `if / else`:

```javascript
let isBirthday = true;
let greeting;

if (isBirthday) {
  greeting = "Happy birthday!";
} else {
  greeting = "Good morning!";
}
```

With the ternary, same result:

```javascript
let isBirthday = true;
let greeting = isBirthday ? "Happy birthday!" : "Good morning!";

console.log(greeting); // Happy birthday!
```

---

# Chapter XIII – JavaScript Developer Tools

DevTools is a suite of debugging and diagnostic software built directly into modern web browsers. The Developer Tools are useful for running JavaScript code, editing HTML and CSS styles without having to refresh the page, and viewing performance data. In this case we are using the Chrome browser. There are some differences between DevTools browsers but after you learn one, the others would be much easier to understand. 

**Opening DevTools**

1. Keyboard shortcut `F12` or `Ctrl + Shift + I`;
2. Right-click on a webpage and select `Inspect`;
3. `Chrome Menu` > `More Tools` > `Developer Tools`.

## Debugging in the browser

Debugging is the process of finding and fixing errors within a script. All modern browsers and most other environments support debugging tools – a special UI in developer tools that makes debugging much easier. 

### The "Sources panel" in DevTools

**The Sources panel has 3 parts:**

1. The File Navigator pane lists HTML, JavaScript, CSS and other files, including images that are attached to the page. Chrome extensions may appear here too.
2. The Code Editor pane shows the source code.
3. The JavaScript Debugging pane is for debugging.

## Console and Breakpoints

If we press `Esc`, then a console opens below. You can try to write your code here. On the left, in the `Page` section you can open a `.js` file, within that file you should see the lines of the code, and each line with its own number. If you select one of this numbers you create a **breakpoint**. 
A *breakpoint* is a point of code where the debugger will automatically pause the JavaScript execution (from the point).

We can also use the `debugger` command to pause the code:

```javascript
function hello(name) {
  let phrase = `Hello, ${name}!`;

  debugger;  // <-- the debugger stops here

  say(phrase);
}
```

There are multiple methods to make breakpoints. While the code is paused, we can examine current variables, execute commands in the console etc. In other words, we can debug it.

You can select multiple section to break lines, for example: from number 1 to 5. We can always find a list of breakpoints in the right panel. That’s useful when we have many breakpoints in various files. It allows us to:

- Quickly jump to the breakpoint in the code (by clicking on it in the right panel).
- Temporarily disable the breakpoint by unchecking it.
- Remove the breakpoint by right-clicking and selecting Remove.
- …And so on.

## Pause and look around

After you selected a function, for example, reload the page `(F5)`. As the breakpoint is set, the execution pauses for that lines. 
The informational dropdowns to the right (labeled with arrows). They allow you to examine the current code state:

1. **`Watch` – shows current values for any expressions.**
You can click the plus + and input an expression. The debugger will show its value, automatically recalculating it in the process of execution.

2. **`Call Stack` – shows the nested calls chain.**
If you click on a stack item the debugger jumps to the corresponding code, and all its variables can be examined as well.

3. **`Scope` – current variables.**
`Local` shows local function variables. You can also see their values highlighted right over the source.
`Global` has global variables (out of any functions).
There’s also `this` keyword there that we didn’t study yet, but we’ll do that soon.

## Tracing the execution

There are buttons for it at the top of the right panel:

- **“Resume”: continue the execution, hotkey `F8`.**
  Resumes the execution. If there are no additional breakpoints, then the execution just continues and the debugger loses control.

- **“Step”: run the next command, hotkey `F9`.**
  Run the next statement. If we click it now, alert will be shown.
  Clicking this again and again will step through all script statements one by one.

- **“Step over”: run the next command, but don’t go into a function, hotkey `F10`.**
  Similar to the previous “Step” command, but behaves differently if the next statement is a function call (not a built-in, like alert, but a function of our own).
  If we compare them, the “Step” command goes into a nested function call and pauses the execution at its first line, while “Step over” executes the nested function call invisibly to us, skipping the function internals.
  The execution is then paused immediately after that function call.
  That’s good if we’re not interested to see what happens inside the function call.

- **“Step into”, hotkey `F11`.**
  That’s similar to “Step”, but behaves differently in case of asynchronous function calls. If you’re only starting to learn JavaScript, then you can ignore the difference, as we don’t have asynchronous calls yet.

  For the future, just note that “Step” command ignores async actions, such as setTimeout (scheduled function call), that execute later. The “Step into” goes into their code, waiting for them if necessary. See DevTools manual for more details.

- **“Step out”: continue the execution till the end of the current function, hotkey   `Shift+F11`.**
  Continue the execution and stop it at the very last line of the current function. That’s handy when we accidentally entered a nested call using *step*, but it does not interest us, and we want to continue to its end as soon as possible.

- **`enable/disable` all breakpoints.**
  That button does not move the execution. Just a mass on/off for breakpoints.

- **`enable/disable` automatic pause in case of an error.**
  When enabled, if the developer tools is open, an error during the script execution automatically pauses it. Then we can analyze variables in the debugger to see what went wrong. So if our script dies with an error, we can open debugger, enable this option and reload the page to see where it dies and what’s the context at that moment.

## CSS inspector

To understand how you can change the CSS of the page start with this:

1. Open the DevTool;
2. Select the `Inspector` on the top of the DevTool;
3. Select a random `<div>`;
4. in `Elements`>`Styles` you can find every property applied to your element, change it, see the layouts, box model etc.

There are many instructions of how to use the DevTools, you do not need to memorize these as this is just to gain awareness of how to debug on the browser. I recommend to look at the official Chrome DevTools docs, whenever you need to look up something, from this link: `https://developer.chrome.com/docs/devtools/css/reference/`

---

# Chapter XIV – Function Basics

## Function

A function holds a piece of code that does a specific task.

A function takes some data as input, the code inside the function does something with the data, and then the result is returned.

```javascript 
function favoriteAnimal(animal) {
    return animal + " is my favorite animal!"
}

const message = favoriteAnimal('Goat')
console.log(message)  

//Goat is my favorite animal!
```

1. `function`: the keyword to call a function, the declaration;
2. `favoriteAnimal`: the name of the function;
3. `(animal)`: the parameter;
4. `{return animal + " is my favorite animal!"}` the function body, code of the function;
5. `('Goat')`: the argument.

### How does it work?

In JavaScript, parameters are the items listed between the parentheses `()` in the function declaration. Function arguments are the actual values we decide to pass to the function.

In the example above, the function definition is written on the first line: function `favoriteAnimal(animal)`. The parameter, `animal`, is found inside the parentheses. We could just as easily replace `animal` with `pet`, `x`, or `blah`. But in this case, naming the parameter `animal` gives someone reading our code a bit of context so that they don’t have to guess what `animal` may eventually contain.

By putting `animal` inside the parentheses of the `favoriteAnimal` function declaration, we are telling JavaScript that we will send some value *(an argument)* to our `favoriteAnimal` function. This means that `animal` is just a placeholder for some future value.

In the fifth line, `favoriteAnimal('Goat')` is where we are calling our `favoriteAnimal` function and passing the value `'Goat'` inside that function call. Here, `'Goat'` is our **argument**. We are telling the `favoriteAnimal` function, “Please send `'Goat'` to the `favoriteAnimal` function and use `'Goat'` wherever the `animal` placeholder is.”

Make note that, while we are storing the outcome of `favoriteAnimal('Goat')` inside the message variable, and later passing message as an argument for `log()`, it is also possible to pass in a function call as an argument in a different function call.

```javascript
function favoriteAnimal(animal) {
    return animal + " is my favorite animal!"
}

console.log(favoriteAnimal('Goat'))
```

In the example above, we pass in `favoriteAnimal('Goat')` as an argument in `log()`. When doing so, the return value of the `favoriteAnimal('Goat')` function call (the string "Goat is my favorite animal!") is used as the argument for `log()`, without first storing it in a separate variable.

Keep this possibility in mind because you’ll be passing in function calls as arguments somewhat often. If we just called `favoriteAnimal('Goat')` on its own without passing it as an argument for `console.log` to print it’s return value, it would still return that string… to nowhere. Nothing would appear in the console, nor would the string get stored in a variable.

### Local variables

A variable declared inside a function is only visible inside that function.

```javascript
function showMessage() {
  let message = "Hello, I'm JavaScript!"; // local variable

  alert( message );
}

showMessage(); // Hello, I'm JavaScript!

alert( message ); // <-- Error! The variable is local to the function
```

### Outer variables

A function can access an outer variable as well, for example:

```javascript 
let userName = 'John';

function showMessage() {
  let message = 'Hello, ' + userName;
  alert(message);
}

showMessage(); // Hello, John
```

### Outer and local variables

A function can access an outer variable as well, for example:

```javascript 
let userName = 'John';

function showMessage() {
  let message = 'Hello, ' + userName; 
  alert(message);
}

showMessage(); // Hello, John
```

The function has full access to the outer variable. It can modify it as well.

```javascript
let userName = 'John';

function showMessage() {
  userName = "Bob"; // (1) changed the outer variable

  let message = 'Hello, ' + userName;
  alert(message);
}

alert( userName ); // John before the function call

showMessage();    // we are calling the function

alert( userName ); // Bob, the value was modified by the function
```

**The outer variable is only used if there’s no local one.**

If a same-named variable is declared inside the function then it shadows the outer one. For instance, in the code below the function uses the local userName. The outer one is ignored:

```javascript
let userName = 'John';

function showMessage() {
  let userName = "Bob"; // declare a local variable. This local userName is different from the first that we declared. They are not the same anymore.

  let message = 'Hello, ' + userName; // Bob
  alert(message);
}

// the function will create and use its own userName
showMessage();

alert( userName ); // John, unchanged, the function did not access the outer variable
```

### Parameters

We can pass arbitrary data to functions using parameters.
In the example below, the function has two parameters: from and text.

```javascript
function showMessage(from, text) { // parameters: from, text
  alert(from + ': ' + text);
}

showMessage('Ann', 'Hello!'); // Ann: Hello! (*)
showMessage('Ann', "What's up?"); // Ann: What's up? (**)
```

Here’s one more example: we have a variable from and pass it to the function. Please note: the function changes from, but the change is not seen outside, because a function always gets a copy of the value:

```javascript
function showMessage(from, text) {

  from = '*' + from + '*'; // make "from" look nicer

  alert( from + ': ' + text );
}

let from = "Ann";

showMessage(from, "Hello"); // *Ann*: Hello

// the value of "from" is the same, the function modified a local copy
alert( from ); // Ann
```

When a value is passed as a function parameter, it’s also called an argument.

- A parameter is the variable listed inside the parentheses in the function declaration (it’s a declaration time term).
- An argument is the value that is passed to the function when it is called (it’s a call time term).

### Default values 

If a function is called, but an argument is not provided, then the corresponding value becomes undefined.
For instance, the aforementioned function showMessage(from, text) can be called with a single argument:

```javascript
showMessage("Ann");
```

That’s not an error. Such a call would output `"*Ann*: undefined"`. As the value for `text` isn’t passed, it becomes `undefined`.

We can specify the so-called “default” (to use if omitted) value for a parameter in the function declaration, using =:

```javascript
function showMessage(from, text = "no text given") {
  alert( from + ": " + text );
}

showMessage("Ann"); // Ann: no text given
```

Now if the `text` parameter is not passed, it will get the value `"no text given"`.
The default value also jumps in if the parameter exists, but strictly equals `undefined`, like this:

```javascript
showMessage("Ann", undefined); // Ann: no text given
```

Here `"no text given"` is a string, but it can be a more complex expression, which is only evaluated and assigned if the parameter is missing. So, this is also possible:

```javascript
function showMessage(from, text = anotherFunction()) {
  // anotherFunction() only executed if no text given
  // its result becomes the value of text
}
```

#### Alternative default parameters

Sometimes it makes sense to assign default values for parameters at a later stage after the function declaration.

```javascript
function showMessage(text) {
  // ...

  if (text === undefined) { // if the parameter is missing
    text = 'empty message';
  }

  alert(text);
}

showMessage(); // empty message
```

…Or we could use the || operator:

```javascript
function showMessage(text) {
  // if text is undefined or otherwise falsy, set it to 'empty'
  text = text || 'empty';
  ...
}
```

### Returning a value

A function can return a value back into the calling code as the result.

```javascript
function sum(a, b) {
  return a + b;
}

let result = sum(1, 2);
alert( result ); // 3
```

The directive return can be in any place of the function. When the execution reaches it, the function stops, and the value is returned to the calling code (assigned to result above).

There may be many occurrences of return in a single function. For instance:

```javascript
function checkAge(age) {
  if (age >= 18) {
    return true;
  } else {
    return confirm('Do you have permission from your parents?');
  }
}

let age = prompt('How old are you?', 18);

if ( checkAge(age) ) {
  alert( 'Access granted' );
} else {
  alert( 'Access denied' );
}
```

It is possible to use return without a value. That causes the function to exit immediately.

For example:

```javascript
function showMovie(age) {
  if ( !checkAge(age) ) {
    return;
  }

  alert( "Showing you the movie" ); // (*)
  // ...
}
```

In the code above, if checkAge(age) returns false, then showMovie won’t proceed to the alert.
**Never add a newline between return and the value.** JavaScript assumes a semicolon after return.

### Naming a function

Functions are actions, so their name is usually a verb. It should be brief, accurate, and describe what the function does.

A common practice is to start the name with a verb prefix. The team should agree on what each prefix means:

* `show…` – shows something
* `get…` – returns a value
* `calc…` – calculates something
* `create…` – creates something
* `check…` – checks something and returns a boolean

#### One function – one action

A function should do exactly what is suggested by its name, no more. Two independent actions usually deserve two functions, even if they are usually called together (in that case we can make a 3rd function that calls those two).

### Methods and functions are different

A function is a recipe that stands on its own. A method is a function that belongs to an object.

**Function:**

```javascript
function sayHi() {
  alert("Hi");
}

sayHi();
```

**Method**

```javascript
let user = {
  name: "John",
  sayHi() {
    alert("Hi");
  }
};

user.sayHi();
```

You call it with a dot, because it lives inside an object. There are many methods ready to go in your browser like: `console.clear()` it works because the browser creates the console object and puts `clear()` inside it.

---

# Chapter XV – Events vs Properties in JavaScript

## Core Difference

| | Event | Property |
|---|---|---|
| What it is | Something that happens over time (a user action) | A piece of data stored inside an object |
| Answers | *"When?"* | *"Which / how much / what is it like?"* |
| Example | `"keydown"` | `event.key` |
| Where it is used | As an argument of `addEventListener` | After the dot, on an object |

**Summary:** An event (`"keydown"`) is a string name that tells the browser **when** to act. A property (`event.key`) is information the browser has already written into an object, and you **read** it.

---

## Events Are Strings

`"keydown"` is always a plain string. It never turns into an action by itself. It is just text that `addEventListener` knows how to interpret as the name of an event.

The action is not in the string. It is in the **method that receives it**. The meaning depends on who receives the string, not on the string itself.

```js
console.log("keydown");
// prints the text "keydown", nothing else happens

textBox.addEventListener("keydown", logKey);
// addEventListener recognizes "keydown" as an event name and listens for it
```

### Storing the event name in a variable

A variable holding an event name is still a string. It works because `addEventListener` receives the same text.

```js
let patata = "keydown";
textBox.addEventListener(patata, logKey);   // identical to using "keydown"
```

If the variable held an unknown name such as `"pippo"`, nothing would happen, because the browser does not know that event. JavaScript does not raise an error in this case.

### Common events

| Event name | When it fires |
|---|---|
| `"keydown"` | A key is pressed |
| `"keyup"` | A key is released |
| `"click"` | The element is clicked |
| `"mouseover"` | The mouse moves over the element |
| `"submit"` | A form is submitted |

---

## Properties

A property is a labelled piece of data inside an object. It is read with the dot and **without parentheses**.

- `event` is the box (the object).
- `key` is a **label** inside the box.
- The value under that label (`"a"`, `"Enter"`) is the pressed key.

The browser creates the `event` object and fills in `key`. The programmer does not assign it, only reads it with `event.key`.

Note: `key` is the name of the label, not the key itself. In this context "key" means a **keyboard key**.

### Examples of properties

**Keyboard event object:**

```js
event.key        // "a"        the character/key pressed
event.code       // "KeyA"     the physical key
event.shiftKey   // true/false whether Shift was held
```

**String:**

```js
"ciao".length    // 4
```

**Page element (like `textBox`):**

```js
textBox.value    // the text typed inside the box
textBox.id       // the element's id
```

**Mouse event (`"click"`):**

```js
event.clientX    // horizontal position of the click
event.clientY    // vertical position of the click
```

---

## How `"keydown"` and `event.key` Relate

Nothing is transferred from `"keydown"` to `event.key`. They are linked by the fact that the event happened.

1. `addEventListener("keydown", logKey)` tells the browser: *when a keydown happens, call `logKey`*. The job of `"keydown"` ends here: it only says **when**.
2. The user presses a key.
3. The browser creates an `event` object describing that keydown, with `key` already filled in.
4. The browser calls `logKey` and passes the object into the `event` parameter.
5. Inside the function, `event.key` reads the pressed key.

**Analogy:** `"keydown"` is telling the doorman *"call me when the doorbell rings"*. `event.key` is the note the doorman brings saying **who** rang.

---

## Quick Reference

| Term | Definition | Example |
|---|---|---|
| Variable | A name that points to a value | `textBox` |
| Function | A block of code with a name that runs when called | `logKey` |
| Parameter | Placeholder name for what a function receives (written in the definition) | `event` in `function logKey(event)` |
| Argument | The actual value passed to a function (given at the call) | `"keydown"` and `logKey` in `addEventListener(...)` |
| Object | A container grouping properties and methods | `event`, `console`, `textBox` |
| Property | A data value inside an object, read without parentheses | `event.key` |
| Method | A function inside an object, called with parentheses | `console.log()`, `textBox.addEventListener()` |
| Event | A situation the browser recognizes, referred to by name as a string | `"keydown"` |

## RECAP: Line-by-Line Walkthrough

```js
const textBox = document.querySelector("input");

function logKey(event) {
  console.log(`You pressed "${event.key}".`);
}

textBox.addEventListener("keydown", logKey);
```

### Line 1: `const textBox = document.querySelector("input");`

**When it runs:** immediately, when the page loads the script.

| Part | What it is | Who chose the name |
|---|---|---|
| `const` | Keyword that creates a variable that can't be reassigned | JavaScript (fixed) |
| `textBox` | **Variable**: a name that points to a value | **Me** |
| `=` | Stores the value on the right into the variable on the left | JavaScript (fixed) |
| `document` | **Object** provided by the browser, representing the whole page | Browser (fixed) |
| `.` | "Enter the object and take this thing" | JavaScript (fixed) |
| `querySelector` | **Method** of `document`: searches the page for an element | Browser (fixed) |
| `"input"` | **Argument**: a string telling `querySelector` what to look for | The tag name is fixed by HTML |

**How it works:** `querySelector("input")` finds the text box on the page and returns it as an **object**. That object is stored in the variable `textBox`. From then on, `textBox` is the text box in the code.

---

### Line 2: `function logKey(event) {`

**When it runs:** the definition is read at load, but **the code inside does not run yet**. It runs only when the function is called.

| Part | What it is | Who chose the name |
|---|---|---|
| `function` | Keyword: "I am declaring a function" | JavaScript (fixed) |
| `logKey` | **Function** name | **Me** |
| `(event)` | **Parameter**: placeholder name for what the function will receive | **Me** (could be `pippo`) |
| `{` | Opens the function body | JavaScript (fixed) |

**How it works:** this is a recipe with a name. `event` is an empty box with a label. It gets filled **only when the function is called**.

---

### Line 3: `` console.log(`You pressed "${event.key}".`); ``

**When it runs:** every time `logKey` is called, never before.

#### `console.log(...)`

| Part | What it is |
|---|---|
| `console` | **Object** provided by the browser (the developer console) |
| `.` | Enter the object |
| `log` | **Method** of `console`: a function stored inside the object |
| `( ... )` | "Execute now", holds the **argument** |

A method is **a function stored inside an object**. It is recognized by **dot + parentheses**.

#### The backticks

Backticks create a **template literal**: a string that allows values to be inserted inside it. Normal quotes do not allow this.

#### `${event.key}`

| Part | What it is |
|---|---|
| `${ }` | JavaScript syntax: "calculate what's inside and insert the result into the string" |
| `event.key` | The thing being calculated |

#### `event.key`

| Part | What it is | Who decides the name |
|---|---|---|
| `event` | **Object**: the parameter, holding information about what happened | I chose the parameter name |
| `.` | Enter the object | Fixed |
| `key` | **Property**: a labelled data value inside the object, holding the pressed key (`"a"`, `"Enter"`, `"5"`) | **The browser** (must be written exactly) |

- No parentheses, so it is a property: a value is **read**, nothing is executed.
- "key" means a **keyboard key**.
- Nobody assigns `key`. **The browser creates the `event` object and fills in `key` before calling the function.** The code only reads it.

#### The rest of the string

`You pressed "` and `".` are plain text, printed as they are.

**Result:** if the user pressed `a`, the console prints `You pressed "a".`

---

### Line 4: `}`

Closes the function body. Everything between `{` and `}` runs when the function is called.

---

### Line 5: `textBox.addEventListener("keydown", logKey);`

**When it runs:** once, at page load. It **registers** the function and prints nothing.

| Part | What it is | Who chose the name |
|---|---|---|
| `textBox` | The **object** (the text box) stored in the variable | Me (variable name) |
| `.` | Enter the object | Fixed |
| `addEventListener` | **Method** of `textBox`: "start listening for something on me" | Browser (fixed) |
| `"keydown"` | **Argument 1**: a **string** that is the **name of an event** | Browser (fixed, must exist) |
| `,` | Separates the two arguments, nothing else | Fixed |
| `logKey` | **Argument 2**: the **function** to call when the event happens | Me (name from line 2) |

#### Key details

- **`"keydown"` is just a string.** `addEventListener` interprets it as an event name because it is the method that receives it. It answers only **"when?"**. A typo (`"keydwon"`) gives no error: it simply never fires.
- **`logKey` has no parentheses.** Without them, the function itself is passed ("call it yourself later"). With `logKey()` it would run immediately, which is wrong here.
- **Nothing is transferred from `"keydown"` to `event.key`.** They are linked only by the fact that the event happened.

---

## What Happens Over Time

| Step | When | What happens |
|---|---|---|
| 1 | Page load | `textBox` points to the text box object |
| 2 | Page load | `logKey` is defined but not run |
| 3 | Page load | `addEventListener` registers: "on keydown in this box, call `logKey`". Nothing is printed |
| 4 | User presses `a` | The browser notices the **event** `keydown` |
| 5 | Immediately | The browser **creates a new `event` object** with `key: "a"` and other properties |
| 6 | Immediately | The browser **calls `logKey`** and passes the object into the parameter `event` (argument → parameter) |
| 7 | Inside the function | `event.key` reads `"a"` |
| 8 | Inside the function | `console.log` prints `You pressed "a".` |
| 9 | User presses another key | Steps 4 to 8 repeat with a **new** `event` object |

**Analogy:** `"keydown"` is telling the doorman *"call me when the doorbell rings"*. `event.key` is the note the doorman brings saying **who** rang.

---

## Who Decided Each Name

**Invented by me (can be changed, but everywhere they appear):**
- `textBox` (variable)
- `logKey` (function)
- `event` (parameter)
- the text `You pressed ...`

**Decided by JavaScript or the browser (must be exact):**
- `const`, `function`
- `document`, `querySelector`
- `console`, `log`
- `addEventListener`
- `"keydown"` (event name)
- `key` (property of the event object)

**Test:** if renaming a word still works (as long as it is renamed everywhere), it was invented. If it breaks, it has a fixed meaning.

---

## Property vs Method

| | Property | Method |
|---|---|---|
| Contains | A **data value** | A **function** |
| Used with | Dot, **no** parentheses | Dot, **with** parentheses |
| Meaning | Read a piece of information (a noun) | Execute an action (a verb) |
| Examples | `event.key`, `"ciao".length`, `textBox.value` | `console.log()`, `textBox.addEventListener()`, `"ciao".toUpperCase()` |

The dot always means "enter the object and take this thing". The parentheses decide whether that thing is also executed.

---

## Parameter vs Argument

- **Parameter** = the empty box with a label, written in the **definition**.
- **Argument** = what is put inside the box, given at the **call**.

```js
function saluta(nome) {      // "nome" = parameter
  console.log("Ciao " + nome);
}

saluta("Marco");             // "Marco" = argument
```

In the main example, the parameter is `event`. The argument (the object with the key info) is passed by the browser when the user presses a key.

---

## Vocabulary Summary

| Term | Definition | In this code |
|---|---|---|
| Variable | A name that points to a value | `textBox` |
| Object | A container grouping properties and methods | `document`, `textBox`, `console`, `event` |
| Function | A named block of code that runs when called | `logKey` |
| Parameter | Placeholder for what a function receives | `event` |
| Argument | The actual value passed to a function | `"input"`, `"keydown"`, `logKey` |
| Method | A function stored inside an object | `querySelector`, `log`, `addEventListener` |
| Property | A data value stored inside an object | `key` |
| Event | A situation the browser recognizes, named by a string | `"keydown"` |

---

# Chapter XVI – Important Function Info

## Function scope and conflicts

When you create a function, the variables and other things defined inside the function are inside their own separate scope. This means that they are locked away in their own separate compartment, unreachable from code outside the function.

The top-level outside all your functions is called the **global scope**. Values defined in the global scope are accessible from everywhere in the code.

JavaScript works like this mainly for security and organization. Sometimes you don't want variables to be accessible from everywhere in the code. External scripts called in from elsewhere could mess with your code and cause problems if they use the same variable names, causing conflicts. This might be done maliciously or just by accident.

## Return value

Return values are the values that a function returns when it completes. A return value is used where the function is an intermediate step in a calculation of some kind. You want to get to a final result, which involves some values that need to be calculated by a function. After the function calculates the value, it can return the result so it can be stored in a variable; and you can use this variable in the next stage of the calculation.

To return a value from a custom function, you need to use the return keyword.

```javascript
function random(number) {
  return Math.floor(Math.random() * number);
}
```

or 

```javascript
function random(number) {
  const result = Math.floor(Math.random() * number);
  return result;
}
```

The first version is quicker to write, because it does not include a new variable and therefore is more compact.

We are returning the result of the calculation Math.floor(Math.random() * number) each time the function is called. This return value appears at the point the function was called, and the code continues.

## Function expressions 

A function expression allows us to create a new function in the middle of any expression.

```javascript
let sayHi = function() {
  alert( "Hello" );
};
```

Here we can see a variable sayHi getting a value, the new function, created as function() { alert("Hello"); }.

As the function creation happens in the context of the assignment expression (to the right side of =), this is a Function Expression.

Please note, there’s **no name after the `function` keyword**. Omitting a name is allowed for Function Expressions.

Here we immediately assign it to the variable, so the meaning of these code samples is the same: “create a function and put it into the variable `sayHi`”.

In more advanced situations, that we’ll come across later, a function may be created and immediately called or scheduled for a later execution, not stored anywhere, thus remaining anonymous.

### Callback functions

Callback functions is when you use functions as arguments in other functions:

```javascript
function ask(question, yes, no) {
  if (confirm(question)) yes()
  else no();
}

function showOk() {
  alert( "You agreed." );
}

function showCancel() {
  alert( "You canceled the execution." );
}

// usage: functions showOk, showCancel are passed as arguments to ask
ask("Do you agree?", showOk, showCancel);
```

The arguments `showOk` and `showCancel` of `ask` are called callback functions or just callbacks.
We can use Function Expressions to write an equivalent, shorter function:

```javascript
function ask(question, yes, no) {
  if (confirm(question)) yes()
  else no();
}

ask(
  "Do you agree?",
  function() { alert("You agreed."); },
  function() { alert("You canceled the execution."); }
);
```

## Function Expression vs Function Declaration

1. Function Declaration: a function, declared as a separate statement, in the main code flow:

```javascript
// Function Declaration
function sum(a, b) {
  return a + b;
}
```

2. Function Expression: a function, created inside an expression or inside another syntax construct. Here, the function is created on the right side of the “assignment expression” `=`:

```javascript
// Function Expression
let sum = function(a, b) {
  return a + b;
};
```

**A Function Expression is created when the execution reaches it and is usable only from that moment.**

- Function expression: the function only exists once the execution reaches that line. Calling it before that line gives an error, so the order matters.

- Function declaration: JavaScript creates it in a preparation stage, before running any code, so you can call it even if it’s written lower down in the file.

**When a Function Declaration is within a code block, it’s visible everywhere inside that block. But not outside of it.**

```javascript
let age = prompt("What is your age?", 18);

// conditionally declare a function
if (age < 18) {

  function welcome() {
    alert("Hello!");
  }

} else {

  function welcome() {
    alert("Greetings!");
  }

}

// ...use it later
welcome(); // Error: welcome is not defined
```

That’s because a Function Declaration is only visible inside the code block in which it resides.

```javascript
let age = 16; // take 16 as an example

if (age < 18) {
  welcome();               // \   (runs)
                           //  |
  function welcome() {     //  |
    alert("Hello!");       //  |  Function Declaration is available
  }                        //  |  everywhere in the block where it's declared
                           //  |
  welcome();               // /   (runs)

} else {

  function welcome() {
    alert("Greetings!");
  }
}

// Here we're out of curly braces,
// so we can not see Function Declarations made inside of them.

welcome(); // Error: welcome is not defined
```

The correct approach to make `welcome` visible outside of `if` is to use a Function Expression and assign welcome to the variable that is declared outside of if and has the proper visibility.

```javascript
let age = prompt("What is your age?", 18);

let welcome;

if (age < 18) {

  welcome = function() {
    alert("Hello!");
  };

} else {

  welcome = function() {
    alert("Greetings!");
  };

}

welcome(); // ok now
```

Or we could simplify it even further using a question mark operator ?:

```javascript
let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  function() { alert("Hello!"); } :
  function() { alert("Greetings!"); };

welcome(); // ok now
```

## Arrow functions 

```javascript
let func = (arg1, arg2, ..., argN) => expression;
```

This creates a function func that accepts arguments arg1..argN, then evaluates the expression on the right side with their use and returns its result.

```javascript
let sum = (a, b) => a + b;

/* This arrow function is a shorter form of:

let sum = function(a, b) {
  return a + b;
};
*/

alert( sum(1, 2) ); // 3
```
If we have only one argument, then parentheses around parameters can be omitted, making that even shorter.

```javascript
let double = n => n * 2;
// roughly the same as: let double = function(n) { return n * 2 }

alert( double(3) ); // 6
```

If there are no arguments, parentheses are empty, but they must be present:

```javascript
let sayHi = () => alert("Hello!");

sayHi();
```

Arrow functions can be used in the same way as Function Expressions.

```javascript


let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  () => alert('Hello!') :
  () => alert("Greetings!");

welcome();
```

---

# Chapter XVII – JavaScript Call Stack

The **Call Stack** is a mechanism that the JavaScript engine uses to keep track of function calls. It tells the engine what function is currently being run and what functions are invoked from within it.

## Key Concepts

* **Single-Threaded:** JavaScript has a single call stack, meaning it executes one task at a time (synchronous execution).
* **LIFO Principle:** It operates on a **LIFO** (*Last In, First Out*) data structure. The last function pushed into the stack is the first one popped out upon completion.
* **Execution Contexts:** It manages both the *Global Execution Context* and individual *Function Execution Contexts*.

---

## Code Example

```javascript
function add(a, b) {
    return a + b;
}

function average(a, b) {
    return add(a, b) / 2;
}

let result = average(10, 20);
console.log(result); // 15
```

### Execution Flow

1. **Global Context:** When the script starts, the global execution context (`main()`) is pushed onto the stack.
2. **Push `average()`:** `average(10, 20)` is invoked and pushed to the top of the stack.
3. **Push `add()`:** Inside `average()`, `add(10, 20)` is invoked and pushed above `average()`.
4. **Pop `add()`:** `add()` finishes, returns `30`, and is popped off the stack.
5. **Pop `average()`:** `average()` resumes, computes `30 / 2`, returns `15`, and is popped off the stack.
6. **Empty Stack:** Once the script ends, the global context is removed and the stack is empty.

---

## Stack Overflow

A **Stack Overflow** occurs when the number of execution contexts exceeds the maximum size allocated for the call stack, typically caused by infinite recursion without a base condition:

```javascript
function recursiveFunction() {
    recursiveFunction(); // Infinite self-invocation
}

recursiveFunction(); 
// Uncaught RangeError: Maximum call stack size exceeded
```

---

# Chapter XVIII – Problem Solving

This is the most important skill a developer needs. Problem solving is the core thing software developers do.

## Understand the problem

The first step to solving a problem is understanding exactly what the problem is. If you don’t understand the problem, you won’t know when you’ve successfully solved it and may waste a lot of time on a wrong solution.

To gain clarity and understanding of the problem, write it down on paper, reword it in plain English until it makes sense to you, and draw diagrams if that helps. When you can explain the problem to someone else in plain English, you understand it.

## Plan

Now that you know what you’re aiming to solve, don’t jump into coding just yet. It’s time to plan out how you’re going to solve it first.

Some of the questions you should answer at this stage of the process:

  -  Does your program have a user interface? What will it look like? What functionality will the interface have? Sketch this out on paper.
  -  What inputs will your program have? Will the user enter data or will you get input from somewhere else?
  -  What’s the desired output?
  -  Given your inputs, what are the steps necessary to return the desired output?

The last question is where you will write out an algorithm to solve the problem. You can think of an algorithm as a recipe for solving a particular problem. It defines the steps that need to be taken by the computer to solve a problem in pseudocode.

## Pseudocode

Pseudocode is a technique used to describe the distinct steps of an algorithm in a way that’s easy for anyone with basic programming knowledge to understand. It helps you slow down and think through the steps your program will have to go through to solve the problem.

For example (these are subproblems):

1. When the user inputs a number
2. Initialize a counter variable and set its value to zero
3. While counter is smaller than user inputted number increment the counter by one
4. Print the value of the counter variable

At its core, pseudocode is the ability to represent six programming constructs (always written in uppercase): SEQUENCE, CASE, WHILE, REPEAT-UNTIL, FOR, and IF-THEN-ELSE. These constructs — also called keywords — are used to describe the control flow of the algorithm.

- SEQUENCE represents linear tasks sequentially performed one after the other.
- WHILE is a loop with a condition at its beginning.
- REPEAT-UNTIL is a loop with a condition at the bottom.   
- FOR is another way of looping.   
- IF-THEN-ELSE is a conditional statement changing the flow of the algorithm.
- CASE is the generalization form of IF-THEN-ELSE. 

### How to Write Pseudocode

1. Always capitalize the initial word (often one of the main six constructs).
2. Make only one statement per line.
3. Indent to show hierarchy, improve readability and show nested constructs.
4. Always end multi-line sections using any of the END keywords (ENDIF, ENDWHILE, etc.).
5. Keep your statements programming language independent.
6. Use the naming domain of the problem, not that of the implementation. For instance: “Append the last name to the first name” instead of “name = first+last.”
7. Keep it simple, concise and readable.

## Divide and conquer

Many beginners try to solve the big problem in one go. Don’t do this. If the problem is sufficiently complex, you’ll get yourself tied in knots and make life a lot harder for yourself. Decomposing problems into smaller and easier to solve subproblems is a much better approach. Decomposition is the main way to deal with complexity, making problems easier and more approachable to solve and understand.

It’s important to remember that you might not know all the steps that you might need up front, so your algorithm may be incomplete—this is fine. Getting started with and solving one of the subproblems you have identified in the planning stage often reveals the next subproblem you can work on. Or, if you already know the next subproblem, it’s often simpler with the first subproblem solved.

The complete guide step by step is on this page: https://www.theodinproject.com/lessons/foundations-problem-solving

### Good recommendations

- Computers are not smarter than a shoe. Programming is about explaining things to the idiot computer.
- Computer languages have about 100 words. The syntax is painfully rigid.
- The secret isn't code, the secret is algorithms and data.
- Write out the concepts first, then convert them to code.
- If you're lost in coding, it's probably because you shouldn't be coding yet.
- First you need to understand the problem you're trying to solve. Don't jump straight to coding without understanding algorithms.
- Having goals is good, but if goals lead to inevitable failure and defeat, maybe pick something else...
- No matter what, do not feel like an idiot.
- Comments are not there to explain the code to programmers, code is there to explain the comments to the computer.
- The coding part is the easy part. The algorithm part is the hard part.
- If you're really confused, find someone that feels comfortable and make them uncomfortable.
- Did you tell it to do it incorrectly, or did you tell it to do the wrong thing?
- Don't start with a solution. Don't try to solve a problem you don't understand.

---

# Chapter XIX – Understanding Errors 

**Core idea:** Error messages look scary, but they tell you what went wrong and where. Learning to read them lets you debug effectively, ask for useful help, and keep moving when you're stuck.

## Anatomy of an error

An error is a built-in JS object with a **type** and a **message**, plus location info:

| Part | What it tells you | Example |
|---|---|---|
| **Type** | The category of problem | `ReferenceError` |
| **Message** | The specific reason | `c is not defined` |
| **File and line** (sometimes column) | Where to look | `at script.js:4:13` |
| **Stack trace** | The chain of function calls that led to the error | `add()` ← `print()` ← line 12 |

The type and the message matter equally. Two `ReferenceError`s can have completely different causes, such as `c is not defined` versus `can't access lexical declaration 'X' before initialization`.

## Most common errors

| Error | When it happens | Bad code | Fix |
|---|---|---|---|
| **SyntaxError** | The code breaks JavaScript's grammar rules | `console.log "Hello"` | `console.log("Hello")` |
| **ReferenceError** | You use a variable that doesn't exist in the current scope, or you misspelled it | `console.log(c);` with no `c` declared | Declare `c`, or fix the typo |
| **TypeError** | You use a value in a way its type doesn't allow, such as calling a method it doesn't have | `"Hello".push("World")` → `str1.push is not a function` | Use the right method: `"Hello".concat("World")` |

## Examples

**1. ReferenceError (a typo)**

```javascript
const userName = "Ana";
console.log(username); // ReferenceError: username is not defined
```

JavaScript is case-sensitive, so `username` and `userName` are different variables.

**2. SyntaxError (a missing bracket)**

```javascript
function greet() {
  console.log("Hi");
// SyntaxError: Unexpected end of input
```

The closing `}` is missing.

**3. TypeError (the wrong data type)**

```javascript
const count = 5;
count.toUpperCase(); // TypeError: count.toUpperCase is not a function
```

`toUpperCase` is a string method, and `count` is a number.

**4. Reading a stack trace**

```javascript
function add() { return c; }   // 2. error happens here
function print() { add(); }    // 3. called by print
print();                       // 4. started here
```

Read the trace from top to bottom to follow the error back to where the call chain began.

## Where beginners struggle

The first three come straight from the lesson, and the rest are common in practice.

- **Being scared of error messages.** The lesson's main point is to treat the error as your friend.
- **"`.push` is a function, so why does it say it isn't?"** The method exists, but only on arrays, not on strings. With a `TypeError`, check what **data type** you're actually working with.
- **Treating warnings like errors.** Errors (usually red) stop your program. Warnings (usually yellow) flag potential problems and often don't break anything. Fix them when you can, but don't panic.
- **Reading only the type and ignoring the message** (or the reverse). You need both.
- **Looking in the wrong place.** The error line is where JavaScript noticed the problem. The real cause is sometimes earlier, especially with missing brackets.
- **Typos and capitalization.** `userName` and `username` are different, and so are `Console.log` and `console.log`.
- **Not using the stack trace.** In nested function calls, the trace shows how you got to the error.
- **Guessing instead of checking values.** `console.log()` shows what a variable really contains.

## The lesson's debugging process

1. Read the error message carefully.
2. Google the error, since StackOverflow and the MDN docs usually explain it.
3. Use the browser **debugger** (breakpoints, stepping through code, inspecting variables).
4. Use the **console**: `console.log()`, `console.table()`, `console.trace()`.

---

# Chapter XX – Clean Code

A significant amount of time is spent on reading code. This includes code written by other team members, code written by people who are no longer part of your team, and even code that you wrote two weeks ago. It is important to have an understanding of some methods to write clean code.

## camelCase

camelCase is a naming technique that allows writing multiple words together  without spaces or punctuation. So we can name our functions or variables like `timeOut`, `nextPage`, `setTimeOn`, etc. While not every language uses this convention, it’s very common in JavaScript so it’ll be a good example to follow.

## Naming functions and variables

You should always name things meaningfully. 

```javascript
const generateUserGreeting = function (name) {
  const greeting = "Hello ";
  return greeting + name;
};

generateUserGreeting("John");
```

```javascript
const x= function (z){
   const w = "Hello ";
return w +  z

 }

x("John");
```

In the first example we have a variable `greeting`, to which the parameter `name` is concatenated. The function is named `generateUserGreeting` and the function does what the name suggests. Nice, clean, and understandable.

In the second example the function is named x with variables like z, and w. Very confusing.

### Use consistent vocabulary

Variables of the same type ideally follow a consistent naming system. Consider the following examples from a game:

```javascript
// Consistent naming
function getPlayerScore();
function getPlayerName();
function getPlayerTag();
```

They all follow the same naming system of “get a thing”. Now consider the following:

```javascript
// Inconsistent naming
function getUserScore();
function fetchPlayerName();
function retrievePlayer1Tag();
```

**Variables should preferably begin with a noun or an *adjective*, as they typically represent “things”.**
**Functions represent actions so ideally begin with a *verb*.**

```javascript
// Preferable
const numberOfThings = 10;
const myName = "Thor";
const selected = true;

// Not preferable (these start with verbs, could be confused for functions)
const getCount = 10;
const showNorseGods = ["Odin", "Thor", "Loki"];

// Preferable
function getCount() {
  return numberOfThings;
}

// Not preferable (myName doesn't represent some kind of action)
function myName() {
  return "Thor";
}
```

### Use searchable and immediately understandable names

```javascript
setTimeout(stopTimer, 3600000);
```

What does the number 3600000 mean? Even if you know that javascript reads in milliseconds, you’d probably need a calculator or Google to figure out how many seconds or minutes it represents.

```javascript
const ONE_HOUR = 3600000; // Can even write as 60 * 60 * 1000;

setTimeout(stopTimer, ONE_HOUR);
```

The variable is declared with a descriptive name, and you don’t need to perform any calculations when reading this code.

### Indentation and line length

```javascript
// This line is a bit too long
let reallyReallyLongLine = something + somethingElse + anotherThing + howManyTacos + oneMoreReallyLongThing;

// You could format it like this
let reallyReallyLongLine =
  something +
  somethingElse +
  anotherThing +
  howManyTacos +
  oneMoreReallyLongThing;

// Or maybe like this
let anotherReallyReallyLongLine = something + somethingElse + anotherThing +
                                  howManyTacos + oneMoreReallyLongThing;
```

## Comments

Comments are a useful tool, but beginners tend to overuse them. Most of the time, clear code should speak for itself, and comments should only fill in what the code can’t say.

Code tells you how, comments tell you why. The code already shows what it does, so a comment that repeats it is just noise. A good comment explains the reason behind a decision, or something that isn’t obvious from reading the code

```javascript
// Bad: repeats what the code already says
// Add 1 to counter
counter = counter + 1;

// Good: explains a reason the code can't show
// The API counts pages from 1, but our array starts at 0
const pageIndex = apiPage - 1;
```

Try to make the code clear first. Before adding a comment, see if a better variable or function name removes the need for it. Add a comment only when the code can’t be made any clearer.

```javascript
// Needs a comment
// check if user is old enough
if (a >= 18) { ... }

// Doesn't need one
if (userAge >= MINIMUM_AGE) { ... }
```

Don’t use comments for things git already does.

- Don’t keep a change history in comments (who changed what, and when). Use git log.
- Don’t leave old code commented out. Delete it, since you can always get it back from your commits.
- Commenting something out while you test is fine, but clean it up afterwards.

Rules of thumb

- Don’t comment everything. More comments don’t make code more readable.
- If you feel the code is too confusing without comments, rewrite it before explaining it.
- Good comments are short, clear, and written for another person, not the computer.

---

# Chapter XXI – Loops

## Loops

Loops are a way to repeat the same code multiple times.

### `for` statement

A `for` loop repeats until a specified condition evaluates to false. 

```javascript
for (initialization; condition; afterthought)
  statement
```

When a `for` loop executes, the following occurs:

1. The initializing expression `initialization`, if any, is executed. This expression usually initializes one or more loop counters, but the syntax allows an expression of any degree of complexity. This expression can also declare variables.

2. The `condition` expression is evaluated. If the value of `condition` is true, **the loop statements execute**. Otherwise, the `for` loop terminates. (If the `condition` expression is omitted entirely, the `condition` is assumed to be true.)

3. The `statement` executes. To execute multiple statements, use a block statement (`{ }`) to group those statements.

4. If present, the update expression `afterthought` is executed. But only **after** the condition was `true` and the statement was executed.

5. Control returns to Step 2.

**Example:**

```javascript
for (let i = 0; i < 100; i++) {
  //code to repeat
}
```

1. Initialization (let i = 0): runs once, at the start. It creates the variable i and sets it to 0.
2. Condition (i < 100): checked before every repetition. If it’s true, the code inside runs. If it’s false, the loop stops.
3. Increment (i++): runs after every repetition and adds 1 to i.
 
### `do...while` statement

The do...while statement repeats until a specified condition evaluates to false.

```javascript
do
  statement
while (condition);
```

If condition is true, the statement executes again. At the end of every execution, the condition is checked. When the condition is false, execution stops, and control passes to the statement following do...while.

**Example:**

```javascript
let i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);
```

### `while` statement

A while statement executes its statements as long as a specified condition evaluates to true. A while statement looks as follows:

```js
while (condition)
  statement
```
If the condition becomes false, statement within the loop stops executing and control passes to the statement following the loop.

### `for...of` statement

```js
const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];

for (const cat of cats) {
  console.log(cat);
}
```

In this example, for (const cat of cats) says:

1. Given the collection cats, get the first item in the collection.
2. Assign it to the variable cat and then run the code between the curly braces {}.
3. Get the next item, and repeat Step 2 until you've reached the end of the collection.

We could rewrite that code like this:

```js
const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];

for (let i = 0; i < cats.length; i++) {
  console.log(cats[i]);
}
```

In this loop we're starting i at 0, and stopping when i reaches the length of the array. Then inside the loop, we're using i to access each item in the array in turn.

This works just fine, and in early versions of JavaScript, for...of didn't exist, so this was the standard way to iterate through an array. However, it offers more chances to introduce bugs into your code. For example:

- you might start i at 1, forgetting that the first array index is zero, not 1.
- you might stop at i <= cats.length, forgetting that the last array index is at length - 1.

For reasons like this, it's usually best to use for...of if you can.

### map() and filter()

You can use map() to do something to each item in a collection and create a new collection containing the changed items:

```js
function toUpper(string) {
  return string.toUpperCase();
}

const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];

const upperCats = cats.map(toUpper);

console.log(upperCats);
// [ "LEOPARD", "SERVAL", "JAGUAR", "TIGER", "CARACAL", "LION" ]
```

Here we pass a function into cats.map(), and map() calls the function once for each item in the array, passing in the item. It then adds the return value from each function call to a new array, and finally returns the new array. In this case the function we provide converts the item to uppercase, so the resulting array contains all our cats in uppercase.

You can use `filter()` to test each item in a collection, and create a new collection containing only items that match:

```js
function lCat(cat) {
  return cat.startsWith("L");
}

const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];

const filtered = cats.filter(lCat);

console.log(filtered);
// [ "Leopard", "Lion" ]
```

This looks a lot like map(), except the function we pass in returns a boolean: if it returns true, then the item is included in the new array. Our function tests that the item starts with the letter "L", so the result is an array containing only cats whose names start with "L".

### Exiting loops with break 

If you want to exit a loop before all the iterations have been completed, you can use the break statement.
Normally, a loop exits when its condition becomes falsy. But we can force the exit at any time using the special break directive. For example, the loop below asks the user for a series of numbers, “breaking” when no number is entered:

```js
let sum = 0;

while (true) {

  let value = +prompt("Enter a number", '');

  if (!value) break; // (*)

  sum += value;

}
alert( 'Sum: ' + sum );
```

The break directive is activated at the line (*) if the user enters an empty line or cancels the input. It stops the loop immediately, passing control to the first line after the loop. Namely, alert.

The combination “infinite loop + break as needed” is great for situations when a loop’s condition must be checked not in the beginning or end of the loop, but in the middle or even in several places of its body.

### Skipping iterations with `continue`

`continue` works like `break`, but instead of ending the loop, it skips the current iteration and moves on to the next one.

Example: The loop below uses continue to output only odd values:

```javascript
for (let i = 0; i < 10; i++) {

  // if true, skip the remaining part of the body
  if (i % 2 == 0) continue;

  alert(i); // 1, then 3, 5, 7, 9
}
```
For even values of i, the continue directive stops executing the body and passes control to the next iteration of for (with the next number). So the alert is only called for odd values.

---

# Chapter XXII – Arrays in JavaScript

## 1. What is an array?

An array is an **ordered list** of values. Each value has a position called an **index**, starting from **0**. Arrays can hold any type of value, even mixed.

```js
let empty = [];                                  // recommended
let colors = ["red", "green", "blue"];
let mixed = [42, "text", true, { id: 1 }, [1, 2]];
let alt = new Array("a", "b");                   // works, but rarely used
```

> Prefer `[]` over `new Array()`. The constructor has a trap: `new Array(3)` creates **3 empty slots**, not `[3]`.

A trailing comma is allowed, which makes adding lines easier:

```js
let tools = [
  "hammer",
  "saw",
  "drill",   // trailing comma is fine
];
```

## 2. Reading and changing elements

```js
let colors = ["red", "green", "blue"];

colors[0];                    // "red"
colors[2];                    // "blue"
colors[1] = "yellow";         // replace
colors[3] = "pink";           // add at the end of the list
colors.length;                // 4
```

### Getting the last element

```js
colors[colors.length - 1];    // classic way
colors.at(-1);                // modern way: negative index counts from the end
colors.at(-2);                // second to last
```

> `colors[-1]` does **not** work: it looks for a property named `"-1"` and returns `undefined`. Use `.at(-1)`.

## 3. Length

`length` is **the last index + 1**, not strictly the count of elements.

```js
let a = [];
a[99] = "x";
a.length;     // 100 (the other 99 slots are empty "holes")
```

`length` is writable:

```js
let nums = [1, 2, 3, 4, 5];

nums.length = 2;   // truncates: [1, 2]  (removed values are gone for good)
nums.length = 5;   // [1, 2, <3 empty items>]  (values do NOT come back)
nums.length = 0;   // simplest way to clear an array
```

## 4. Adding and removing: the four basic methods

| Method | Where | Action | Returns |
|--------|-------|--------|---------|
| `push(x)` | end | adds | new length |
| `pop()` | end | removes | removed element |
| `unshift(x)` | start | adds | new length |
| `shift()` | start | removes | removed element |

```js
let q = ["b", "c"];

q.push("d");       // ["b", "c", "d"]
q.pop();           // returns "d"  → ["b", "c"]
q.unshift("a");    // ["a", "b", "c"]
q.shift();         // returns "a"  → ["b", "c"]

q.push("x", "y");  // several at once: ["b", "c", "x", "y"]
```

### Stack and queue

- **Stack** (last in, first out): `push` + `pop`
- **Queue** (first in, first out): `push` + `shift`

### Why `push`/`pop` are faster than `shift`/`unshift`

Changing the **end** touches only one element. Changing the **start** forces the engine to **renumber every other element**, which gets slower as the array grows.

## 5. Looping over an array

```js
let fruits = ["apple", "orange", "plum"];

// 1. Classic for: gives you the index
for (let i = 0; i < fruits.length; i++) {
  console.log(i, fruits[i]);
}

// 2. for...of: gives you the elements (best for simple loops)
for (let fruit of fruits) {
  console.log(fruit);
}

// 3. forEach: callback with element, index, array
fruits.forEach((fruit, i) => console.log(i, fruit));
```

### How the classic `for` runs

```js
for (let i = 0; i < 3; i++) { /* body */ }
```

1. `let i = 0` runs **once**
2. check `i < 3`
3. run the body
4. run `i++` (**after** the body)
5. back to step 2

### Avoid `for...in` on arrays

```js
for (let key in fruits) { }   // works, but it's meant for object properties
```

It iterates over **all** enumerable properties (including non-index ones), it is slower, and it returns keys as strings. Use `for...of` instead.

## 6. Arrays are objects

An array is a special kind of **object**. That explains some odd behavior.

### Copy by reference

```js
let a = ["x", "y"];
let b = a;          // b points to the SAME array

b.push("z");
a;                  // ["x", "y", "z"]  ← changed too!

let copy = [...a];  // real (shallow) copy
let copy2 = a.slice();
```

### You can add named properties (but shouldn't)

```js
let list = [1, 2];
list.label = "my list";   // works, because an array is an object

list.length;              // still 2: named properties don't count
```

Doing this breaks the engine's array optimizations. Use arrays for **ordered lists**, objects for **named data**.

### Avoid these patterns

- Adding elements far beyond the end (`arr[99999] = 1`), which creates holes
- Filling the array in reverse order
- Mixing named properties and indexes

## 7. Multidimensional arrays (arrays of arrays)

```js
let grid = [
  [1, 2, 3],   // grid[0]
  [4, 5, 6],   // grid[1]
  [7, 8, 9]    // grid[2]
];

grid[0][1];    // 2  → row 0, column 1
grid[2][0];    // 7
```

Read it left to right: `grid[0]` is the first inner array, then `[1]` picks its second element.

| | col 0 | col 1 | col 2 |
|---|---|---|---|
| **row 0** | 1 | **2** | 3 |
| **row 1** | 4 | 5 | 6 |
| **row 2** | 7 | 8 | 9 |

Looping over every cell:

```js
for (let row of grid) {
  for (let cell of row) {
    console.log(cell);
  }
}
```

## 8. Arrays and strings: `toString`

Arrays convert to a comma-separated string:

```js
String([1, 2, 3]);    // "1,2,3"
[] + "";              // ""
[1] + "";             // "1"
[1, 2] + 1;           // "1,21"   (array → string, then concatenation)
```

Arrays have **no** `Symbol.toPrimitive` or useful `valueOf`, so every conversion falls back to `toString`. That's why `+` never "adds" arrays.

## 9. Comparing arrays

Arrays are objects, so comparison works by **reference**, not by content.

```js
[1] === [1];         // false (two different objects)
[] === [];           // false

let a = [1];
let b = a;
a === b;             // true (same object)
```

### Don't use `==` with arrays

```js
0 == [];             // true   (surprising!)
"0" == [];           // false
```

`[]` is converted to `""`, then to `0`, which creates confusing results.

### Comparing contents

Compare element by element:

```js
function sameArray(a, b) {
  return a.length === b.length && a.every((v, i) => v === b[i]);
}

sameArray([1, 2], [1, 2]);   // true
```

## 10. Common mistakes

1. **Expecting `length` to count real elements**: holes are included.
2. **Using `arr[-1]`**: use `arr.at(-1)`.
3. **Copying with `=`**: it copies the reference. Use `[...arr]`.
4. **Comparing arrays with `===` or `==`**: compare contents instead.
5. **Using `+` to join arrays**: it makes a string. Use `concat` or spread.
6. **Using `shift`/`unshift` in big loops**: they are slow on large arrays.
7. **Using `for...in`**: prefer `for...of`.

## Cheat sheet

| I want to... | Code |
|--------------|------|
| create | `let a = [1, 2, 3];` |
| read first / last | `a[0]` / `a.at(-1)` |
| count elements | `a.length` |
| add / remove at the end | `a.push(x)` / `a.pop()` |
| add / remove at the start | `a.unshift(x)` / `a.shift()` |
| loop over elements | `for (let x of a) { }` |
| loop with index | `for (let i = 0; i < a.length; i++) { }` |
| clear | `a.length = 0` |
| copy | `[...a]` |
| check if it's an array | `Array.isArray(a)` |

---

# Chapter XXIII – Array Methods in JavaScript

## How to read this guide

Array methods fall into two families:

- **Mutating**: they change the original array (`push`, `pop`, `splice`, `sort`, `reverse`...)
- **Non-mutating**: they return a new result and leave the original untouched (`slice`, `map`, `filter`, `concat`...)

When writing code, always ask yourself: *"does this method change the array or create a new one?"*

## 1. Adding, removing, inserting

### Quick recap

| Method | Where | What it does |
|--------|-------|--------------|
| `push(x)` | end | adds |
| `pop()` | end | removes and returns |
| `unshift(x)` | start | adds |
| `shift()` | start | removes and returns |

### `splice`: the Swiss Army knife (mutating)

```js
arr.splice(start, deleteCount, ...newItems)
```

It can **remove**, **insert** and **replace**, depending on how you use it.

```js
let a = ["a", "b", "c", "d"];

a.splice(1, 2);           // removes 2 elements from index 1
// a = ["a", "d"]

a.splice(1, 0, "X", "Y"); // 0 = remove nothing, inserts X and Y
// a = ["a", "X", "Y", "d"]

a.splice(1, 2, "Z");      // replaces 2 elements with "Z"
// a = ["a", "Z", "d"]
```

- It returns an array of the **removed** elements.
- A **negative** index counts from the end: `a.splice(-1, 1)` removes the last element.

### `slice`: copy a portion (non-mutating)

```js
arr.slice(start, end)   // "end" is EXCLUDED
```

```js
let a = ["a", "b", "c", "d", "e"];

a.slice(1, 3);   // ["b", "c"]
a.slice(-2);     // ["d", "e"]  (last two)
a.slice();       // copy of the whole array
```

> **Don't mix them up:** `slice` **copies**, `splice` **modifies**.

### `concat`: join arrays (non-mutating)

```js
let a = [1, 2];

a.concat([3, 4]);        // [1, 2, 3, 4]
a.concat([3], [4, 5]);   // [1, 2, 3, 4, 5]
a.concat(3);             // [1, 2, 3]
[...a, ...[3, 4]];       // [1, 2, 3, 4]  (modern spread alternative)
```

## 2. Iterating: `forEach`

Runs a function **for every element**. It returns nothing.

```js
["Anna", "Luke"].forEach((name, index, array) => {
  console.log(`${index}: ${name}`);
});
// 0: Anna
// 1: Luke
```

The function always receives three things: **the element**, **its index**, **the whole array**. Usually only the first two are used.

> Use `forEach` to *do something* with each element (print, save...).
> If you want to *get a new array*, use `map` or `filter`.

## 3. Searching

### Searching for an exact value

```js
let a = [5, 10, 15, 10];

a.indexOf(10);        // 1   (first position, or -1 if missing)
a.lastIndexOf(10);    // 3   (last position)
a.includes(15);       // true
a.includes(99);       // false
```

### Searching with a condition

When an exact value isn't enough (for example you need to find an object by `id`), pass a function that returns `true` or `false`:

```js
let users = [
  { id: 1, name: "John" },
  { id: 2, name: "Pete" },
  { id: 3, name: "Mary" }
];

users.find(u => u.id === 2);        // { id: 2, name: "Pete" }
users.findIndex(u => u.id === 2);   // 1
users.findLast(u => u.id < 3);      // { id: 2, name: "Pete" } (searches from the end)
```

- `find` → returns **the element** found (or `undefined`)
- `findIndex` → returns **the position** (or `-1`)
- Both stop at the **first** match

### `filter`: all elements that match

```js
users.filter(u => u.id < 3);
// [{ id: 1, name: "John" }, { id: 2, name: "Pete" }]
```

| | `find` | `filter` |
|---|---|---|
| Returns | one element | an array |
| Stops at first match? | yes | no |
| If nothing matches | `undefined` | `[]` |

## 4. Transforming: `map`

Applies a function to **every element** and returns a **new array** with the results. Same length as the original.

```js
["Bilbo", "Gandalf", "Nazgul"].map(s => s.length);
// [5, 7, 6]

[1, 2, 3].map(n => n * 2);
// [2, 4, 6]

users.map(u => u.name);
// ["John", "Pete", "Mary"]
```

| | `filter` | `map` |
|---|---|---|
| Purpose | **choose** which to keep | **transform** each one |
| Result length | can be shorter | same as original |

## 5. Sorting

### `sort`: careful, it sorts as TEXT (mutating)

```js
[1, 2, 15].sort();   // [1, 15, 2]  ← wrong for numbers!
```

With no arguments, `sort` converts everything to strings and compares character by character: `"15"` comes before `"2"` because `"1"` < `"2"`.

### The compare function

To sort numbers, pass a function that receives **two values** (`a` and `b`) and returns a number:

| Result | Meaning |
|--------|---------|
| positive | `a` goes **after** `b` |
| `0` | they are equal |
| negative | `a` goes **before** `b` |

```js
[1, 2, 15].sort((a, b) => a - b);   // [1, 2, 15]  ascending
[1, 2, 15].sort((a, b) => b - a);   // [15, 2, 1]  descending
```

`a` and `b` are just **placeholders**: `sort` calls your function many times with different pairs of elements until the array is ordered. You only write the rule.

### Sorting text with accented letters

```js
["Österreich", "Andorra", "Vietnam"].sort((a, b) => a.localeCompare(b));
```

`localeCompare` respects language rules (accents, case).

### Sorting objects by a property

```js
users.sort((a, b) => a.name.localeCompare(b.name));  // by name
users.sort((a, b) => a.id - b.id);                   // by id
```

### `reverse`: reverses the order (mutating)

```js
[1, 2, 3].reverse();   // [3, 2, 1]
```

## 6. Strings ↔ arrays

```js
"a,b,c".split(",");           // ["a", "b", "c"]
"hello".split("");            // ["h", "e", "l", "l", "o"]
"a,b,c,d".split(",", 2);      // ["a", "b"]  (limit)

["a", "b", "c"].join("-");    // "a-b-c"
["a", "b", "c"].join("");     // "abc"
```

`split` goes from string to array, `join` does the reverse.

## 7. Reducing to a single value: `reduce`

```js
arr.reduce((accumulator, element, index, array) => {
  return newAccumulator;
}, initialValue);
```

The **accumulator** is a value that carries the partial result from one round to the next.

```js
[1, 2, 3, 4].reduce((sum, n) => sum + n, 0);   // 10
```

Round by round:

| round | `sum` (before) | `n` | returns |
|-------|----------------|-----|---------|
| 1 | 0 (initial value) | 1 | 1 |
| 2 | 1 | 2 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 6 | 4 | 10 |

Another example: finding the largest number.

```js
[3, 9, 4].reduce((max, n) => (n > max ? n : max), 0);   // 9
```

> **Always pass the initial value** (`0` in the example). Without it, `reduce` on an empty array throws an error.

`reduceRight` works the same but starts from the last element.

## 8. Useful checks

```js
Array.isArray([1, 2]);   // true
Array.isArray({});       // false
typeof [1, 2];           // "object" (doesn't tell arrays apart!)

[1, 2, 3].some(n => n > 2);    // true: AT LEAST ONE matches
[1, 2, 3].every(n => n > 0);   // true: ALL of them match
```

## 9. Other handy methods

```js
// fill: fills with a value (mutating)
new Array(3).fill(0);          // [0, 0, 0]

// flat: flattens nested arrays
[1, [2, [3]]].flat();          // [1, 2, [3]]
[1, [2, [3]]].flat(2);         // [1, 2, 3]

// Array.from: creates an array from something iterable
Array.from("abc");             // ["a", "b", "c"]
Array.from({ length: 3 }, (_, i) => i * 2);   // [0, 2, 4]
```

## 10. Chaining methods

Since `filter` and `map` return arrays, you can chain them one after another:

```js
let prices = [10, 25, 8, 40, 15];

let total = prices
  .filter(p => p > 9)       // [10, 25, 40, 15]
  .map(p => p * 1.22)       // adds VAT
  .reduce((s, p) => s + p, 0);
```

Read it top to bottom: *"keep those above 9, apply VAT, add them up"*.

## Summary table

| I want to... | Method | Mutates the original? |
|--------------|--------|-----------------------|
| add/remove at the end | `push` / `pop` | yes |
| add/remove at the start | `unshift` / `shift` | yes |
| remove/insert/replace | `splice` | yes |
| copy a portion | `slice` | no |
| join arrays | `concat`, `[...a, ...b]` | no |
| do something for each element | `forEach` | no |
| check if a value exists | `includes` | no |
| find the position of a value | `indexOf` | no |
| find an element by condition | `find` / `findIndex` | no |
| keep only some elements | `filter` | no |
| transform every element | `map` | no |
| sort | `sort` | **yes** |
| reverse | `reverse` | **yes** |
| reduce to a single value | `reduce` | no |
| at least one / all match | `some` / `every` | no |
| split/join strings | `split` / `join` | no |

---

## Common mistakes to avoid

1. **`sort()` on numbers without a function**: it sorts as text.
2. **Mixing up `slice` and `splice`**: one copies, the other modifies.
3. **Using `map` when you don't need the result**: if you just want to "do something", use `forEach`.
4. **Forgetting the initial value in `reduce`**.
5. **Thinking `sort` and `reverse` make a copy**: they modify the original array. To keep it intact, copy first: `[...arr].sort(...)`.
6. **Comparing arrays with `===`**: `[1] === [1]` is `false`, because it compares references.

---

# Chapter XXIV – DOM Manipulation and Events in JavaScript

## 1. The DOM: trees, nodes, elements

The **DOM** (Document Object Model) is a tree-like representation of a webpage. When the browser reads your HTML, it converts it into a tree of **nodes**, which are JavaScript objects with properties and methods. There are many types of nodes, but here we focus on **element nodes** (the HTML tags).

```html
<div id="container">
  <div class="display"></div>
  <div class="controls"></div>
</div>
```

The relationships work like a family tree:

- `#container` is the **parent**.
- `.display` and `.controls` are its **children**.
- `.display` and `.controls` are **siblings** of each other.

**Important:** JavaScript changes the DOM, **not your HTML file**. The file stays the same; only what the browser renders changes.

---

## 2. Selecting nodes

Before you can change a node, you have to "target" it. There are two ways.

### 2.1 CSS-style selectors

For the `<div class="display">` in the example above, all of these work: `div.display`, `.display`, `#container > .display`, `div#container > div.display`.

| Method | What it returns |
|---|---|
| `element.querySelector(selector)` | the **first** matching element |
| `element.querySelectorAll(selector)` | a **NodeList** with **all** matching elements |

### 2.2 Relationships between nodes

You start from one node and use its properties to move around:

```javascript
const container = document.querySelector("#container");
const display = container.firstElementChild;   // <div class="display">
```

```javascript
const controls = document.querySelector(".controls");
const display = controls.previousElementSibling; // <div class="display">
```

The dot in `container.firstElementChild` is normal object notation. `firstElementChild` is a **key** of the `container` object, and its **value** is the first child node.

### 2.3 NodeList ≠ array

`querySelectorAll` returns a **NodeList**. It looks like an array and you can loop over it, but **several array methods are missing**. If needed, convert it:

```javascript
const items = document.querySelectorAll(".item");
const arr1 = Array.from(items);
const arr2 = [...items]; // spread operator
```

---

## 3. Creating, inserting and removing elements

### 3.1 Creating

```javascript
const div = document.createElement("div");
```

`createElement` does **not** put the element on the page: it only creates it in memory. This lets you prepare it (classes, text, style) before placing it in the DOM.

### 3.2 Inserting

| Method | Effect |
|---|---|
| `parentNode.appendChild(childNode)` | adds `childNode` as the **last child** of `parentNode` |
| `parentNode.insertBefore(newNode, referenceNode)` | inserts `newNode` into `parentNode`, **before** `referenceNode` |

### 3.3 Removing

```javascript
parentNode.removeChild(child); // removes it from the DOM and returns a reference to the child
```

### 3.4 Full example

```html
<body>
  <h1>THE TITLE OF YOUR WEBPAGE</h1>
  <div id="container"></div>
</body>
```

```javascript
const container = document.querySelector("#container");

const content = document.createElement("div");
content.classList.add("content");
content.textContent = "This is the glorious text-content!";

container.appendChild(content);
```

The resulting DOM:

```html
<div id="container">
  <div class="content">This is the glorious text-content!</div>
</div>
```

To nest several elements, **fill the created element first** (add its children) and **then** append it to the container.

---

## 4. Altering an element

With a reference to an element you can change its style, attributes, classes and content.

### 4.1 Inline style

```javascript
div.style.color = "blue";
div.setAttribute("style", "color: blue; background: white;"); // replaces ALL inline style
```

CSS properties containing a hyphen (`background-color`) need different syntax:

```javascript
div.style.background-color;     // ❌ read as "div.style.background - color"
div.style.backgroundColor;      // ✅ camelCase with dot notation
div.style["background-color"];  // ✅ bracket notation with kebab-case (string)
div.style["backgroundColor"];   // ✅ bracket notation with camelCase (string)
```

### 4.2 Attributes

```javascript
div.setAttribute("id", "theDiv");  // updates it if it exists, creates it otherwise
div.getAttribute("id");            // "theDiv"
div.removeAttribute("id");         // removes it
```

### 4.3 Classes

```javascript
div.classList.add("new");
div.classList.remove("new");
div.classList.toggle("active"); // adds it if missing, removes it if present
```

It is usually cleaner to **toggle a CSS class** than to add and remove inline styles.

### 4.4 Content

```javascript
div.textContent = "Hello World!";               // inserts plain text
div.innerHTML = "<span>Hello World!</span>";    // interprets the string as HTML
```

**Security risk:** `innerHTML` should be used sparingly because it can allow code injection (XSS attacks). For plain text, prefer `textContent`.

---

## 5. When your JavaScript runs

Your script runs at the moment the browser encounters it. If it sits in the `<head>` and the DOM hasn't been built yet, selection methods **find nothing**.

Two solutions:

```html
<!-- 1. Script at the bottom of body, after the elements -->
<body>
  ...
  <script src="js-file.js"></script>
</body>
```

```html
<!-- 2. Script in head with defer: runs after the HTML has been parsed -->
<head>
  <script src="js-file.js" defer></script>
</head>
```

---

## 6. Callbacks

Callbacks are needed to understand events, so we cover them first.

**A callback is a function passed into another function as an argument.** Functions in JavaScript are "first class citizens": they can be assigned to variables and passed around.

### 6.1 The parts of a function

```javascript
function funkyFunction(music, isWhiteBoy) {   // function declaration
  if (isWhiteBoy) {
    console.log('Play: ' + music);
  }
}
funkyFunction('that funky music', true);       // call
```

1. the `function` keyword
2. the **name** (used to call it, and shown in stack traces)
3. the **parameters** inside `( )`, separated by commas (the parentheses are always required)
4. the **body** `{ }`

When you **call** it, the values you pass are called **arguments**.

### 6.2 Anonymous functions

Functions without a name, often assigned to a variable or passed directly as a callback:

```javascript
const funkyFunction = function (music, isWhiteBoy) { /* ... */ };
const funkyFunction = (music, isWhiteBoy) => { /* ... */ };  // arrow function
```

### 6.3 Arrow functions: the two rules

- With **only one parameter**, the parentheses can be omitted.
- If the body is **a single expression**, the braces can be omitted, and the result is **returned without `return`**.

```javascript
const playThe = (funky) => { return funky + " music"; };
const playThe = funky => { return funky + " music"; };
const playThe = funky => funky + " music";

const playThat = () => "funky music";   // with no parameters the () are required
```

### 6.4 Callbacks in action: `forEach`

```javascript
const notes = ['do', 're', 'me'];

notes.forEach((note) => console.log(note));
notes.forEach((note) => { console.log(note); });
notes.forEach(function (note) { console.log(note); });
notes.forEach(console.log); // passes the console.log function directly
```

### 6.5 Where does `item` come from?

Here is how `forEach` might work "under the hood":

```javascript
function myForEach(array, callback) {
  for (let i = 0; i < array.length; i++) {
    callback(array[i]); // the callback gets CALLED here
  }
}

myForEach([2, 3, 4, 2], (item) => {
  console.log(item + 2);
});
```

`item` doesn't appear from nowhere: **the receiving function (`myForEach`) calls the callback and passes it the argument**. You only declare the parameter you want to name `item`.

Another example, `map`: the callback returns a value and the function collects it into a new array.

```javascript
function myMap(array, callback) {
  const myNewArray = [];
  for (let i = 0; i < array.length; i++) {
    const callbackResult = callback(array[i]);
    myNewArray.push(callbackResult);
  }
  return myNewArray;
}

const addedArray = myMap([1, 2, 3], (arrayNum) => arrayNum + 2); // [3, 4, 5]
```

### 6.6 Passing a function declared elsewhere

```javascript
function printItemPlusTwo(item) {
  console.log(item + 2);
}
myForEach([2, 3, 4, 2], printItemPlusTwo); // no () after the name!
```

**Golden rule:** pass the function **by name, without parentheses**. With `printItemPlusTwo()` the function would run immediately and you'd pass its **result** (`undefined`), not the function.

### 6.7 A note on arrow functions and `this`

The article says to ignore `this` behavior in arrow functions for now. The comments add that arrow functions **have no `this` of their own**: they inherit it from the scope where they are defined. This makes them handy as callbacks inside object methods, whereas a regular function loses that `this`. When starting out, this is not a problem.

---

## 7. Events: three ways to handle them

An **event** is something that happens in the browser (a click, the mouse moving, a page loading). You can react by running a function, called an **event handler** or **listener**. The sources show three ways, from least to most recommended.

### Method 1: HTML attribute

```html
<button onclick="alert('Hello World')">Click Me</button>
```

It mixes JS into HTML, and each element can only have **one** `onclick`.

### Method 2: `on<event>` property in JavaScript

```javascript
const btn = document.querySelector("#btn");
btn.onclick = () => alert("Hello World");
```

The JS is out of the HTML, but you're still limited to **one handler per event**.

### Method 3: `addEventListener` (the preferred one)

```javascript
const btn = document.querySelector("#btn");
btn.addEventListener("click", () => {
  alert("Hello World");
});
```

It keeps HTML and JS separate and allows **multiple listeners** on the same element.

### With named functions

All three methods also work with functions declared elsewhere, which is useful if the same function is needed in several places:

```javascript
function alertFunction() {
  alert("YAY! YOU DID IT!");
}
btn.onclick = alertFunction;                    // method 2
btn.addEventListener("click", alertFunction);   // method 3
// method 1: <button onclick="alertFunction()">
```

### Multiple listeners on the same element

With `addEventListener` you can register different listeners:

```javascript
let btn = document.querySelector('#btn');

function handleClick() { alert('It was clicked!'); }
btn.addEventListener('click', handleClick);
```

### Listeners on a group of nodes

To add a listener to several elements, loop over the NodeList:

```javascript
const buttons = document.querySelectorAll("button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    alert(button.id);
  });
});
```

(Later, event delegation will show an alternative that needs only one listener.)

### Useful events

`click`, `dblclick`, `keydown`, `keyup`. The full list is on the W3Schools JavaScript Event Reference page.

---

## 8. The `event` object

When an event happens, the browser passes an **Event** object to the callback. The parameter name (`e`, `event`) is free: JavaScript knows it is an event because **a listener's callback receives an `Event` object by definition**.

```javascript
btn.addEventListener("click", function (e) {
  console.log(e);          // the event object
  console.log(e.target);   // the DOM node where the event happened
  e.target.style.background = "blue";
});
```

The object only exists **inside the handler**: once all handlers have run, it is destroyed.

| Property / method | Meaning |
|---|---|
| `type` | the event type (`'click'`) |
| `target` | the element the event started on |
| `currentTarget` | the element the listener is currently running on |
| `bubbles` | `true` if the event bubbles |
| `cancelable` | `true` if the default behavior can be canceled |
| `defaultPrevented` | `true` if `preventDefault()` has been called |
| `detail` | extra information about the event |
| `eventPhase` | 1 = capturing, 2 = target, 3 = bubbling |
| `preventDefault()` | cancels the default behavior (only if `cancelable`) |
| `stopPropagation()` | stops further capturing/bubbling (only if `bubbles`) |

---

## 9. Event flow

Given this HTML:

```html
<body>
  <div id="container">
    <button id="btn">Click Me!</button>
  </div>
</body>
```

when you click the button, the event doesn't stay there: it travels through the page.

### Bubbling (bottom to top)

The event starts at the **most specific** element and **rises** toward the least specific:

`button → div#container → body → html → document` (modern browsers go up to `window`)

### Capturing (top to bottom)

The opposite path: `document → html → body → div#container → button`.

### The DOM Level 2 model: three phases

1. **Capturing phase**: from the top of the page down to the element.
2. **Target phase**: the event reaches the clicked element.
3. **Bubbling phase**: the event rises back up.

This lets you catch the event **early** (capturing), **late** (bubbling), or **stop it** in either phase with `stopPropagation()`.

---

## 10. `preventDefault()` and `stopPropagation()`

These are two **different** things, and they are often confused.

### `preventDefault()`: cancels the default action

```html
<a href="https://www.javascripttutorial.net/">JS Tutorial</a>
```

```javascript
let link = document.querySelector('a');

link.addEventListener('click', function (event) {
  console.log('clicked');
  event.preventDefault(); // the browser does NOT navigate to the href
});
```

It does **not** stop propagation: the event keeps rising. It only works if `cancelable` is `true`.

### `stopPropagation()`: stops the flow

```javascript
let btn = document.querySelector('#btn');

btn.addEventListener('click', function (event) {
  console.log('The button was clicked!');
  event.stopPropagation();
});

document.body.addEventListener('click', function (event) {
  console.log('The body was clicked!'); // NEVER runs
});
```

Without `stopPropagation()` you would see two messages in the console. It does **not** cancel the browser's default behavior.

---

## 11. Mouse events

### 11.1 The events

DOM Level 3 defines these events: `mousedown`, `mouseup`, `click`, `dblclick`, `mousemove`, `mouseover`, `mouseout`, `mouseenter`, `mouseleave`, `wheel`.

### 11.2 Sequence of a click

A click fires three events in order:

1. `mousedown` (you press the button on the element)
2. `mouseup` (you release it on the element)
3. `click` (one `mousedown` and one `mouseup` were detected on the same element)

If you press on an element, move the cursor off it and release, only `mousedown` fires and `click` **never** fires. The reverse also holds (only `mouseup`).

### 11.3 `dblclick`

Rarely used. The full sequence is `mousedown, mouseup, click, mousedown, mouseup, click, dblclick`. The `click` events **always** come before `dblclick`, so if you register both on the same element you can't tell a single click from a double click.

### 11.4 `mousemove`

Fires **many times per second** (even for a single pixel). If the handler is heavy it can cause performance problems. Two strategies:

```javascript
element.onmousemove = mouseMoveEventHandler;
// ...when no longer needed:
element.onmousemove = null;
```

or, if you need it continuously, use **throttling or debouncing**.

### 11.5 `wheel`

Fires when you scroll the mouse wheel or touchpad:

```javascript
element.addEventListener('wheel', e => console.log(e.deltaY));
```

### 11.6 `mouseover/mouseout` vs `mouseenter/mouseleave`

| Event | Fires when... | Bubbles |
|---|---|---|
| `mouseover` | the pointer enters the element **or any of its children** | yes |
| `mouseout` | the pointer leaves the element **or any of its children** | yes |
| `mouseenter` | the pointer enters **the element itself only** | no |
| `mouseleave` | the pointer leaves **the element itself only** | no |

If you don't want repeated events while the mouse moves over child elements, use `mouseenter/mouseleave`. All the other mouse events (`click`, `dblclick`, `mousedown`, `mouseup`, `mousemove`, `wheel`) bubble.

### 11.7 Which button was pressed: `event.button`

| Value | Button |
|---|---|
| 0 | main (usually left) |
| 1 | auxiliary (wheel / middle) |
| 2 | secondary (usually right) |
| 3 | fourth (usually browser Back) |
| 4 | fifth (usually browser Forward) |

```html
<button id="btn">Click me with any mouse button</button>
<p id="message"></p>

<script>
  let btn = document.querySelector('#btn');

  // disable the context menu on right click
  btn.addEventListener('contextmenu', (e) => {
    e.preventDefault();
  });

  btn.addEventListener('mouseup', (e) => {
    let msg = document.querySelector('#message');
    switch (e.button) {
      case 0: msg.textContent = 'Left mouse button clicked.'; break;
      case 1: msg.textContent = 'Middle mouse button clicked.'; break;
      case 2: msg.textContent = 'Right mouse button clicked.'; break;
      default: msg.textContent = `Unknown mouse button code: ${e.button}`;
    }
  });
</script>
```

> In the original example, the `default` case uses `event.button` instead of `e.button`: `event` is not defined at that point. I fixed it here.

### 11.8 Modifier keys

During a click you can hold Shift, Ctrl, Alt, Meta (the Windows key on Windows, Command on Mac). The event object has four booleans: `shiftKey`, `ctrlKey`, `altKey`, `metaKey`.

```javascript
btnKeys.addEventListener('click', (e) => {
  let keys = [];
  if (e.shiftKey) keys.push('shift');
  if (e.ctrlKey)  keys.push('ctrl');
  if (e.altKey)   keys.push('alt');
  if (e.metaKey)  keys.push('meta');

  document.querySelector('#messageKeys').textContent = `Keys: ${keys.join('+')}`;
});
```

### 11.9 Mouse coordinates

- `screenX` / `screenY`: position relative to the **entire screen**.
- `clientX` / `clientY`: position relative to the **application's visible area** (the viewport).

```javascript
track.addEventListener('mousemove', (e) => {
  log.innerText = `
    Screen X/Y: (${e.screenX}, ${e.screenY})
    Client X/Y: (${e.clientX}, ${e.clientY})`;
});
```

---

## 12. Keyboard events

### 12.1 The three events

- `keydown`: when you press a key; repeats while the key is held down.
- `keyup`: when you release the key.
- `keypress`: when you press a **character** key (`a`, `b`, `c`), not arrows, Home, End and the like; this one repeats too.

They are usually listened for on a text box, but all elements support them.

### 12.2 Firing order

- **Character key:** `keydown → keypress → keyup`. `keydown` and `keypress` fire **before** the text changes; `keyup` fires **after**.
- **Non-character key:** only `keydown → keyup`.

### 12.3 Registering listeners

```html
<input type="text" id="message">
```

```javascript
let msg = document.getElementById('message');

msg.addEventListener("keydown", (event) => { /* ... */ });
msg.addEventListener("keypress", (event) => { /* ... */ });
msg.addEventListener("keyup", (event) => { /* ... */ });
```

> The original example has `getElementById('#message')`: with the `#` it would find nothing. `getElementById` wants the id **without** `#` (unlike `querySelector`).

### 12.4 `key` and `code`

- `event.key`: the **character** produced by the key.
- `event.code`: the **physical key** on the keyboard.

Pressing `z`: `key=z, code=KeyZ`.

```javascript
textBox.addEventListener('keydown', (event) => {
  console.log(`key=${event.key},code=${event.code}`);
});
```

---

## 13. Event delegation

### 13.1 The problem

```html
<ul id="menu">
  <li><a id="home">home</a></li>
  <li><a id="dashboard">Dashboard</a></li>
  <li><a id="report">report</a></li>
</ul>
```

One listener per item works, but with many elements it gets heavy:

- every handler is a function, i.e. an **object in memory**: more objects, slower performance;
- assigning all the handlers **takes time** and delays the page's interactivity.

### 13.2 The solution

You exploit **bubbling**: a single listener on the **parent** that recognizes the clicked element through `event.target`.

```javascript
let menu = document.querySelector('#menu');

menu.addEventListener('click', (event) => {
  let target = event.target;

  switch (target.id) {
    case 'home':      console.log('Home menu item was clicked'); break;
    case 'dashboard': console.log('Dashboard menu item was clicked'); break;
    case 'report':    console.log('Report menu item was clicked'); break;
  }
});
```

**Definition:** event delegation is the technique of using bubbling to handle an event at a higher level in the DOM than the element it originated on.

### 13.3 Benefits

- less memory and better performance;
- less time to set up handlers;
- if the listener is on `document`, it is available immediately: no need to wait for `DOMContentLoaded` or `load`.

---

## 14. Generating events: `Event` and `dispatchEvent()`

Events usually come from the user, but you can also create them in code in two steps: **create** the event with a constructor, then **fire** it on an element.

### 14.1 The `Event` constructor

```javascript
let event = new Event(type, [options]);
```

- `type`: a string with the type (`'click'`).
- `options`: an object with two optional properties, `bubbles` and `cancelable`. The defaults are `{ bubbles: false, cancelable: false }`.

### 14.2 `dispatchEvent()`
`dispatchEvent()` is used to trigger an event from code, as if it had really happened (a click, an input, etc.). Normally events are generated by the user; with `dispatchEvent()` you generate them yourself from JavaScript.

```html
<button class="btn">Test</button>
```

```javascript
let btn = document.querySelector('.btn');

btn.addEventListener('click', function () {
  alert('Mouse Clicked');
});

let clickEvent = new Event('click');
btn.dispatchEvent(clickEvent); // the handler runs as if you had clicked
```

### 14.3 `isTrusted`

`event.isTrusted` is `true` if the event comes from the user and `false` if it was generated by code. It is used to check an event's authenticity.

### 14.4 Specialized constructors

`Event` is the base type of `UIEvent`, from which `MouseEvent`, `TouchEvent`, `FocusEvent` and `KeyboardEvent` derive. It is good practice to use the **specific** one, because it offers extra properties:

```javascript
let clickEvent = new MouseEvent("click", {
  bubbles: true,
  cancelable: true,
  clientX: 150,
  clientY: 150
});
```

---

## 15. Custom events

Standard events (`click`, `input`, `submit`) are fired by the browser. **Custom events** are ones **you define and fire yourself**, creating a communication channel between different parts of your app.

### 15.1 The starting point: the callback

```javascript
function highlight(elem, callback) {
  elem.style.backgroundColor = 'yellow';

  if (callback && typeof callback === 'function') {
    callback(elem);
  }
}

function addBorder(elem) {
  elem.style.border = "solid 1px red";
}

highlight(note, addBorder);
```

It works, but `highlight` has to **know** who to call afterwards. With a custom event, that link disappears.

### 15.2 Creating: `CustomEvent`

```javascript
let event = new CustomEvent(eventType, options);
```

- `eventType`: the name of the event.
- `options`: an object with the `detail` property, where you put the data you want to carry.

`CustomEvent` inherits from `Event` and adds `detail`.

```javascript
let event = new CustomEvent('mark', {
  detail: { backgroundColor: 'yellow' }
});
```

### 15.3 Firing: `dispatchEvent()`

```javascript
domElement.dispatchEvent(event);
```

### 15.4 Full example

```html
<div class="note">JS Custom Event</div>
<script>
  function highlight(elem) {
    const bgColor = 'yellow';
    elem.style.backgroundColor = bgColor;

    let event = new CustomEvent('mark', {
      detail: { backgroundColor: bgColor }
    });
    elem.dispatchEvent(event);   // fires the event
  }

  let div = document.querySelector('.note');

  function addBorder(elem) {
    elem.style.border = "solid 1px red";
  }

  // listen for the custom event
  div.addEventListener('mark', function (e) {
    addBorder(this);
    console.log(e.detail);   // { backgroundColor: 'yellow' }
  });

  highlight(div);
</script>
```

`highlight()` no longer knows anything about `addBorder`: it just announces "I marked the element".

### 15.5 Why use them

They let you **decouple** code: one piece of code runs after another finishes, without the two knowing about each other. You can put the listeners in a separate file and have **multiple listeners** for the same custom event.

---

# Chapter XXV – JavaScript Objects in Depth

## 1. What is an object

An object is a container that groups related data together under names. Instead of keeping separate variables such as `userName`, `userAge` and `userEmail`, you can store everything in a single object, where each piece of data is stored under a label called a **key**. Each key is paired with a **value**, and together they form a **property**.

You can picture an object as a cabinet with labeled files: every piece of data lives in its own file, and you find it by reading the label.

Keys are strings (or symbols), while values can be anything: numbers, text, booleans, arrays, functions, even other objects. This is what sets objects apart from **primitives** (string, number, boolean...), which hold just one simple value. Objects hold collections of data and more complex entities. Arrays and functions are objects too, so objects show up in almost every part of the language.

## 2. Creation

There are two ways to create an empty object. The first, **object literal**, uses curly braces and is the one you will use almost always. The second, **object constructor**, does the same thing but is longer and rarely used.

```js
let user = {};            // object literal (the usual way)
let user = new Object();  // object constructor (not recommended)
```

## 3. Properties inside the literal

You don't have to start with an empty object: you can put properties inside the braces right away, written as `key: value` pairs separated by commas. The colon separates the name from its value, and the comma separates one property from the next.

If a key is made of more than one word, it has to be wrapped in quotes, otherwise JavaScript wouldn't know where the name ends. You are also allowed to leave a comma after the last property (a "trailing comma"). It looks odd, but it makes it easier to add, remove or reorder lines later, because every line looks the same.

```js
let user = {
  name: "John",          // key "name", value "John"
  age: 30,
  "likes birds": true,   // multiword key: must be quoted
};                       // trailing comma is allowed
```

The general pattern is always the same, whatever the object contains:

```js
const objectName = {
  member1Name: member1Value,
  member2Name: member2Value,
};
```

## 4. Accessing properties

Once an object exists, you need a way to read what is inside it. JavaScript gives you two notations, and each has its place.

### Dot notation

This is the simplest and most readable form: you write the object name, a dot, and the key. The object acts like a namespace, so you always have to start from its name to reach what is inside.

```js
user.name;     // "John"
user.age;      // 30
```

The limit is that the key must look like a valid variable name: no spaces, it can't start with a digit, and it can't contain special characters other than `$` and `_`.

### Bracket notation

Square brackets work with any string, including keys that dot notation can't handle. Their real strength is that what goes inside the brackets can be an expression or a variable, so the key can be decided while the program is running (for example from user input).

```js
user["likes birds"];   // works with any string

let key = "name";
user[key];             // key taken from a variable
user.key;              // WRONG: looks for the literal key "key" -> undefined
```

Be careful with that last line: dot notation never looks inside variables. `user.key` means "the property literally called key", not "the property whose name is stored in the variable `key`".

**Rule of thumb:** use dot notation when the key is known and simple, and switch to brackets when the key is dynamic or unusual.

## 5. Modifying: add, change, delete

Objects are not frozen after creation. You can add new properties, update existing ones and remove them whenever you want. Assigning to a key that exists updates it, while assigning to a key that doesn't exist creates it. Brackets are also what lets you add a property whose name comes from a variable, something dot notation can't do. To remove a property completely, use the `delete` operator.

```js
user.isAdmin = true;        // add
user.age = 45;              // update
user["eyes"] = "hazel";     // add (bracket)
user[myVar] = myValue;      // add with a dynamic name (bracket only)
delete user.age;            // delete
delete user["likes birds"]; // delete (bracket)
```

## 6. Methods and `this`

When the value of a property is a function, that property is called a **method**. It is how an object gets the ability to do something with its own data, not just store it. The other properties, the ones that simply hold data, are what we usually call the properties of the object.

Inside a method you often need to refer to the object itself, and that is what `this` is for. It means "the object this method was called on". Because of that, the same method definition can work for many different objects, each time using its own data.

```js
const person = {
  name: "Bob",
  age: 32,
  introduceSelf() {                         // shorthand syntax
    console.log(`Hi! I'm ${this.name}.`);
  },
  // equivalent long form: introduceSelf: function () {...}
};

person.introduceSelf();   // "Hi! I'm Bob."
```

The shorthand `introduceSelf() {...}` is just a shorter way of writing `introduceSelf: function () {...}`, and it is the one most people use.

## 7. Nested objects

A property's value can itself be an object or an array, which lets you build structured data with several levels. To reach the inner values, you simply chain the access operators one after the other, going one level deeper at each step.

```js
const person = {
  name: { first: "Bob", last: "Smith" },
  hobbies: ["chess", "music"],   // an array as a value
};

person.name.first;               // "Bob" (chain the dots)
person["name"]["last"];          // "Smith"
person.hobbies[0];               // "chess"
```

## 8. Shortcuts when creating objects

These two features don't add new abilities, but they save typing and make the code cleaner.

### Computed properties

Sometimes the name of a property isn't known in advance and depends on a variable. Putting the variable in square brackets inside the literal tells JavaScript to use its value as the key. It does the same as creating an empty object and assigning with brackets afterwards, but it looks neater, and you can use full expressions inside the brackets.

```js
let fruit = "apple";
let bag = { [fruit]: 5 };                  // { apple: 5 }
let bag2 = { [fruit + "Computers"]: 5 };   // { appleComputers: 5 }
```

### Property value shorthand

It is very common to build an object from variables that already have the same name as the keys you want. In that case you can write the name once instead of repeating it, and JavaScript understands that it is both the key and the variable that holds the value. You can mix shorthand and normal properties in the same object.

```js
function makeUser(name, age) {
  return { name, age };   // same as { name: name, age: age }
}
```

## 9. Property name limitations

Property names are much more flexible than variable names. Reserved words such as `for`, `let` or `return` can't be used as variable names, but they are perfectly fine as keys.

```js
const obj = { for: 1, let: 2, return: 3 };
```

Keys that are not strings are automatically converted into strings. For example, the number `0` becomes the string `"0"`, so `obj[0]` and `obj["0"]` point to the same property.

There is one special case, `__proto__`: you can't set it to a value that isn't an object, because it has a special role in how JavaScript handles inheritance. You will meet it again when studying prototypes.

## 10. Checking if a property exists

Reading a property that doesn't exist doesn't throw an error: it just gives you `undefined`. So the easiest check is to compare the result with `undefined`.

```js
user.noSuchProperty === undefined;   // true if missing (no error thrown)
```

There is also the `in` operator, which asks directly "does this object have a property with this name?". The name on the left must be a string, so it goes in quotes. If you leave out the quotes, JavaScript treats it as a variable and uses the name stored inside it.

```js
"age" in user;                       // true / false
let key = "age";
key in user;                         // no quotes = name taken from the variable
```

Why do we need `in` if comparing with `undefined` works? Because of one edge case: a property can exist and still hold the value `undefined`. Comparing with `undefined` would wrongly say that it doesn't exist, while `in` answers correctly. In practice this is rare, since `null` is normally used for "empty" or "unknown" values.

```js
let obj = { test: undefined };
obj.test;          // undefined (ambiguous)
"test" in obj;     // true (it really exists)
```

## 11. Iterating over keys: `for..in`

To go through all the properties of an object one by one, there is a special loop called `for..in`. It is completely different from the classic `for(;;)` loop. At every round, the loop variable holds the name of one key, and you use bracket notation to get the matching value (dot notation wouldn't work, as explained in section 4).

```js
for (let key in user) {
  console.log(key);        // the key name
  console.log(user[key]);  // the value (needs brackets)
}
```

**In what order do the keys come out?** Objects are ordered in a special way:
1. First come the **integer** keys (strings that convert to an integer and back without changing, like `"49"`), sorted in ascending order.
2. Then all the other keys, in the order they were **created**.

This can be surprising: if you store phone codes like `"49"`, `"41"` and `"1"`, they will come out as 1, 41, 49 regardless of how you wrote them. A common trick is to add a `+` in front (`"+49"`), which makes the key a non-integer and so keeps the insertion order.

## 12. Objects vs primitives: copy or reference

This is one of the most important ideas about objects, and it explains many surprising bugs.

**Primitives are copied by value.** When you assign a primitive variable to another one, the second variable gets its own independent copy. Changing one doesn't affect the other.

```js
let data = 42;
let dataCopy = data;
dataCopy = 43;
console.log(data);      // 42
```

**Objects are copied by reference.** A variable holding an object doesn't contain the object itself, only a reference that points to it. When you assign it to another variable, you copy the reference, so both variables point to the same object. Changing the object through one of them is visible through the other.

```js
const obj = { data: 42 };
const objCopy = obj;
objCopy.data = 43;
console.log(obj);       // { data: 43 }  (same object)
```

This also explains why `const` works the way it does with objects: it prevents you from **reassigning** the variable to something else, but it doesn't stop you from **mutating** the object it points to.

The same behavior applies when you pass arguments to a function. A function that receives an object can modify the original, while a function that receives a primitive only modifies its own copy.

```js
function increaseCounterObject(o) { o.counter += 1; }   // changes the original
function increaseCounterPrimitive(p) { p += 1; }        // changes only the copy
```

One last detail: **mutating** an object and **reassigning** a variable are two different things. If several variables point to the same object, mutating it changes it for all of them. But reassigning one variable to a brand new object only changes that variable, and the others keep pointing to the old one.

```js
let animal = { species: "dog" };
let dog = animal;
animal = { species: "cat" };   // new object: `dog` is unaffected
console.log(dog);              // { species: "dog" }
```

---

Sources: The Odin Project, MDN, javascript.info, Wikipedia, w3schools.
