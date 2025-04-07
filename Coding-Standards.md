# ChatHaven Coding Standards

## HTML Standards

### 1. Document Structure
- **Consistent DOCTYPE**: Every HTML document begins with `<!DOCTYPE html>` declaration
- **Metadata Implementation**:
  - Include UTF-8 charset: `<meta charset="UTF-8">`
  - Add responsive viewport settings: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
  - Set descriptive page titles: `<title>ChatHaven - Login & Register</title>`
- **Resource Loading**:
  - CSS files linked in the `<head>` section: `<link rel="stylesheet" href="style.css">`
  - JavaScript files placed at the end of `<body>`: `<script src="script.js"></script>`
  - Socket.IO scripts included when real-time functionality needed: `<script src="/socket.io/socket.io.js"></script>`
- **Container Hierarchy**:
  - Main content wrapped in logical container divs: `<div class="main-container">`
  - Content organized in sections with appropriate classes: `<div class="dashboard-container">`

### 2. Semantic Markup
- **Structural Elements**:
  - `<header>` for page headers: `<header class="top-bar">`
  - `<footer>` for page footers: `<footer class="bottom-bar">`
  - `<section>` for thematic content grouping: `<section class="welcome-section">`
  - `<main>` for primary content area when appropriate
- **Heading Hierarchy**:
  - Page title as `<h1>`: `<h1>ChatHaven</h1>`
  - Section headings as `<h2>`: `<h2>Login</h2>`
  - Subsection headings as `<h3>` or lower: `<h3>Direct Messages</h3>`
- **Interactive Elements**:
  - Use `<button>` for clickable actions: `<button class="logout-btn" onclick="logout()">Logout</button>`
  - Use `<a>` for navigation links: `<a href="about.html">About Us</a>`
  - Clearly identify interactive elements visually

### 3. Form Implementation
- **Form Structure**:
  - Proper form element with ID: `<form id="loginForm">`
  - Clear submission method when applicable: `method="post" action="http://localhost:5000/register"`
- **Input Elements**:
  - Text inputs with appropriate types: `<input type="text">`, `<input type="password">`
  - Placeholder text for guidance: `placeholder="Username"`
  - Required attribute when necessary: `required`
- **Form Controls**:
  - Labels associated with inputs: `<label for="teamName">Team Name:</label>`
  - Submit buttons with descriptive text: `<button type="submit">Login</button>`
  - Select elements with options when appropriate: `<select id="registerRole">`

### 4. Accessibility Features
- **Image Accessibility**:
  - Alt text on all images: `<img src="Bubble.gif" alt="Bubble" height="500" width="400">`
  - Decorative images marked appropriately
- **Form Accessibility**:
  - Labels correctly associated with form controls using `for` attribute
  - ARIA labels for inputs without visible labels: `<input aria-label="Search channels">`
  - Error messages linked to relevant inputs
- **Navigation**:
  - Logical tab order maintained
  - Skip navigation links when appropriate
  - Focus states clearly visible

### 5. Content Organization
- **Logical Grouping**:
  - Related elements grouped in semantic containers: `<div class="admin-section">`
  - List items grouped in appropriate lists: `<ul id="adminTeamList">`
  - Form fields grouped logically
- **Clear Comments**:
  - Major sections marked with comments: `<!-- Navigation Sidebar -->`
  - Template regions identified: `<!-- Chat Area (Initially hidden) -->`
  - Complex structures documented: `<!-- Scripts -->`
- **Consistent Nesting**:
  - Proper indentation of nested elements
  - Logical hierarchy of containers
  - Avoidance of unnecessarily deep nesting

## CSS Standards

### 1. Naming Conventions
- **Descriptive Class Names**:
  - Names reflect purpose: `.login-container`, `.chat-messages`, `.sidebar-toggle`
  - Avoid cryptic abbreviations: use `.message-timestamp` not `.msg-ts`
  - Class names reveal both component and purpose
- **Consistent Pattern**:
  - Use kebab-case for all classes: `.admin-section` not `.adminSection`
  - Related components share prefixes: `.channel-button`, `.channel-icon`, `.channel-name`
  - State classes use clear adjectives: `.active`, `.hidden`, `.collapsed`
- **Semantic vs. Presentational**:
  - Class names reflect purpose not appearance: `.error-message` not `.red-text`
  - Behavioral classes separate from structural: `.active` vs `.sidebar`
  - Theme-specific classes kept separate: `.dark-theme`

### 2. Organization and Structure
- **Logical Grouping**:
  - Related styles grouped together in the stylesheet
  - Component styles kept together: `.message`, `.message-username`, `.message-content`
  - Global styles defined early in the stylesheet
