type: Atomic_Note
tags: [web-browsers, browser-engine, rendering-pipeline, web-performance]
links: ["[[20260316_Languages_and_Web]]", "[[Index_Web_Performance]]"]

# How Browser Engines and Browsers Work

> Context: A deep dive into the architecture of modern web browsers and the Critical Rendering Path that turns code into pixels.

From the perspective of Tali Garsiel and Paul Irish (authors of the definitive "How Browsers Work" and pioneers of modern web performance), a browser is essentially a highly optimized, real-time compiler and rendering pipeline that turns strings of text into interactive pixels 60 times a second.

## 1. High-Level Browser Architecture

A modern browser (like Chrome, Firefox, or Safari) is broken down into 7 primary, decoupled components:

1. **The User Interface (UI):** Everything you see that *isn't* the webpage (address bar, back/forward buttons, bookmarks menu).
2. **The Browser Engine:** The marshal/coordinator. It bridges the gap between the UI and the Rendering Engine, telling the renderer what to load and displaying the results.
3. **The Rendering Engine:** The core of the browser (e.g., **Blink** in Chrome/Edge, **WebKit** in Safari, **Gecko** in Firefox). Its sole job is to parse HTML/CSS and draw the pixels on the screen.
4. **Networking:** The HTTP stack that handles DNS lookups, TCP handshakes, TLS negotiation, and fetching the actual files over the network.
5. **UI Backend:** Used for drawing basic OS-level widgets like combo boxes, input fields, and windows. It uses operating system UI methods under the hood.
6. **JavaScript Engine:** The interpreter/compiler that executes JS code (e.g., **V8** in Chrome/Node, **SpiderMonkey** in Firefox, **JavaScriptCore** in Safari). It runs in its own process/thread but communicates heavily with the Rendering Engine.
7. **Data Persistence:** The local storage layer (Cookies, LocalStorage, IndexedDB, WebSQL).

## 2. The Critical Rendering Path (The Engine's Core Loop)

When you type `google.com` and hit enter, the Networking component fetches an HTML file. The Rendering Engine then executes the **Critical Rendering Path**, a sequential pipeline to paint the screen:

### Step A: Parsing HTML to build the DOM Tree
The browser receives raw bytes of HTML. It converts them to characters -> tokens (via a tokenizer that understands HTML tags) -> nodes -> and finally the **Document Object Model (DOM) Tree**. 
*Note:* HTML parsing is extremely forgiving. If you forget to close a `</div>` tag, the browser engine applies complex error-handling rules to guess what you meant and keep building the tree.

### Step B: Parsing CSS to build the CSSOM Tree
Simultaneously, the browser parses CSS (from `<style>` tags or external `.css` files) into the **CSS Object Model (CSSOM)**. 
*Critical detail:* CSS is **render-blocking**. The browser *cannot* paint anything on the screen until the CSSOM is completely built, because painting unstyled HTML and then flashing the styled version (FOUC - Flash of Unstyled Content) is a terrible user experience.

### Step C: The Render Tree
The engine marries the DOM and the CSSOM to create the **Render Tree**. 
- The Render Tree only contains nodes required to render the page.
- If a DOM node has `display: none` in the CSSOM, it is **dropped entirely** from the Render Tree. (Conversely, `visibility: hidden` nodes are kept, because they still take up invisible space).

### Step D: Layout (Reflow)
Now the engine has a tree of visible elements and their styles, but it doesn't know *exactly where* they go. During the Layout phase, the engine calculates the exact geometric coordinates (x, y, width, height) of every node relative to the viewport.
- This phase relies heavily on the CSS Box Model.
- It cascades downwards: the width of the `<body>` dictates the width of its children, and so on.

### Step E: Paint (Rasterization)
The engine converts the exact boxes calculated in the Layout phase into actual pixels. It paints text, colors, images, borders, and shadows into distinct layers in memory. 

### Step F: Compositing
Modern pages aren't painted onto a single flat canvas; they are painted onto multiple independent layers (like acetate sheets). The Compositor thread takes these layers and sends them to the GPU (Graphics Processing Unit) to composite (merge) them together onto the screen.
- *Performance Hack:* If you use CSS `transform: translate3d(...)` or `opacity`, the browser can skip the Layout and Paint phases entirely, and just ask the GPU to composite an existing layer differently. This is why these two properties are incredibly fast to animate at 60fps.

## 3. The Role of the JavaScript Engine

JavaScript throws a massive wrench into this clean pipeline. JS has the power to mutate both the DOM and the CSSOM.

Because of this, **JavaScript is parser-blocking.** When the HTML parser encounters a `<script>` tag, it immediately halts building the DOM, hands control to the JS Engine (V8), downloads the script, and executes it. Why? Because the script might contain `document.write("<h1>I deleted the whole page</h1>")`, which invalidates whatever the HTML parser was about to do.

This is why modern performance dictates putting scripts at the bottom of the `<body>` or using the `defer` and `async` attributes, which tell the browser: *"Keep building the DOM, I promise I won't use document.write(), execute me later."*