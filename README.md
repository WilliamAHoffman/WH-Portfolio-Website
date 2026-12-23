# William Hoffman Portfolio

A personal portfolio featuring an introduction, selected software and game projects, and community and usability work through Serve IT.

## Pages

- `index.html` — Introduction, education, and areas of interest.
- `projects.html` — Selected software, game, procedural generation, and augmented reality projects.
- `serve-it.html` — Community work and Serve IT project experience.

## Built with

- HTML, CSS, and JavaScript
- Bootstrap 5.3.3, loaded from jsDelivr

The pages load the shared navigation and footer with JavaScript `fetch()` calls. Run the site through a local web server rather than opening an HTML file directly. For example, from the project folder, run `python -m http.server` and open `http://localhost:8000`.

Project cards link to GitHub or itch.io when a project link is available. Image assets are stored in the `Images/` folder. The Python data-mining project also expects its dataset file to be present in the repository.