- **Clear Section Comments**:
  - Major sections clearly marked: `/* Sidebar Styles */`
  - Component boundaries indicated: `/* Message Deletion Styles */`
  - Complex rules explained when necessary
- **Property Ordering**:
  - Consistent ordering within rules: positioning → box model → typography → visual
  - Example order: `position` → `display` → `width/height` → `margin/padding` → `color/background` → `font` → `border` → `transition`
  - Related properties grouped together

### 3. Layout and Responsive Design
- **Flexible Units**:
  - Relative units for scaling: `rem`, `em`, `%` instead of `px` when appropriate
  - Viewport units for full-screen layouts: `height: 100vh;`
  - Flexible box models: `width: 100%;` with `max-width` constraints
- **Modern Layout Techniques**:
  - Flexbox for one-dimensional layouts: `display: flex; flex-direction: column;`
  - CSS Grid for two-dimensional layouts when appropriate
  - Avoid absolute positioning for normal document flow
- **Responsive Breakpoints**:
  - Mobile-first approach with progressive enhancement
  - Media queries for different device sizes: `@media screen and (max-width: 768px) {...}`
  - Consistent breakpoint values across the application

### 4. Visual Styling and Theming
- **CSS Variables**:
  - Theme colors defined as variables: `:root { --primary-color: rgb(44, 79, 161); }`
  - Light/dark theme support: `:root[data-theme="dark"] { --primary-color: rgb(59, 130, 246); }`
  - Component properties using variables: `color: var(--text-primary);`
- **Spacing System**:
  - Consistent margin and padding values: `margin-bottom: 16px;`
  - Predictable spacing increments: 4px, 8px, 16px, 24px, 32px
  - Vertical rhythm maintained throughout pages
- **Visual Enhancements**:
  - Smooth transitions: `transition: background-color 0.3s ease;`
  - Consistent border-radius: `border-radius: 8px;`
  - Box shadows for elevation: `box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);`

### 5. Performance and Maintainability
- **Selector Efficiency**:
  - Direct class selectors preferred: `.sidebar-user` over `.sidebar .user`
  - Avoid deep nesting beyond 3 levels
  - ID selectors used sparingly and only when necessary
- **Property Best Practices**:
  - Avoid `!important` except in utility classes
  - Use shorthand properties when appropriate: `margin: 10px 15px;` not `margin-top: 10px; margin-right: 15px;`
  - Include fallbacks for advanced features
- **Media Query Strategy**:
  - Group related media queries when possible
  - Consistent breakpoints throughout application
  - Minimal breakpoint variations to maintain simplicity

## JavaScript Standards

### 1. Code Structure and Organization
- **Initialization Pattern**:
  - Wait for DOM content loaded: `document.addEventListener("DOMContentLoaded", function () {...});`
  - Initialize variables at top of scope: `const chatForm = document.getElementById("chatForm");`
  - Check element existence before operations: `if (!createChannelForm) { console.error("Form not found"); return; }`
- **Functional Organization**:
  - Related functionality grouped in named functions: `async function loadTeams() {...}`
  - Event handling separated from business logic
  - Helper functions created for repeated operations
- **Event Handling**:
  - Event delegation for dynamic elements: `parentElement.addEventListener("click", function(event) {...})`
  - Clear event handler names: `createTeamForm.addEventListener("submit", async function (event) {...})`
  - Descriptive event handler functions: `function handleChannelClick(channelId, channelName) {...}`

### 2. Variables and Naming
- **Naming Conventions**:
  - camelCase for variables and functions: `const userRole = localStorage.getItem("userRole");`
  - PascalCase for classes and constructors: `const User = mongoose.model("User", userSchema);`
  - Constants in uppercase for true constants: `const API_URL = "http://localhost:5000";`
- **Descriptive Naming**:
  - Variables describe their content: `createDefaultChannelForm` not `form3`
  - Functions describe their action: `displayChannels()` not `showData()`
  - Boolean variables as questions: `isAdminPage`, `hasPendingRequest`
- **Variable Declaration**:
  - `const` by default for variables that won't change
  - `let` only when variable reassignment is necessary
  - Avoid `var` completely

### 3. Asynchronous Code
- **Modern Patterns**:
  - Use async/await for asynchronous operations: `async function fetchChannels() {...}`
  - Promise-based APIs with proper handling: `fetch(url).then(...).catch(...)`
  - Avoid callback nesting when possible
- **Error Handling**:
  - Try/catch around async code: `try { await fetch(...) } catch (error) {...}`
  - Specific error handling for different error types when appropriate
  - User-friendly error messages: `alert("Failed to create team! Check server logs.");`
