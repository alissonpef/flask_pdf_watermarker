<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Flask PDF Watermarker</h1>

  <p>
    <strong>Flask web application that applies configurable text or image watermarks to PDF files in memory.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#environment-variables">Environment Variables</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

Flask PDF Watermarker processes uploaded PDF documents entirely in memory using `BytesIO` streams, avoiding temporary disk writes. Users can overlay either custom text (with configurable font size and color) or a PNG/JPEG image watermark, choosing between diagonal tiling or bottom-right placement and adjustable opacity.

The overlay is rendered onto a canvas via ReportLab and Pillow, then merged page-by-page onto the original document with PyPDF2 before streaming the resulting file back as a download. The repository is configured for serverless deployment on Vercel via `vercel.json`.

![Flask PDF Watermarker UI](assets/image.png)

### Built With

- [![Python][python-shield]][python-url]
- [![Flask][flask-shield]][flask-url]
- [![PyPDF2][pypdf2-shield]][pypdf2-url]
- [![Ruff][ruff-shield]][ruff-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Python 3.12+ and `uv`

### Installation

```bash
git clone https://github.com/alissonpef/flask_pdf_watermarker.git
cd flask_pdf_watermarker

# Copy environment template
cp .env.example .env

# Install dependencies
uv sync --all-extras --dev
```

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `SECRET_KEY` | Flask session and CSRF token signing key | No |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run the development server
uv run python main.py

# Lint check
uv run ruff check .

# Format check
uv run ruff format . --check
```

Once running, open `http://127.0.0.1:5000` in a browser, upload a PDF file, select text or image watermark options, and download the watermarked PDF.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── api/
│   ├── __init__.py         # Package marker
│   ├── forms.py            # WTForms upload and watermark validation
│   ├── index.py            # Flask routes and file download response
│   └── pdf_utils.py        # In-memory ReportLab/Pillow/PyPDF2 watermarking
├── assets/                 # UI screenshot and logo
├── static/                 # Stylesheets
├── templates/              # Jinja2 HTML template
├── .env.example            # Environment variables template
├── LICENSE                 # MIT License
├── main.py                 # Local development entrypoint
├── pyproject.toml          # Dependencies and Ruff configuration
├── vercel.json             # Vercel serverless routing configuration
└── README.md               # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/flask_pdf_watermarker/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/flask_pdf_watermarker" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/flask_pdf_watermarker](https://github.com/alissonpef/flask_pdf_watermarker)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/flask_pdf_watermarker.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/flask_pdf_watermarker/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/flask_pdf_watermarker.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/flask_pdf_watermarker/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/flask_pdf_watermarker.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/flask_pdf_watermarker/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/flask_pdf_watermarker.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/flask_pdf_watermarker/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[python-shield]: https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[flask-shield]: https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white
[flask-url]: https://flask.palletsprojects.com/
[pypdf2-shield]: https://img.shields.io/badge/PyPDF2-3.0-3776AB?style=for-the-badge&logo=python&logoColor=white
[pypdf2-url]: https://pypdf2.readthedocs.io/
[ruff-shield]: https://img.shields.io/badge/Linter-Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
