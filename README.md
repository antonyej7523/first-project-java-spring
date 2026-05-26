# First Project - Spring Boot MVC

A Spring Boot web application demonstrating the MVC design pattern with Thymeleaf templating engine.

## Technologies Used

- Java 17
- Spring Boot
- Spring MVC
- Thymeleaf (Template Engine)
- Maven

## Project Structure

```
src/main/
├── java/com/example/project1/
│   ├── Project1Application.java      # Main Spring Boot entry point
│   └── GreetingController.java       # Handles HTTP requests
└── resources/
    ├── static/
    │   └── VistulaUniversity-logo.jpg # Static image file
    ├── templates/
    │   └── greeting.html              # Thymeleaf HTML template
    └── application.properties         # Application configuration
```

## How to Run

1. Clone the repository
2. Open in IntelliJ IDEA
3. Run `Project1Application.java`
4. Application starts on `http://localhost:8080`

## Use Cases

### 1. Root Endpoint — GET

**URL:** `http://localhost:8080/`

**Method:** GET

**Description:** Returns a simple text response from the first Spring controller using `@ResponseBody` annotation.

**Response:**
```
Hello Vistula, in my first Spring controller.
```

![Root endpoint](screenshots/root-endpoint.png)

---

### 2. Greeting Page — GET

**URL:** `http://localhost:8080/greeting?name=Vistula`

**Method:** GET

**Description:** Returns an HTML view using Thymeleaf template engine. Accepts an optional `name` parameter. If no name is provided, defaults to "World".

**Parameters:**

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `name` | No | World | Name to display in greeting |

**Examples:**
- `http://localhost:8080/greeting?name=Vistula` → Hello, Vistula!
- `http://localhost:8080/greeting` → Hello, World!

![Greeting page](screenshots/greeting-page.png)

---

## How It Works

### MVC Pattern

This application follows the **Model-View-Controller** design pattern:

- **Model** — data passed to the view via `Model.addAttribute()`
- **View** — `greeting.html` Thymeleaf template that renders the HTML
- **Controller** — `GreetingController` that handles HTTP requests

### Request Flow

1. User sends GET request to `/greeting?name=Vistula`
2. `GreetingController` receives the request via `@GetMapping("/greeting")`
3. The `name` parameter is read using `@RequestParam`
4. The name is added to the `Model` using `model.addAttribute("name", name)`
5. The controller returns `"greeting"` — Spring looks for `greeting.html` in templates
6. Thymeleaf renders the HTML with `th:text="'Hello, ' + ${name} + '!'"``
7. The final HTML page is returned to the browser

---

## Key Annotations Explained

| Annotation | Description |
|-----------|-------------|
| `@SpringBootApplication` | Marks the main class, enables auto-configuration |
| `@Controller` | Marks class as MVC controller that returns views |
| `@GetMapping` | Maps HTTP GET requests to handler methods |
| `@RequestParam` | Reads query parameter from the URL |
| `@ResponseBody` | Returns data directly in response body (not a view) |

### `@Controller` vs `@RestController`

- `@Controller` — returns a **view name** (HTML page via Thymeleaf)
- `@RestController` — returns **data** directly (JSON, text) — used in Task 2

### `@ResponseBody`

When added to a method inside a `@Controller` class, it tells Spring to return the value directly as the HTTP response body instead of looking for a view template.

---

## Thymeleaf Template

Thymeleaf is a server-side Java template engine that allows dynamic HTML rendering.

Key syntax used in `greeting.html`:

```html
<!-- Display dynamic text -->
<p th:text="'Hello, ' + ${name} + '!'" />

<!-- Display image from static folder -->
<img th:src="@{/VistulaUniversity-logo.jpg}" width="400" height="400"/>
```

- `th:text` — sets the text content dynamically
- `${name}` — reads the `name` attribute from the Model
- `th:src` — sets image source dynamically
- `@{/...}` — resolves path to static resources
