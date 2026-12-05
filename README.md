# SafeLibrary

Welcome to **SafeLibrary**, a project by the [houselearning](https://github.com/houselearning) organization. SafeLibrary is an in-house platform designed to provide secure, engaging, and accessible educational programs for students and teachers. Built using HTML and JavaScript, SafeLibrary prioritizes safety, simplicity, and adaptability for educational environments of all kinds.

---

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Safety & Privacy](#safety--privacy)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Features

- **Curated Educational Content**  
  Access a growing library of lessons, interactive modules, and resources focused on safety and learning.

- **Student & Teacher Modes**  
  User experience is tailored for both students and teachers, ensuring appropriate features and content access.

- **Safety-First Design**  
  The repository includes pages and tools that load shared analytics, Firebase, cookies, and other external services. Data handling can vary by page and provider; this project does not make a blanket claim that no personal data is collected or transmitted.

- **Web-based & Lightweight**  
  No app installation is required. Core static pages run in a modern browser; network-backed and embedded tools require their configured external services.

- **Extensible**  
  Add your own lessons and activities or modify existing ones via simple HTML and JS.

- **Interactive Tools**  
  Includes quizzes, activity modules, and tools to support classroom engagement.


<!--
## Demo

> Coming soon!  
> For now, clone the repository and open `index.html` in your browser to explore SafeLibrary locally.
-->

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari, etc.)
- An internet connection for hosted content, shared scripts, authentication, and network-backed tools.
- A local web server is recommended for testing pages that load modules or root-relative assets.

### Quick Start

1. **Clone the repository**
    ```sh
    git clone https://github.com/houselearning/safe-library.git
    cd safe-library
    ```

2. **Open in your web browser**
    - Double-click `index.html` to launch the app locally.
    - Or serve the directory with a lightweight local server (optional):
      ```sh
      npx serve .
      # Then open http://localhost:5000 in your browser
      ```

---

## Usage

### For Students

- Browse and complete lessons or activities.
- Take quizzes and get instant feedback.
- Use SafeLibrary as a self-guided learning hub.

### For Teachers

- Switch to Teacher Mode for additional controls.
- Use classroom tools and monitor student progress (future feature).
- Share SafeLibrary with students for safe, focused learning.


---

## Safety & Privacy

- Some pages use Firebase authentication or Firestore, shared analytics and consent scripts, browser storage, and third-party embedded content. These services may process account, activity, device, or network data according to their configuration and policies.
- Review the relevant page code, provider terms, and the [HouseLearning privacy statement](https://www.houselearning.org/privacy.html) before using the site with learners.
- Review and configure external integrations for your environment; the presence of educational content does not by itself certify a page or embedded provider for a particular privacy or compliance requirement.
---

## Contributing

We welcome educators, developers, and contributors!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a pull request

Please review our [contributing guidelines](https://github.com/houselearning/.github/blob/main/CONTRIBUTING.md) if available.

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

## Contact

Maintained by the [houselearning](https://github.com/houselearning) team.

- Open an issue for support or suggestions
- For general inquiries, contact the project maintainers via GitHub

---
