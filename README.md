# Lendi Institute – Department of CSE (Web Technologies Lab)

A static HTML5 webpage created for the **B.Tech II Year – Web Technologies Lab** showcasing the Department of Computer Science and Engineering at Lendi Institute of Engineering and Technology.

## Features

- **Navigation Header**: Quick anchor links to *About*, *Courses & Departments*, *Timetable*, and *Contact & Enquiry*.
- **About Section**: College overview with text formatting (`<b>`, `<i>`, `<sup>`, `<sub>`, `<mark>`), campus image preview, and links to external portals.
- **Academics & Departments**:
  - Ordered admission steps (`<ol>`)
  - Nested campus facilities list, including a Database Lab (`MySQL`, `MongoDB`)
  - Department descriptions using a definition list (`<dl>`, `<dt>`, `<dd>`)
- **Weekly Lab Timetable**: HTML table with `rowspan` and `colspan` for lunch breaks, workshops, seminar/library blocks, and project work.
- **Admission Enquiry Form**: Inputs for name, email, gender (radio buttons), preferred department dropdown (including CSE, CSSE, ECE, MECH, and Civil), facility checkboxes, message textarea, and submit/reset controls.

## Project Structure

```text
.
├── index.html      # Main HTML document (your provided code)
├── lendi.png       # Campus image referenced by <img src="lendi.png">
└── README.md       # Project documentation
```

## How to Run

1. Clone or download the repository.
2. Place `lendi.png` in the same folder as the HTML file.
3. Open the `.html` file in any web browser (Chrome, Edge, Firefox).

## Notes & Known Limitations

- The image link currently points to a local Windows path (`D:\wtlab\lendi.png`), which will not open for other users on GitHub. Update that `href` to a relative path (like `lendi.png`) or remove it before publishing.
- The enquiry form uses `action="#"` with no backend handler, so submissions do not save data.