- **Loading States**:
  - Clear loading indicators: `defaultChannelsList.innerHTML = '<li class="loading">Loading...</li>';`
  - Disable interactive elements during loading: `button.disabled = true;`
  - Restore UI state after completion or error

### 4. DOM Manipulation
- **Element Selection**:
  - Cache DOM elements for repeated access: `const sidebar = document.getElementById('sidebar');`
  - Use specific selectors: prefer ID or class selectors over tag selectors
  - Check element existence before operations: `if (!channelList) return;`
- **Content Creation**:
  - Use createElement for dynamic elements: `const channelButton = document.createElement('button');`
  - Build complex elements systematically: properties → attributes → content → event listeners → append
  - Clear container before bulk updates: `element.innerHTML = '';`
- **Attribute Handling**:
  - Set attributes with appropriate methods: `.setAttribute('data-channel-id', channel._id);`
  - Toggle classes with classList: `sidebar.classList.toggle('collapsed');`
  - Use dataset for data-* attributes: `button.dataset.channelId = channel._id;`

### 5. Error Handling and Logging
- **Consistent Error Logging**:
  - Use console.error for errors: `console.error("❌ Error loading teams:", error);`
  - Include context in error messages
  - Use emoji prefixes for visual scanning: `console.log("🔹 Starting to fetch channels...");`
- **Defensive Programming**:
  - Always check for null/undefined: `if (!createChannelForm || !createTeamForm) { return; }`
  - Validate parameters: `if (!channelId) { console.error("Invalid channel ID"); return; }`
  - Provide fallbacks for potential failures
- **User Feedback**:
  - Show user-friendly messages: `alert("✅ Team created successfully!");`
  - Display errors without technical details: `alert("Failed to create channel!");`
  - Provide recovery options when possible

### 6. API and Data Handling
- **Fetch Implementation**:
  - Proper fetch with options: 
    ```javascript
    const response = await fetch(`${API_URL}/admin/team`, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Authorization": "Bearer " + localStorage.getItem("token")
        },
        body: JSON.stringify({ teamName, users })
    });
    ```
  - Parse responses safely: `const data = await response.json();`
  - Handle network failures: `catch (error) { console.error("Network error:", error); }`
- **Data Validation**:
  - Validate all inputs before submission: `if (!name || !teamName || users.length === 0) { alert("Please fill all fields"); return; }`
  - Sanitize data before display
  - Check response status: `if (!response.ok) { throw new Error("Failed to fetch"); }`
- **State Management**:
  - Use localStorage for persistent data: `localStorage.setItem("token", token);`
  - Clear stale data when appropriate: `localStorage.removeItem("selectedChannelId");`
  - Handle state transitions gracefully

### 7. Security Practices
- **Authentication**:
  - Secure token handling: `headers: { "Authorization": "Bearer " + localStorage.getItem("token") }`
  - Token validation on protected routes
  - Login state verification before operations
- **Input Validation**:
  - Validate all user inputs: `if (!username || !password) { return res.status(400).json({ error: "Missing fields" }); }`
  - Sanitize data before insertion in DOM
  - Prevent common attacks (XSS, CSRF)
- **Permission Management**:
  - Check user roles for privileged operations: `if (req.user.role !== "admin") return res.status(403);`
  - Verify ownership before sensitive actions
  - Keep sensitive data out of client code

### 8. WebSocket Implementation
- **Connection Management**:
  - Proper setup with options: 
    ```javascript
    socket = io("http://localhost:5000", {
        reconnection: true,
        reconnectionAttempts: 5
    });
    ```
  - Event handling for connection states: `socket.on("connect", () => {...});`
  - Disconnection handling: `socket.on("disconnect", () => {...});`
- **Message Architecture**:
  - Clear event naming: `socket.on("message", (data) => {...});`
  - Channel/room based messaging: `socket.emit("join channel", channelId);`
  - Proper message formatting with metadata
- **Error Recovery**:
  - Handle socket errors: `socket.on("error", (error) => {...});`
  - Provide reconnection logic
  - Maintain state during disconnections

### 9. Code Quality and Maintainability
- **Formatting Standards**:
  - Consistent indentation: 4 spaces throughout
  - Clear line breaks between logical sections
  - Maximum line length consideration
- **Syntax Conventions**:
  - Semicolons at the end of statements
  - Consistent curly bracket placement
  - Proper spacing around operators
- **Documentation**:
  - Function purpose explained in comments
  - Complex logic documented: `// Check if user has a pending invitation`
  - Important decisions explained: `// Fall back to regular channels endpoint if new one isn't available`
- **Global Management**:
  - Limited use of global variables
  - Window-attached functions only when needed for cross-file access: `window.joinChannel = joinChannel;`
  - Clear interface definitions between modules
