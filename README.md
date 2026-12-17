# HTML Input Types Example — HTML5 Form Inputs Practice Page

![HTML5](https://img.shields.io/badge/HTML5-form%20inputs-E34F26) ![No build step](https://img.shields.io/badge/build-none-green) ![Beginner friendly](https://img.shields.io/badge/level-beginner-blue)

A single-page HTML5 practice example demonstrating common form input types — text, password, checkbox, colour, date, email, file, number, radio, range and more — in one `index.html` file with explanatory comments. Created by Thushan Rathnayaka, a Sri Lankan software student in Japan, as an HTML learning exercise (page title: "Input Types Example").

## What is this HTML input types example?

This project is a static HTML page that shows one example of each common `<input>` type so a beginner can see how the browser renders them. It has no CSS, no JavaScript, no form submission and no backend: the inputs are for display and experimentation in the browser only.

## Input types demonstrated

- `text` (placeholder "Email") and `password`
- `button` (labelled "Login")
- `checkbox` ("Remember me")
- `color` colour picker
- `date` and `datetime-local`
- `email` with browser validation
- `file` upload picker
- `month`, `number`, `week`
- `radio` group (`name="gender"`: Male / Female)
- `range` slider

## Tech stack

| Layer | Technology in this repo |
|---|---|
| Markup | HTML5, single file `index.html` |
| Styling | None |
| Scripting | None |
| Build / server | None required; open the file in a browser |

## Page structure

```mermaid
flowchart TD
    Page[index.html Input Types Example] --> Text[text and password inputs]
    Page --> Button[button Login]
    Page --> Choice[checkbox and radio group]
    Page --> Pickers[color date datetime-local month week]
    Page --> Validated[email and number inputs]
    Page --> File[file input]
    Page --> Range[range slider]
```

## Project structure

```text
2025-last-project/
├── index.html
└── img/
    └── my.png   (included but not referenced by index.html)
```

## How to run / view the page

No installation or build step is needed: clone or download the repository and open `index.html` in any modern web browser. The Login button does not submit anything — there is no form action or script behind it.

## FAQ

**Does the login form work?** No. This is an input-types demonstration page; there is no form submission, JavaScript or backend.

**Which HTML input types are covered?** Text, password, button, checkbox, color, date, datetime-local, email, file, month, number, radio, range and week.

**Do I need a web server?** No. Opening `index.html` directly in a browser is enough.

## Project summary

| Field | Detail |
|---|---|
| Project | HTML Input Types Example (repository: `2025-last-project`) |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | HTML5 only; no CSS or JavaScript |
| Purpose | Beginner HTML practice: seeing how each form input type renders |
| Status | Single static practice page |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
