---
### Self-Healing Server Wiki

Welcome to the wiki for the **Self-Healing Server** project! This guide will help you install, configure, and use the Self-Healing Server, as well as contribute to its development. Follow these step-by-step instructions to get started.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
   - [Prerequisites](#prerequisites)
   - [Setup](#setup)
   - [Install Dependencies](#install-dependencies)
3. [Configuration](#configuration)
   - [Creating `config.json`](#creating-configjson)
4. [Running the Server](#running-the-server)
   - [Starting the Server](#starting-the-server)
5. [Running the Web Dashboard](#running-the-web-dashboard)
   - [Accessing the Dashboard](#accessing-the-dashboard)
6. [Unit Tests](#unit-tests)
   - [Running Tests](#running-tests)
7. [Development](#development)
   - [Adding New Features](#adding-new-features)
   - [Improving Existing Code](#improving-existing-code)
8. [Contributing](#contributing)
   - [How to Contribute](#how-to-contribute)
9. [Future Improvements](#future-improvements)
10. [Troubleshooting](#troubleshooting)
11. [License](#license)

---

## Introduction

The **Self-Healing Server** is a system that monitors server health and automatically takes corrective actions to maintain performance. It includes:

- Regular health checks (CPU, memory, disk space, response time)
- Adaptive thresholds that adjust based on server usage
- Automatic restarts for services if issues are detected
- Distributed monitoring for multiple servers
- Alerts and logs for administrators
- Integration with Prometheus for advanced monitoring
- Machine learning for detecting anomalies

---

## Installation

### Prerequisites

Before you begin, make sure you have:

- **Python 3.7 or higher**: Download and install from [Python's official website](https://www.python.org/downloads/).
- **Git**: Install Git from [Git's official website](https://git-scm.com/downloads).
- **Virtual Environment**: A Python tool for managing dependencies.

### Setup

1. **Clone the Repository**

   Open your command line or terminal and run:

   ```sh
   git clone https://github.com/yourusername/self-healing-server.git
   cd self-healing-server
   ```

2. **Create and Activate a Virtual Environment**

   Create a virtual environment to keep dependencies isolated:

   ```sh
   python -m venv venv
   ```

   Activate the virtual environment:

   - On Windows:
     ```sh
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```sh
     source venv/bin/activate
     ```

### Install Dependencies

With the virtual environment active, install the required libraries:

```sh
pip install -r requirements.txt
```

---

## Configuration

### Creating `config.json`

1. Create a file named `config.json` in the root directory of your project.

2. Add the following content to `config.json`, adjusting the values as needed:

   ```json
   {
     "server_urls": ["http://localhost:8000/health"],
     "cpu_threshold": 80,
     "memory_threshold": 80,
     "disk_threshold": 90,
     "response_time_threshold": 2.0,
     "check_interval": 60,
     "alert_email": "admin@example.com",
     "log_level": "INFO",
     "prometheus_port": 9090
   }
   ```

   - **`server_urls`**: URLs for health checks.
   - **`cpu_threshold`**: CPU usage percentage that triggers self-healing.
   - **`memory_threshold`**: Memory usage percentage threshold for self-healing.
   - **`disk_threshold`**: Disk usage percentage threshold for self-healing.
   - **`response_time_threshold`**: Maximum acceptable response time in seconds.
   - **`check_interval`**: Time (in seconds) between health checks.
   - **`alert_email`**: Email address for notifications.
   - **`log_level`**: Logging level (e.g., INFO, DEBUG).
   - **`prometheus_port`**: Port for Prometheus metrics.

---

## Running the Server

### Starting the Server

1. Make sure `config.json` is properly configured.
2. Run the server by executing:

   ```sh
   python main.py
   ```

   The server will start, perform health checks, and take actions based on the configuration.

---

## Running the Web Dashboard

### Accessing the Dashboard

1. Navigate to the `web_dashboard` directory:

   ```sh
   cd web_dashboard
   ```

2. Ensure the virtual environment is activated.

3. Start the Flask web application:

   ```sh
   python app.py
   ```

4. Open your web browser and go to `http://localhost:5000` to view the dashboard.

---

## Unit Tests

### Running Tests

To ensure the code works correctly, run unit tests:

1. **Run Unit Tests**:

   ```sh
   python -m unittest discover tests
   ```

2. **For Advanced Testing with pytest**:

   ```sh
   pip install pytest
   pytest
   ```

   Ensure all new features and fixes are covered by tests.

---

## Development

### Adding New Features

1. **Develop the Feature**: Implement the feature in the appropriate file.
2. **Update Configurations**: Modify `config.json` if needed.
3. **Test the Feature**: Write unit tests to cover the new feature.
4. **Update Documentation**: Reflect changes in this README.

### Improving Existing Code

1. **Refactor**: Break large functions into smaller ones and improve naming.
2. **Enhance Logging**: Ensure detailed and structured logging.
3. **Security**: Sanitize inputs and handle sensitive data securely.
4. **Document Changes**: Update the README and comments in the code.

---

## Contributing

### How to Contribute

1. **Fork the Repository**: Create a copy of the repository under your GitHub account.
2. **Create a Feature Branch**: Use a descriptive name for your branch (`git checkout -b feature/your-feature`).
3. **Make Changes**: Implement your changes.
4. **Commit Your Changes**: Use clear commit messages (`git commit -am 'Add feature X'`).
5. **Push Your Branch**: Push to your fork (`git push origin feature/your-feature`).
6. **Open a Pull Request**: Submit a Pull Request to the main repository, describing your changes.

Ensure your code follows the project’s coding standards and passes all tests.

---

## Future Improvements

- **Better Anomaly Detection**: Improve machine learning models.
- **Dashboard Enhancements**: Update the UI/UX of the web dashboard.
- **Extended Metrics**: Support more metrics and services.
- **Scalability**: Optimize for better performance with larger deployments.

---

## Troubleshooting

**Service Not Restarting**:
- Check `restart_service` in `service_manager.py` for proper implementation and permissions.

**High CPU Usage Alerts**:
- Verify CPU threshold settings in `config.json` and check CPU monitoring in `adaptive_health_checks.py`.

**Distributed Monitoring Issues**:
- Ensure server URLs in `config.json` are correct and monitored services are running.

**Prometheus Metrics**:
- Verify Prometheus configuration and ensure it’s scraping metrics from the correct endpoint.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Thank you for your interest in the Self-Healing Server project! For any questions or support, please open an issue on GitHub or contact us through the repository.