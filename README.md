# LumiForge - UDHVRIV

<p align="center">
  <a href="https://www.rubyonrails.org" target="_blank">
    <img src="https://rubyonrails.org/assets/images/rails-logo.svg" alt="Ruby on Rails" width="120">
  </a>
  <a href="#" target="_blank">
    <img src="https://via.placeholder.com/150/007bff/ffffff?text=LumiForge+Logo" alt="LumiForge Logo" width="120">
  </a>
</p>

## Table of Contents

*   [About the Project](#about-the-project)
    *   [What is LumiForge?](#what-is-lumiforge)
    *   [The Vision Behind UDHVRIV](#the-vision-behind-udhvriv)
    *   [Problem Statement](#problem-statement)
    *   [Our Solution](#our-solution)
*   [Key Features](#key-features)
    *   [Universal Data Ingestion & Harmonization](#universal-data-ingestion--harmonization)
    *   [Advanced Data Transformation & ETL Pipelines](#advanced-data-transformation--etl-pipelines)
    *   [Interactive Data Visualization Dashboards](#interactive-data-visualization-dashboards)
    *   [Customizable Reporting Engine](#customizable-reporting-engine)
    *   [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
    *   [Real-time Data Updates & Notifications](#real-time-data-updates--notifications)
    *   [Robust API for Integration](#robust-api-for-integration)
    *   [Audit Trails & Compliance Monitoring](#audit-trails--compliance-monitoring)
    *   [Scalable & Secure Architecture](#scalable--secure-architecture)
*   [Technical Stack](#technical-stack)
    *   [Backend](#backend)
    *   [Frontend](#frontend)
    *   [Database](#database)
    *   [Background Processing & Caching](#background-processing--caching)
    *   [Testing & Quality Assurance](#testing--quality-assurance)
    *   [Deployment & Infrastructure Considerations](#deployment--infrastructure-considerations)
*   [Architecture Overview](#architecture-overview)
    *   [Monolithic Core with Service-Oriented Principles](#monolithic-core-with-service-oriented-principles)
    *   [Data Flow](#data-flow)
    *   [Security Layers](#security-layers)
*   [Prerequisites](#prerequisites)
*   [Installation Guide](#installation-guide)
    *   [1. Clone the Repository](#1-clone-the-repository)
    *   [2. Install Ruby & Bundler](#2-install-ruby--bundler)
    *   [3. Install JavaScript Dependencies](#3-install-javascript-dependencies)
    *   [4. Database Setup](#4-database-setup)
    *   [5. Environment Variables](#5-environment-variables)
    *   [6. Start Services](#6-start-services)
    *   [7. Accessing the Application](#7-accessing-the-application)
*   [Configuration](#configuration)
    *   [`config/application.rb`](#configapplicationrb)
    *   [`config/database.yml`](#configdatabaseyml)
    *   [`config/credentials.yml.enc`](#configcredentialsymlenc)
    *   [`config/initializers`](#configinitializers)
*   [Usage](#usage)
    *   [Admin User First Login](#admin-user-first-login)
    *   [Creating Data Connectors](#creating-data-connectors)
    *   [Building Transformation Workflows](#building-transformation-workflows)
    *   [Designing Dashboards & Reports](#designing-dashboards--reports)
    *   [Managing Users & Roles](#managing-users--roles)
*   [Running Tests](#running-tests)
    *   [Unit and Integration Tests](#unit-and-integration-tests)
    *   [Feature (System) Tests](#feature-system-tests)
    *   [Frontend Tests](#frontend-tests)
*   [Deployment](#deployment)
    *   [Environment Specifics](#environment-specifics)
    *   [Continuous Integration/Continuous Deployment (CI/CD)](#continuous-integrationcontinuous-deployment-cicd)
*   [API Documentation](#api-documentation)
*   [Roadmap](#roadmap)
    *   [Short-Term Goals](#short-term-goals)
    *   [Mid-Term Goals](#mid-term-goals)
    *   [Long-Term Vision](#long-term-vision)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Bug Reports](#bug-reports)
    *   [Feature Requests](#feature-requests)
    *   [Pull Request Guidelines](#pull-request-guidelines)
    *   [Code of Conduct](#code-of-conduct)
*   [Support](#support)
*   [Team / Authors](#team--authors)
*   [License](#license)
*   [Acknowledgments](#acknowledgments)

---

## About the Project

### What is LumiForge?

LumiForge is a sophisticated and robust Ruby on Rails application meticulously crafted to serve as a **Universal Data Harmonization and Visualization Reporting Interface for Vertical Industries (UDHVRIV)**. At its core, LumiForge is a powerful, centralized platform designed to dismantle the silos of disparate data sources that plague modern enterprises. It empowers organizations, especially those within complex vertical industries such as healthcare, finance, manufacturing, and logistics, to seamlessly ingest, transform, analyze, and intuitively visualize their critical operational and strategic data.

We believe that actionable insights are the bedrock of competitive advantage. LumiForge aims to be the light that illuminates hidden patterns and opportunities within your data, forging clarity from complexity.

### The Vision Behind UDHVRIV

The "UDHVRIV" moniker is not just an acronym; it encapsulates our foundational vision:
*   **Universal:** To connect with virtually any data source, regardless of format or origin.
*   **Data Harmonization:** To cleanse, standardize, and unify data from diverse systems into a coherent, consistent, and reliable format.
*   **Visualization:** To transform raw data into engaging, interactive, and easily digestible visual narratives, making complex information accessible to all stakeholders.
*   **Reporting:** To provide flexible and powerful reporting capabilities, enabling scheduled or on-demand generation of comprehensive business intelligence reports.
*   **Interface:** To offer an intuitive, user-friendly experience that abstracts away underlying technical complexities, allowing users to focus on insights.
*   **Vertical Industries:** To specifically address the nuanced data challenges and regulatory requirements inherent in specialized sectors, providing tailored solutions rather than a one-size-fits-all approach.

### Problem Statement

In today's data-rich environment, many organizations struggle with:
1.  **Data Fragmentation:** Information resides in numerous systems (ERPs, CRMs, legacy databases, spreadsheets, APIs), making a holistic view impossible.
2.  **Data Inconsistency:** Lack of standardization across sources leads to conflicting metrics and unreliable reports.
3.  **Manual Data Processing:** Tedious, error-prone manual ETL (Extract, Transform, Load) processes consume valuable time and resources.
4.  **Limited Accessibility:** Business users often depend on IT or data analysts to generate reports, leading to delays in decision-making.
5.  **Lack of Real-time Insights:** Critical operational decisions are often based on outdated information.
6.  **Scalability & Security Concerns:** Existing solutions often fail to scale with data growth or meet stringent industry security and compliance standards.

### Our Solution

LumiForge addresses these challenges head-on by providing:
*   **Centralized Data Hub:** A unified platform for all your organizational data.
*   **Automated ETL Workflows:** Streamlined, configurable pipelines for data ingestion and transformation.
*   **Empowering Self-Service BI:** Intuitive tools that enable business users to create their own dashboards and reports without extensive technical expertise.
*   **Real-time Decision Support:** Features like live data updates and alerts to ensure decisions are always based on the freshest information.
*   **Enterprise-Grade Security:** Robust authentication, authorization, and data encryption to protect sensitive information.
*   **Scalable Architecture:** Built on a modern, performant stack capable of handling ever-increasing data volumes and user loads.

LumiForge is not just a tool; it's a strategic asset designed to unlock your data's full potential, driving efficiency, fostering innovation, and cementing your organization's position at the forefront of its industry.

---

## Key Features

LumiForge offers a comprehensive suite of features engineered to provide a seamless and powerful data intelligence experience.

### Universal Data Ingestion & Harmonization

*   **Diverse Connector Library:** Supports a wide array of data sources including PostgreSQL, MySQL, SQL Server, Oracle, MongoDB, CSV/Excel files, RESTful APIs, FTP/SFTP servers, and cloud storage (S3, Google Cloud Storage, Azure Blob Storage).
*   **Schema Inference & Mapping:** Automatically detects source schema and provides an intuitive interface for mapping disparate fields to a unified conceptual model.
*   **Incremental & Full Loads:** Configurable options for fetching new data or performing complete data refreshes to optimize resource usage and ensure data freshness.
*   **Data Pre-validation:** Built-in mechanisms to validate incoming data against defined rules, flagging anomalies or errors before harmonization.

### Advanced Data Transformation & ETL Pipelines

*   **No-Code/Low-Code Transformation Editor:** A visual, drag-and-drop interface for building complex data transformation workflows. Users can apply functions like filtering, aggregation, joining, pivoting, unpivoting, string manipulation, and data type conversions without writing a single line of code.
*   **Custom Scripting Support:** For highly specific transformation logic, provides capabilities to embed custom Ruby or Python scripts within the ETL pipeline.
*   **Version Control for Workflows:** Tracks changes to transformation pipelines, allowing for rollbacks and collaborative development.
*   **Scheduled & Event-Driven Execution:** ETL jobs can be scheduled at specific intervals (e.g., hourly, daily) or triggered by external events (e.g., file upload, API call).
*   **Error Handling & Logging:** Robust error detection and logging for all ETL processes, with configurable alerts for failures.

### Interactive Data Visualization Dashboards

*   **Rich Charting Library:** Offers a comprehensive collection of interactive charts (bar, line, pie, scatter, area, geo maps, heatmaps, treemaps, funnel charts) powered by modern JavaScript visualization libraries.
*   **Drag-and-Drop Dashboard Builder:** Intuitive interface for designing custom dashboards, allowing users to effortlessly arrange, resize, and configure widgets.
*   **Dynamic Filtering & Drilling:** Users can interact with dashboards to apply filters, drill down into granular data, and explore relationships between different data points.
*   **Template Library:** Pre-built industry-specific dashboard templates to accelerate setup and provide best-practice starting points.
*   **Export Options:** Export dashboards and individual visualizations to various formats (PDF, PNG, CSV, Excel) for sharing and presentations.

### Customizable Reporting Engine

*   **Ad-Hoc Report Generation:** Empower users to create custom reports on the fly by selecting specific data fields, applying filters, and defining aggregation methods.
*   **Scheduled Report Delivery:** Configure reports to be generated automatically and delivered to designated recipients via email or other channels at set intervals.
*   **Report Versioning:** Maintain a history of generated reports, facilitating comparisons over time.
*   **Conditional Formatting:** Apply visual cues (e.g., color-coding, icons) to highlight key metrics or anomalies within reports.
*   **Multi-format Output:** Generate reports in PDF, HTML, CSV, and Excel formats.

### Role-Based Access Control (RBAC)

*   **Granular Permissions:** Define precise permissions for users and roles, controlling access to specific data sources, transformation workflows, dashboards, reports, and even individual data fields.
*   **User & Group Management:** Centralized administration for managing users, assigning roles, and organizing users into groups for simplified permission management.
*   **Secure Authentication:** Integrates with standard authentication protocols (e.g., Devise for local auth, potential for OAuth/SAML integration for SSO).

### Real-time Data Updates & Notifications

*   **WebSockets Integration:** Utilizes WebSockets for real-time updates on dashboards and reports, ensuring users always see the freshest data without manual refreshes.
*   **Configurable Alerts:** Set up alerts based on predefined thresholds or anomalies in data. Notifications can be delivered via email, in-app messages, or integrated messaging platforms.
*   **Live Activity Feed:** An in-app feed providing updates on data ingestion status, ETL job completion, and important system events.

### Robust API for Integration

*   **RESTful API:** A well-documented, secure RESTful API for programmatic interaction with LumiForge. Allows external systems to ingest data, trigger ETL jobs, fetch report data, and manage users.
*   **Webhooks:** Supports webhooks to notify external systems of specific events within LumiForge (e.g., new report generated, data source updated).
*   **API Key Management:** Secure generation and management of API keys for authentication and authorization of external applications.

### Audit Trails & Compliance Monitoring

*   **Comprehensive Activity Logging:** Tracks all user actions, data modifications, ETL job executions, and system events, providing a detailed audit trail.
*   **Data Lineage Tracking:** Traces data from its origin source through all transformation steps to its final representation in dashboards and reports, crucial for compliance and debugging.
*   **Compliance Readiness:** Designed with features to assist organizations in meeting regulatory requirements such as GDPR, HIPAA, and industry-specific mandates.

### Scalable & Secure Architecture

*   **Containerization Ready:** Optimized for deployment in containerized environments (Docker, Kubernetes) for enhanced scalability and portability.
*   **Performance Optimization:** Leverages caching, asynchronous processing, and efficient database querying to ensure high performance even with large datasets.
*   **Encryption at Rest & In Transit:** All sensitive data is encrypted, both when stored (at rest) and when transmitted across networks (in transit) using industry-standard protocols.
*   **Regular Security Audits:** Commitment to regular security reviews and adherence to best practices for web application security.

---

## Technical Stack

LumiForge is built on a modern, robust, and widely-adopted technical stack, meticulously chosen for its performance, scalability, security, and developer-friendliness.

### Backend

*   **Ruby on Rails (7.x):** The core framework, providing a strong MVC architecture, convention over configuration, and a rich ecosystem of gems. Chosen for rapid development, maintainability, and enterprise-grade capabilities.
*   **Ruby (3.x):** The powerful, elegant programming language powering Rails.
*   **Puma:** A fast, concurrent, and high-performance HTTP web server for Ruby applications.
*   **Rack:** The interface between web servers and Ruby frameworks.

### Frontend

*   **Vite with React/Hotwire (Stimulus & Turbo):** A hybrid approach leveraging the best of both worlds.
    *   **Hotwire (Stimulus, Turbo Frames, Turbo Streams):** For delivering highly interactive, performant user experiences with minimal JavaScript, maximizing Rails' rendering capabilities. This provides a "native app" feel with server-rendered HTML.
    *   **React (via `jsbundling-rails` and Vite):** Used strategically for highly complex, data-intensive components within dashboards where a rich client-side state management and component-based architecture offers superior interactivity and performance (e.g., our custom dashboard builder, intricate chart configurations).
    *   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs directly in your markup, ensuring consistency and maintainability.
    *   **PostCSS:** For processing CSS with plugins, including autoprefixing and optimizations.
*   **D3.js / Chart.js / ECharts:** For dynamic and interactive data visualizations within the dashboard modules, providing a flexible and powerful charting engine.

### Database

*   **PostgreSQL (14+):** The primary relational database. Chosen for its robust feature set, strong ACID compliance, excellent performance, advanced indexing capabilities, JSONB support, and proven reliability in production environments, especially for complex analytical queries.
*   **ActiveRecord:** Rails' ORM for seamless interaction with the PostgreSQL database.

### Background Processing & Caching

*   **Redis:** An open-source, in-memory data structure store used as:
    *   **Cache Store:** For fragment caching, low-level caching, and action caching to speed up frequently accessed data and pages.
    *   **Message Broker:** The backbone for Sidekiq, enabling efficient asynchronous job processing.
    *   **Session Store:** Optionally used for storing user sessions for horizontal scalability.
*   **Sidekiq:** A high-performance, open-source background processing framework for Ruby. Used for:
    *   **ETL Job Execution:** Running data ingestion, transformation, and loading pipelines asynchronously.
    *   **Report Generation:** Offloading heavy report compilation.
    *   **Notification Delivery:** Sending emails and in-app alerts.
    *   **Real-time Updates:** Pushing data via WebSockets after processing.
*   **Action Cable:** Rails' integrated WebSockets framework, powered by Redis, for real-time features like live dashboard updates and notifications.

### Testing & Quality Assurance

*   **RSpec:** The leading BDD (Behavior-Driven Development) framework for Ruby, used for unit and integration testing of the backend logic.
*   **Capybara:** For simulating user interactions in a browser, used with RSpec for feature (system) testing to ensure end-to-end functionality.
*   **Factory Bot:** For creating test data factories, making tests more readable and maintainable.
*   **Faker:** For generating realistic placeholder data in tests.
*   **Jest / React Testing Library:** For unit and integration testing of React components.
*   **RuboCop:** A static code analyzer (linter) for Ruby, enforcing code style and best practices.

### Deployment & Infrastructure Considerations

*   **Docker:** For containerizing the application, providing isolated and consistent environments across development, testing, and production.
*   **Docker Compose:** For orchestrating multi-container Docker applications (e.g., Rails, PostgreSQL, Redis, Sidekiq) in development.
*   **Kubernetes (K8s):** The ideal production orchestration platform for scalable, resilient deployments in cloud environments.
*   **NGINX/Caddy:** As a reverse proxy and load balancer in production, serving static assets and terminating SSL.
*   **Cloud Platforms:** Designed for deployment on major cloud providers like AWS, Google Cloud Platform (GCP), or Azure.

This robust stack ensures that LumiForge is not only powerful and feature-rich but also performant, scalable, secure, and maintainable for long-term evolution and growth.

---

## Architecture Overview

LumiForge is architected to balance the agility and rapid development benefits of a monolithic Ruby on Rails application with the modularity and scalability principles often associated with service-oriented architectures. This hybrid approach ensures a cohesive development experience while allowing for logical separation of concerns and potential future microservices extraction.

### Monolithic Core with Service-Oriented Principles

The application is primarily a well-structured Rails monolith, adhering to MVC patterns and leveraging the framework's strengths for routing, controllers, models, and views. However, internal services are defined using Plain Old Ruby Objects (POROs) or dedicated `app/services` classes, which encapsulate business logic related to specific domains, such as `DataIngestionService`, `TransformationEngine`, `ReportGenerationService`, and `DashboardBuilder`.

<p align="center">
  <img src="https://mermaid.ink/img/pako:eNqNVVtu2zAM_RWCb8GgHYWcE9K-3mNpgKAtC3Z2g-zAYyqIe-89c0rSkvT9Nq39n0iBqD0p9-w3_lG5k34EStlK1a0D16V6k9o6-rYVp4JzDk6qJj08eP-r8m22Hw_rQh_j98f2b7y0u-c_n-p_0cW97R2Q-1-h5NqX92P_n6w1g72i27i_n3qM2_f_tP2Q_vX3h5j3g4_vD48wW4jF-p_3-4V4v3D883P9G6g3rV8L09C-w3k4_fJ3h4jG7M9G_n2XhO0Fh9GgW5qM3H-2M09P3G5W3Q3X_V-j_X3rX557d-iW0v1D_eX4eG_2g59Qz4_2H49Wj4Yd_354c_n0g50Q1T_y49U6i1N3B7Yt8H2x8-6u1_2d-vj7s9j5s8-fD86P9x6g9-u7eP9O-L_t9P_z_y3805-g15e-B0-H32g9-M116W9N31z_gJ_tW_D7_WpYl578f1_Qv7Xw9bJ_8B_Jg3d0P1v_w7-xL3139C77x3d0-5_4v7Vv9g07N_W_2T1f7Y_0n_2xN_5F_9R-r_5bJt49F_9v9j9c836u_3_wV3t4G7t7A2_Yk-3kK8t4O4-H0_t7A9s7_J61_F75f_t7_3sF5_s_2d95bK68d4_93V5eS974f_2W23mK9WfL_e5_x13p2n_v-9l-9m7p_e_n-h_p2f3B0Bw73n2_w7_t3n_kE-4_uD7uX73x6d_fH-2f22h84_34B9l_9_H_mY21-1s-vP3nO3t-YJp7yXoWd3x74_d22h9j_9v3d90f23-8c4_z6f23-6D9v-5d-fP9i2_2P_pM_H_qN-329v1M-329v1A9_wG5l5y8" alt="LumiForge Architecture Diagram" />
</p>

1.  **Client (Web Browser/API Client):** Users interact with LumiForge through a modern web browser, consuming HTML rendered by Rails (enhanced with Hotwire) and interactive React components. External systems interact via the RESTful API.
2.  **Web Server (Puma):** Handles incoming HTTP requests, routes them to the appropriate Rails controllers.
3.  **Rails Application:**
    *   **Controllers:** Process requests, interact with models and services, prepare data for views.
    *   **Models (ActiveRecord):** Represent business entities, manage database interactions, enforce validations, define relationships.
    *   **Views (ERB/React):** Render the user interface. ERB for core pages, React components for highly interactive sections.
    *   **Services:** Encapsulate complex business logic, acting as an abstraction layer between controllers and models. Examples include `DataConnectorService`, `ETLWorkflowService`, `ReportGenerationService`, `AuthService`.
    *   **Jobs (ActiveJob/Sidekiq):** Define background tasks for asynchronous processing (e.g., large data imports, report generation, email notifications).
    *   **Action Cable:** Manages WebSocket connections for real-time updates and notifications.
    *   **Authorization (Pundit):** Handles granular permission checks based on user roles and resources.
4.  **Redis:** Serves as a high-performance cache, a message broker for Sidekiq, and a pub/sub mechanism for Action Cable.
5.  **Sidekiq Workers:** Dedicated processes that pick up and execute background jobs from the Redis queue.
6.  **PostgreSQL Database:** The central persistent data store for all application data, including user accounts, data source configurations, transformation rules, dashboard layouts, and aggregated data.

### Data Flow

*   **Ingestion:** Users configure Data Connectors via the UI. When triggered (manually or by schedule), a Sidekiq job is enqueued. This job utilizes the `DataConnectorService` to connect to external data sources, extract raw data, and store it in a staging area within PostgreSQL or an intermediate data lake.
*   **Transformation (ETL):** Once data is in the staging area, `ETLWorkflowService` (often triggered by another Sidekiq job) applies user-defined transformation rules. This involves cleansing, standardizing, aggregating, and joining data, ultimately loading it into a harmonized data warehouse schema within PostgreSQL.
*   **Visualization & Reporting:** The harmonized data is then queried by the `DashboardBuilder` and `ReportGenerationService` to populate interactive dashboards and generate static reports. These services optimize queries to PostgreSQL and leverage caching (Redis) for performance.
*   **Real-time Updates:** When new data is ingested and processed, or a report is generated, `Action Cable` can push notifications and updated data snippets to connected clients (browsers) using WebSockets, ensuring dashboards remain current.

### Security Layers

*   **Authentication (Devise):** Handles user registration, login, and session management.
*   **Authorization (Pundit):** Enforces fine-grained access control to resources and actions based on user roles.
*   **Encrypted Credentials (`credentials.yml.enc`):** Securely stores sensitive API keys and secrets.
*   **SSL/TLS:** All network communication is expected to be secured with HTTPS.
*   **Data Encryption:** Sensitive data within the PostgreSQL database is encrypted at rest using database-level or application-level encryption strategies.
*   **Input Validation:** Comprehensive server-side validation to prevent common web vulnerabilities like SQL injection and XSS.

This architecture ensures LumiForge is highly functional, maintainable, and adaptable to evolving business requirements and technical demands.

---

## Prerequisites

Before you begin with the installation, ensure you have the following software installed on your development machine:

*   **Ruby:** Version `3.1.x` or higher. We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   [rbenv installation guide](https://github.com/rbenv/rbenv#installation)
    *   [RVM installation guide](https://rvm.io/rvm/install)
*   **Bundler:** Ruby's dependency manager.
    *   `gem install bundler`
*   **Node.js:** Version `16.x` or higher. Used for JavaScript dependency management and asset compilation (Vite).
    *   [Node.js installation guide](https://nodejs.org/en/download/)
*   **Yarn:** JavaScript package manager.
    *   `npm install --global yarn` (if you have npm)
    *   [Yarn installation guide](https://yarnpkg.com/getting-started/install)
*   **PostgreSQL:** Version `14.x` or higher. The relational database used by LumiForge.
    *   [PostgreSQL installation guide](https://www.postgresql.org/download/)
*   **Redis:** Version `6.x` or higher. Used for caching and background job processing.
    *   [Redis installation guide](https://redis.io/download/)
*   **Git:** For cloning the repository.
    *   [Git installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
*   **ImageMagick (Optional but recommended):** Required if you plan to enable image processing (e.g., user avatars, custom dashboard icons).
    *   `brew install imagemagick` (macOS)
    *   `sudo apt-get install imagemagick` (Ubuntu/Debian)

---

## Installation Guide

Follow these steps to get LumiForge up and running on your local machine for development.

### 1. Clone the Repository

First, clone the LumiForge repository to your local machine:

```bash
git clone https://github.com/your-organization/lumi_forge.git
cd lumi_forge
```

### 2. Install Ruby & Bundler

Ensure you are using the correct Ruby version as specified in `.ruby-version` (if present) or `Gemfile`.

```bash
# If using rbenv
rbenv install
rbenv local 3.1.4 # Or the desired version
# If using RVM
rvm install ruby-3.1.4 # Or the desired version
rvm use ruby-3.1.4 --default
```

Then, install the Ruby gems:

```bash
bundle install
```

### 3. Install JavaScript Dependencies

LumiForge uses Vite for its frontend assets.

```bash
yarn install
```

### 4. Database Setup

LumiForge uses PostgreSQL.

1.  **Create User and Database (if not already existing):**
    For local development, it's common to have a PostgreSQL user with the same name as your OS user and no password.
    ```bash
    sudo -u postgres psql
    # Inside psql:
    CREATE USER your_username WITH PASSWORD 'your_password'; -- Replace with your OS username and chosen password
    ALTER USER your_username WITH SUPERUSER; -- Grant superuser for local dev convenience
    \q
    ```
    Alternatively, configure `config/database.yml` to use an existing user.

2.  **Create and Migrate the Database:**
    ```bash
    rails db:create
    rails db:migrate
    ```

3.  **Seed Initial Data (Optional but Recommended):**
    This will populate your database with essential initial data (e.g., admin user, default roles, example data connectors).
    ```bash
    rails db:seed
    ```
    *Note: The `db:seed` command typically creates an initial admin user. Check `db/seeds.rb` for default credentials.*

### 5. Environment Variables

LumiForge uses Rails' encrypted credentials for sensitive information and `dotenv-rails` for other environment-specific configurations.

1.  **Open Encrypted Credentials:**
    If this is your first time setting up, you'll need the `master.key` provided by a team member. Place `master.key` in the `config/` directory.
    ```bash
    EDITOR="code --wait" rails credentials:edit
    # Or your preferred editor, e.g., EDITOR="vim" rails credentials:edit
    ```
    Add necessary production credentials as specified in the `config/credentials.yml.enc` template (e.g., API keys for external services, email server credentials).

2.  **Create `.env` file:**
    Create a `.env` file in the project root based on `.env.example`. This file holds non-sensitive, environment-specific variables like `DATABASE_HOST`, `REDIS_URL`, `RAILS_MAX_THREADS`, etc.

    ```bash
    cp .env.example .env
    ```
    Edit `.env` to match your local setup (e.g., database connection strings, Redis host).

    *Example `.env` content (adjust as needed):*
    ```
    DATABASE_HOST=localhost
    DATABASE_PORT=5432
    DATABASE_USERNAME=your_username
    DATABASE_PASSWORD=your_password
    REDIS_URL=redis://localhost:6379/1
    RAILS_ENV=development
    RAILS_MASTER_KEY=your_master_key_here # This should ideally be handled via credentials.yml.enc
    SECRET_KEY_BASE=a_long_random_string_for_development
    # Add any other development-specific settings like email defaults, etc.
    ```
    *For `SECRET_KEY_BASE`, you can generate one with `rails secret`.*

### 6. Start Services

LumiForge requires multiple processes to run concurrently for full functionality: the Rails web server, the Sidekiq background processor, and the Vite development server.

1.  **Start the Vite Development Server (for frontend assets):**
    In a new terminal window:
    ```bash
    yarn dev
    ```
    This will compile and serve your JavaScript and CSS assets.

2.  **Start the Rails Web Server:**
    In another new terminal window:
    ```bash
    rails s
    ```
    This will start the Puma web server, typically on `http://localhost:3000`.

3.  **Start the Sidekiq Background Processor:**
    In a third terminal window:
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    This will start Sidekiq, which processes all background jobs (ETL, reports, notifications). You can view the Sidekiq dashboard at `http://localhost:3000/sidekiq` (authentication might be required, usually admin access).

### 7. Accessing the Application

Once all services are running, open your web browser and navigate to:

`http://localhost:3000`

You should see the LumiForge landing page or login screen. Use the admin credentials provided by `db:seed` or create a new user to begin exploring the platform.

---

## Configuration

LumiForge's configuration is managed through a combination of standard Rails conventions, environment variables, and encrypted credentials. Understanding these locations is key to customizing and deploying the application.

### `config/application.rb`

This file is the primary configuration point for your Rails application. Here you'll find:
*   Global application settings, such as timezone, locale, and default encoding.
*   Configuration for Rails framework defaults (e.g., `config.load_defaults 7.0`).
*   Middleware stack adjustments.
*   Autoload paths for custom directories like `app/services`, `app/lib`, `app/forms`.

**Example:**
```ruby
# config/application.rb
module LumiForge
  class Application < Rails::Application
    # ...
    config.time_zone = "UTC" # Or your desired timezone
    config.eager_load_paths << Rails.root.join("app", "services")
    # ...
  end
end
```

### `config/database.yml`

This YAML file specifies the database connection parameters for different environments (development, test, production). It's configured to read credentials from environment variables, which is a best practice for security and flexibility.

**Key sections:**
*   `default`: Common settings for all environments.
*   `development`: Settings specific to your local development environment.
*   `test`: Settings for your testing environment.
*   `production`: Settings for your deployed production environment.

**Example:**
```yaml
# config/database.yml
default: &default
  adapter: postgresql
  encoding: unicode
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  host: <%= ENV.fetch("DATABASE_HOST") { "localhost" } %>
  port: <%= ENV.fetch("DATABASE_PORT") { 5432 } %>
  username: <%= ENV.fetch("DATABASE_USERNAME") { "your_username" } %>
  password: <%= ENV.fetch("DATABASE_PASSWORD") { "your_password" } %>

development:
  <<: *default
  database: lumi_forge_development

test:
  <<: *default
  database: lumi_forge_test

production:
  <<: *default
  database: lumi_forge_production
  # For production, we typically expect environment variables to be fully set
  # host: <%= ENV["PROD_DATABASE_HOST"] %>
  # username: <%= ENV["PROD_DATABASE_USERNAME"] %>
  # password: <%= ENV["PROD_DATABASE_PASSWORD"] %>
```
*Always use environment variables for production credentials, never hardcode them.*

### `config/credentials.yml.enc`

This file is crucial for storing sensitive production credentials and secrets securely. It's encrypted with a `master.key` (which should be stored separately and securely).

To view or edit:
```bash
EDITOR="code --wait" rails credentials:edit
```
This will decrypt the file into your editor, allowing you to add or modify key-value pairs. Once you save and close the editor, Rails encrypts it back.

**Typical content:**
*   `secret_key_base`: Rails' session secret.
*   `aws`: AWS access keys, secret keys, region for S3, etc.
*   `stripe`: API keys for payment processing.
*   `sendgrid`/`mailgun`: Email service provider credentials.
*   `api_keys`: Keys for any third-party APIs LumiForge integrates with.
*   `sso`: Configuration for OAuth or SAML providers.

**Accessing credentials in code:**
```ruby
Rails.application.credentials.aws[:access_key_id]
Rails.application.credentials.dig(:sendgrid, :api_key)
```

### `config/initializers`

This directory contains Ruby files that are loaded during application startup. They are ideal for:
*   Configuring gems (e.g., `config/initializers/sidekiq.rb`).
*   Setting up application-specific constants or global variables.
*   Registering custom middleware.
*   Loading environment-specific settings for third-party services.

**Example `config/initializers/sidekiq.rb`:**
```ruby
Sidekiq.configure_server do |config|
  config.redis = { url: ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } }
end

Sidekiq.configure_client do |config|
  config.redis = { url: ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } }
end
```

### `config/environments`

Contains environment-specific configuration files (`development.rb`, `test.rb`, `production.rb`). These files override or extend the settings in `config/application.rb` for a particular environment.

**Example `config/environments/production.rb`:**
```ruby
# config/environments/production.rb
Rails.application.configure do
  # ...
  config.cache_store = :redis_cache_store, { url: ENV.fetch("REDIS_URL") { "redis://localhost:6379/0" }, compress: true, pool: { size: 5, timeout: 5 } }
  config.action_controller.perform_caching = true
  # ...
  config.force_ssl = true
  # ...
end
```

By understanding and judiciously using these configuration points, you can ensure LumiForge is securely, efficiently, and correctly set up for any environment.

---

## Usage

Once LumiForge is installed and running, here's a general guide on how to interact with its core features.

### Admin User First Login

Upon successful `rails db:seed` execution, an initial administrator account is typically created.
*   **Default Email:** `admin@lumiforge.com` (or as specified in `db/seeds.rb`)
*   **Default Password:** `password` (or as specified in `db/seeds.rb`)

1.  Navigate to `http://localhost:3000`.
2.  Log in using the default admin credentials.
3.  **Immediately change the default password** for security reasons via the 'Profile Settings' or 'User Management' section.

### Creating Data Connectors

This is the first step to bringing your data into LumiForge.

1.  **Navigate to Data Sources:** From the main dashboard, locate the "Data Sources" or "Connectors" section in the navigation menu.
2.  **Add New Connector:** Click on "New Data Source" or a similar button.
3.  **Choose Source Type:** Select the type of data source you want to connect to (e.g., PostgreSQL, MySQL, CSV File, REST API, AWS S3).
4.  **Enter Connection Details:** Provide the necessary credentials and connection parameters (host, port, username, password, database name, API endpoint, bucket name, etc.). For sensitive credentials, ensure they are handled securely by LumiForge (e.g., encrypted at rest).
5.  **Test Connection:** Use the "Test Connection" button to verify that LumiForge can successfully establish a link to your source.
6.  **Save Connector:** Once the connection is verified, save the connector configuration. LumiForge will then perform initial schema introspection to understand the available tables/endpoints.

### Building Transformation Workflows

After connecting your data sources, you'll want to harmonize and transform your data.

1.  **Navigate to ETL Workflows:** Go to the "ETL Workflows" or "Data Pipelines" section.
2.  **Create New Workflow:** Click "New Workflow".
3.  **Define Source & Target:** Select your input data source(s) (from the connectors you created) and define where the transformed data should be stored (typically LumiForge's internal harmonized data store).
4.  **Drag-and-Drop Transformations:** Use the visual workflow editor to drag transformation components onto the canvas:
    *   **Extract:** Select tables or API endpoints from your source.
    *   **Transform:** Apply various operations:
        *   **Filter:** Exclude rows based on conditions.
        *   **Project:** Select specific columns.
        *   **Aggregate:** Group data (SUM, AVG, COUNT, etc.).
        *   **Join:** Combine data from multiple sources.
        *   **Cleanse:** Handle missing values, deduplicate.
        *   **Map:** Rename columns, change data types.
        *   **Custom Script:** For complex, custom logic.
    *   **Load:** Define how the processed data should be written to the target (e.g., append, overwrite, upsert).
5.  **Schedule or Trigger:** Configure when and how the workflow should run (e.g., hourly, daily, on-demand).
6.  **Validate & Publish:** Run a test execution to preview results, then publish the workflow to activate it. Monitor its execution status and logs.

### Designing Dashboards & Reports

This is where your harmonized data comes to life.

1.  **Navigate to Dashboards/Reports:** Access the "Dashboards" or "Reports" section.
2.  **Create New Dashboard/Report:**
    *   **Dashboards:** Choose a blank canvas or a template. Drag and drop visualization widgets (charts, tables, KPIs) onto the dashboard.
        *   For each widget, select the harmonized data source, define the metrics and dimensions, and configure chart types and styling.
        *   Add interactive filters and drill-down options.
    *   **Reports:** Define the report's scope (data fields, filters), layout, and any specific formatting (e.g., conditional highlighting).
3.  **Save & Share:** Save your dashboard or report. You can then share it with other users or assign it to specific user groups.
4.  **Schedule Reports:** For reports, configure automatic generation and email delivery to recipients.
5.  **Interact:** Explore interactive dashboards by applying filters, clicking on data points, and drilling down to gain deeper insights.

### Managing Users & Roles

Administrators can control who has access to what data and functionalities.

1.  **Navigate to User Management:** Access the "Admin" or "User Management" section.
2.  **Create/Edit Users:** Add new users, edit existing user profiles, and reset passwords.
3.  **Manage Roles:** Define custom roles with specific permissions (e.g., "Data Analyst" can create workflows, "Viewer" can only see dashboards).
4.  **Assign Roles:** Assign roles to individual users or groups.
5.  **Granular Permissions:** Configure permissions for specific dashboards, reports, or even data fields within the ETL section, ensuring data governance and security.

By following these steps, you can harness the full power of LumiForge to transform your organization into a truly data-driven entity.

---

## Running Tests

LumiForge is committed to maintaining a high standard of code quality and reliability through comprehensive automated testing. We use a mix of RSpec for backend, Capybara for system integration, and Jest/React Testing Library for frontend components.

Before running tests, ensure you have completed the [Installation Guide](#installation-guide) and that your test database is set up.

### 1. Prepare Test Database

It's crucial to have a clean and up-to-date test database.

```bash
rails db:drop RAILS_ENV=test # Only if you want to completely reset
rails db:create RAILS_ENV=test
rails db:migrate RAILS_ENV=test
rails db:seed RAILS_ENV=test # If your seeds file includes data necessary for tests
```
*Note: `rails db:schema:load RAILS_ENV=test` is often faster if you don't have complex migrations needed in the test environment.*

### 2. Unit and Integration Tests (RSpec)

These tests cover individual models, controllers, services, and their interactions, ensuring the backend logic is sound.

To run all RSpec tests:
```bash
bundle exec rspec
```

To run tests in a specific file:
```bash
bundle exec rspec spec/models/data_connector_spec.rb
```

To run tests in a specific directory:
```bash
bundle exec rspec spec/services/
```

To run a single test by line number:
```bash
bundle exec rspec spec/controllers/dashboard_controller_spec.rb:42
```

### 3. Feature (System) Tests (Capybara with RSpec)

System tests simulate user interactions in a real browser (or headless browser), verifying end-to-end user flows and ensuring the entire application works as expected from a user's perspective. These tests typically use `Chromium` or `Firefox` via `selenium-webdriver` or `webdrivers`.

**Headless Mode (Default):**
Most CI/CD environments and local development prefer headless browser execution for speed and resource efficiency. Ensure `chromedriver` (or geckodriver for Firefox) is installed and in your system's PATH.

To run all feature tests:
```bash
bundle exec rspec spec/system/
```

To run a specific feature test file:
```bash
bundle exec rspec spec/system/admin_dashboard_management_spec.rb
```

**Headful Mode (Visual Debugging):**
If you need to visually debug a failing system test, you can configure it to run in headful mode (i.e., open a browser window). This is typically done by uncommenting or modifying a line in `spec/rails_helper.rb` or within the test file itself to use `driven_by :selenium_chrome` instead of `driven_by :selenium_chrome_headless`.

*Example modification in `spec/rails_helper.rb` (for debugging):*
```ruby
# Uncomment this line and comment the headless version to see the browser
# Capybara.javascript_driver = :selenium_chrome
# Capybara.default_driver = :selenium_chrome
```

### 4. Frontend Tests (Jest / React Testing Library)

For the React components used in highly interactive parts of LumiForge (e.g., dashboard builder, complex charts), we use Jest for unit and integration testing.

To run all frontend tests:
```bash
yarn test
```

To run tests in watch mode (re-runs on file changes):
```bash
yarn test --watch
```

To run tests for a specific file:
```bash
yarn test src/components/DashboardBuilder/DashboardBuilder.test.jsx
```

### 5. Code Linting & Style Checks (RuboCop)

Maintain code consistency and catch potential issues early.

To run RuboCop:
```bash
bundle exec rubocop
```

To automatically fix some offenses:
```bash
bundle exec rubocop -A
```

**Continuous Integration:**
All tests (RSpec, Capybara, Jest, and RuboCop) are integrated into our Continuous Integration (CI) pipeline, ensuring that every code commit and pull request undergoes automated testing before it can be merged into the main branch. This approach helps maintain a stable and high-quality codebase.

---

## Deployment

LumiForge is designed for robust and scalable deployment, primarily targeting cloud environments with containerization. This section provides a high-level overview of the deployment strategy; specific configurations will vary based on your chosen infrastructure.

### Environment Specifics

LumiForge utilizes environment variables and Rails' environment-specific configuration files (`config/environments/*.rb`) to tailor its behavior for different deployment targets (staging, production).

Key considerations for production deployment:
*   **Database:** Utilize a managed PostgreSQL service (e.g., AWS RDS, Azure Database for PostgreSQL, Google Cloud SQL) for high availability, backups, and scaling.
*   **Redis:** Employ a managed Redis service (e.g., AWS ElastiCache, Azure Cache for Redis, Google Cloud Memorystore) for high availability and performance.
*   **Asset Precompilation:**
    ```bash
    RAILS_ENV=production bundle exec rails assets:precompile
    ```
    This task compiles all JavaScript and CSS assets for production, including fingerprinted filenames for caching. Assets are typically served by a CDN or a web server like NGINX.
*   **Secret Management:**
    Ensure `config/master.key` is securely provided to the production environment and `RAILS_MASTER_KEY` environment variable is set. Never commit `master.key` to your repository. Use a secrets management service (e.g., AWS Secrets Manager, HashiCorp Vault) for production credentials.
*   **Logging:** Configure Rails' logger to send logs to a centralized logging system (e.g., CloudWatch, Stackdriver, ELK stack) for monitoring and debugging.
*   **Monitoring:** Set up application performance monitoring (APM) tools (e.g., New Relic, Datadog) to track application health, performance, and errors.
*   **Web Server:** Use a production-ready web server like Puma. For highly available setups, deploy multiple Puma instances behind a load balancer.
*   **Background Jobs:** Ensure Sidekiq processes are running as dedicated services, monitored and restarted automatically in case of failures. Deploy multiple Sidekiq instances for concurrency and fault tolerance.
*   **Action Cable:** For real-time features, ensure Action Cable is correctly configured to use Redis in production, and its connections are properly managed.
*   **Environment Variables:** All sensitive information and environment-specific settings (database URLs, Redis URLs, API keys) must be passed as environment variables, not hardcoded.

### Continuous Integration/Continuous Deployment (CI/CD)

A robust CI/CD pipeline is essential for deploying LumiForge reliably and frequently.

**Typical CI/CD Workflow:**

1.  **Code Commit:** Developers commit code to a version control system (e.g., GitHub, GitLab, Bitbucket).
2.  **CI Trigger:** A CI service (e.g., GitHub Actions, GitLab CI, CircleCI, Jenkins) is triggered by the commit or a new Pull Request.
3.  **Build & Test (CI Phase):**
    *   **Install Dependencies:** Ruby gems, Node.js packages.
    *   **Linting:** Run RuboCop.
    *   **Unit & Integration Tests:** Run RSpec tests.
    *   **Frontend Tests:** Run Jest tests.
    *   **System Tests:** Run Capybara tests (headless).
    *   **Database Migrations Check:** Verify migrations are compatible.
    *   If any tests fail, the build fails, and developers are notified.
4.  **Docker Image Build:** If CI passes, a Docker image of the application is built (e.g., `lumi_forge:latest` or `lumi_forge:git-sha`).
5.  **Image Push:** The Docker image is pushed to a container registry (e.g., Docker Hub, AWS ECR, Google Container Registry).
6.  **CD Trigger (Deployment Phase - e.g., on merge to `main` branch):**
    *   **Staging Deployment:** The new Docker image is deployed to a staging environment for further testing and validation.
    *   **Automated E2E Tests:** More extensive end-to-end tests might run on staging.
    *   **Manual QA/User Acceptance Testing (UAT):** Stakeholders can perform manual checks on staging.
7.  **Production Deployment:** Upon successful validation in staging (manual or automated), the application is deployed to production. This often involves:
    *   **Rolling Updates:** Deploying new containers gradually to minimize downtime.
    *   **Database Migrations:** Running `rails db:migrate` in a controlled manner (often pre-deployment or as a separate step).
    *   **Cache Warming:** Warming up caches if necessary.
    *   **Health Checks:** Verifying the new deployment is healthy.
    *   **Rollback Strategy:** A mechanism to quickly revert to a previous stable version in case of unforeseen issues.

By adopting a comprehensive CI/CD pipeline, LumiForge ensures continuous delivery of high-quality software, reduced deployment risks, and faster time-to-market for new features.

---

## API Documentation

LumiForge provides a robust, secure, and well-documented RESTful API for seamless integration with external systems, custom applications, and automated workflows. The API allows programmatic access to key functionalities, enabling organizations to extend LumiForge's capabilities and embed its data intelligence into their broader ecosystem.

**Key API Capabilities:**

*   **Data Ingestion:** Programmatically push data from external systems into LumiForge, triggering automated ETL pipelines.
*   **Data Retrieval:** Query and retrieve harmonized data, aggregated metrics, and generated reports.
*   **Workflow Management:** Trigger ETL workflows, check their status, and retrieve execution logs.
*   **User & Role Management:** (Admin scope only) Integrate with existing user directories for synchronization.
*   **Dashboard & Report Embedding:** Programmatically fetch dashboard data or embed reports into other applications.

**Authentication:**

The LumiForge API uses **API Key authentication**. Each API client is issued a unique API key, which must be included in the `Authorization` header of every request:

`Authorization: Bearer YOUR_API_KEY`

API keys are managed via the LumiForge admin interface, allowing for creation, revocation, and assignment of specific permissions to each key.

**Accessing the Documentation:**

The full API documentation, including detailed endpoints, request/response examples, data models, and error codes, is available at:

`http://localhost:3000/api-docs` (for local development)

In a deployed production environment, the documentation will typically be hosted at a dedicated URL such as:

`https://api.lumiforge.com/docs` or `https://your-domain.com/api-docs`

This documentation is typically generated using tools like **Swagger UI / OpenAPI**, providing an interactive interface to explore endpoints and test API calls directly within your browser.

**Development Tools:**

*   **Rswag:** (RSpec + Swagger) is used to auto-generate the OpenAPI/Swagger documentation directly from our RSpec controller tests, ensuring that the documentation is always up-to-date with the actual API implementation.
*   **OpenAPI Specification:** The API adheres to the OpenAPI Specification, making it easy to generate client SDKs in various programming languages.

We encourage developers building integrations to thoroughly review the API documentation and leverage the interactive explorer to understand and utilize LumiForge's programmatic interface effectively.

---

## Roadmap

LumiForge is a continually evolving platform. Our roadmap reflects our commitment to innovation, enhancing user experience, expanding capabilities, and addressing the evolving needs of vertical industries. This section outlines our strategic priorities for future development.

### Short-Term Goals (Next 3-6 Months)

1.  **Enhanced Data Connector Library:**
    *   Add native connectors for popular CRM (Salesforce, HubSpot) and ERP (SAP, Oracle EBS) systems.
    *   Improve Google Analytics and Facebook Ads integration with more granular reporting options.
    *   Introduce a generic webhook receiver for event-driven data ingestion.
2.  **Advanced Transformation Functions:**
    *   Implement more sophisticated string manipulation, date/time functions, and statistical functions within the visual ETL editor.
    *   Introduce data profiling tools to help users understand data quality during workflow creation.
3.  **User Experience Refinements:**
    *   Iterate on dashboard builder UI/UX based on early user feedback for improved discoverability and ease of use.
    *   Dark mode theme for dashboards and reports.
4.  **Performance Optimizations:**
    *   Further optimize database queries for complex aggregations.
    *   Implement advanced caching strategies for frequently accessed reports and dashboard widgets.
5.  **Audit Trail Expansion:**
    *   Add more detailed tracking of data access and export activities for compliance purposes.

### Mid-Term Goals (Next 6-12 Months)

1.  **AI/ML Integration for Anomaly Detection & Forecasting:**
    *   Integrate machine learning models to automatically detect anomalies in data trends and generate predictive forecasts.
    *   Provide simple configuration options for users to apply these models to their datasets.
2.  **Custom Data Models:**
    *   Allow users to define custom logical data models on top of harmonized data, enabling more intuitive querying and reporting.
3.  **Real-time Data Streaming:**
    *   Support for streaming data sources (e.g., Kafka, Kinesis) for truly real-time insights in certain dashboard components.
4.  **Advanced Collaboration Features:**
    *   Dashboard and report commenting, versioning, and approval workflows.
    *   Improved sharing capabilities with external stakeholders via secure, time-limited links.
5.  **Multi-Tenancy Support:**
    *   Architectural enhancements to fully support multi-tenant deployments, allowing multiple independent organizations to use the same LumiForge instance securely.
6.  **Geo-Spatial Data Visualization:**
    *   Integration of advanced mapping libraries for visualizing geo-spatial data, particularly relevant for logistics, retail, and public sector industries.

### Long-Term Vision (12+ Months)

1.  **Embedded Analytics Framework:**
    *   Develop a JavaScript SDK and API for embedding LumiForge dashboards and reports seamlessly into third-party applications.
2.  **Extensible Plugin Architecture:**
    *   Allow partners and advanced users to develop and integrate custom data connectors, transformation steps, and visualization widgets as plugins.
3.  **Natural Language Querying (NLQ):**
    *   Implement an NLQ interface, allowing users to ask questions about their data in plain English and receive instant visualizations or answers.
4.  **Data Governance & Quality Management Module:**
    *   Dedicated features for data stewardship, data quality rules enforcement, and data cataloging.
5.  **Enhanced Security & Compliance Certifications:**
    *   Pursue industry-specific certifications (e.g., ISO 27001, SOC 2 Type II, HIPAA compliance for healthcare sector clients) to meet the most stringent regulatory requirements.
6.  **Serverless ETL Options:**
    *   Explore integrating serverless computing (e.g., AWS Lambda, Azure Functions) for highly scalable and cost-effective ETL execution.

This roadmap is dynamic and will be refined based on technological advancements, market feedback, and the evolving needs of our user base. We encourage community input and collaboration to help shape the future of LumiForge.

---

## Contributing

We welcome and encourage contributions from the community to make LumiForge even better! Whether it's reporting a bug, suggesting a new feature, or submitting code, your efforts are highly appreciated.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `lumi_forge` repository on GitHub.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-username/lumi_forge.git
    cd lumi_forge
    ```
3.  **Create a New Branch:** Always create a new branch for your work. Use a descriptive name (e.g., `feature/add-new-connector`, `bugfix/fix-etl-error`).
    ```bash
    git checkout -b feature/your-feature-name
    ```
4.  **Make Your Changes:** Implement your feature, fix the bug, or improve the documentation.
5.  **Write Tests:** Ensure your changes are covered by appropriate tests (RSpec, Capybara, Jest). New features require new tests; bug fixes require regression tests.
6.  **Run Tests:** Before committing, run all tests to ensure nothing has broken.
    ```bash
    bundle exec rspec
    yarn test
    ```
7.  **Lint Your Code:** Ensure your code adheres to our style guidelines.
    ```bash
    bundle exec rubocop -A
    ```
8.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. Follow conventional commit messages (e.g., `feat: add user management`, `fix: correct chart rendering bug`).
    ```bash
    git commit -m "feat: Add new PostgreSQL data connector"
    ```
9.  **Push to Your Fork:** Push your branch to your forked repository.
    ```bash
    git push origin feature/your-feature-name
    ```
10. **Create a Pull Request:** Go to the original LumiForge repository on GitHub and open a new Pull Request. Provide a detailed description of your changes, reference any issues, and mention any collaborators.

### Bug Reports

If you find a bug, please open an issue on our GitHub repository. When reporting a bug, please include:
*   A clear and concise description of the bug.
*   Steps to reproduce the behavior.
*   Expected behavior.
*   Screenshots or animated GIFs if applicable.
*   Your environment details (OS, browser, LumiForge version, Ruby/Node versions).
*   Any relevant error messages from the console or logs.

### Feature Requests

Have an idea for a new feature or an improvement? We'd love to hear it! Open an issue on GitHub and:
*   Clearly describe the feature you'd like to see.
*   Explain why it would be beneficial to LumiForge and its users.
*   Provide any mockups or examples if possible.

### Pull Request Guidelines

*   **One Feature/Fix per PR:** Keep your pull requests focused on a single feature or bug fix.
*   **Rebase, Don't Merge:** Before submitting your PR, rebase your branch on the latest `main` branch to ensure a clean history.
    ```bash
    git fetch origin
    git rebase origin/main
    git push -f origin feature/your-feature-name # Use -f only if you are sure
    ```
*   **Documentation:** Update any relevant documentation (README, API docs, inline comments) for your changes.
*   **Review Process:** Your PR will be reviewed by maintainers. Be responsive to feedback and ready to make adjustments.

### Code of Conduct

To foster an open and welcoming environment, we have adopted a Code of Conduct. Please read and adhere to it in all your interactions with the LumiForge project and community.
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (Hypothetical link)

By contributing to LumiForge, you agree to abide by these guidelines and help us maintain a positive and productive community. Thank you for your support!

---

## Support

If you encounter any issues, have questions, or need assistance with LumiForge, please utilize the following support channels. We are committed to providing timely and helpful assistance to our users and contributors.

**1. GitHub Issues:**
For bug reports, technical issues, or feature requests, please use our GitHub Issues page. This is the primary channel for tracking problems and improvements.
*   **Report a Bug:** [https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=%5BBUG%5D](https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=%5BBUG%5D)
*   **Request a Feature:** [https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=enhancement&projects=&template=feature_request.md&title=%5BFEAT%5D](https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=enhancement&projects=&template=feature_request.md&title=%5BFEAT%5D)
*   **Ask a Question:** [https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=question&projects=&template=question.md&title=%5BQUESTION%5D](https://github.com/your-organization/lumi_forge/issues/new?assignees=&labels=question&projects=&template=question.md&title=%5BQUESTION%5D)

When submitting an issue, please provide as much detail as possible, including steps to reproduce, expected behavior, screenshots, and your environment setup.

**2. Community Forum (Planned):**
We are planning to establish a dedicated community forum for discussions, sharing best practices, and collaborative problem-solving. Stay tuned for updates on its launch!

**3. Email Support (For Enterprise Users/Partners):**
For enterprise clients and official partners with service level agreements (SLAs), dedicated email support is available. Please refer to your contract for specific contact details.
*   **General Inquiries:** `support@lumiforge.com` (Hypothetical)

**4. Documentation:**
Before reaching out, please consult our comprehensive documentation (including this README, API docs, and planned user guides). Many common questions are addressed there.
*   **API Documentation:** [http://localhost:3000/api-docs](#api-documentation)
*   **User Guides (Upcoming):** Will be linked here once available.

**5. Slack/Discord Channel (For Contributors - Planned):**
For direct communication and real-time discussions among contributors and maintainers, we intend to set up a dedicated chat channel. This will be an excellent place for quick questions about development, architecture, or contributing.

We appreciate your patience and cooperation in using the appropriate support channels. This helps us streamline our support efforts and provide the most effective assistance to everyone.

---

## Team / Authors

LumiForge is the result of dedicated effort and collaboration from a passionate team of engineers, designers, and data enthusiasts. We are committed to building a world-class data intelligence platform.

**Core Development Team:**

*   **[Your Name/Team Lead Name]**: Project Lead, Lead Backend Engineer
    *   [GitHub Profile](https://github.com/your-github-profile) | [LinkedIn Profile](https://www.linkedin.com/in/your-linkedin/)
*   **[Developer Name 1]**: Senior Backend Engineer, ETL Workflow Specialist
    *   [GitHub Profile](https://github.com/developer1-github) | [LinkedIn Profile](https://www.linkedin.com/in/developer1-linkedin/)
*   **[Developer Name 2]**: Senior Frontend Engineer, UI/UX Lead
    *   [GitHub Profile](https://github.com/developer2-github) | [LinkedIn Profile](https://www.linkedin.com/in/developer2-linkedin/)
*   **[Developer Name 3]**: Database Architect, Performance Optimization
    *   [GitHub Profile](https://github.com/developer3-github) | [LinkedIn Profile](https://www.linkedin.com/in/developer3-linkedin/)
*   **[Developer Name 4]**: QA & Test Automation Engineer
    *   [GitHub Profile](https://github.com/developer4-github) | [LinkedIn Profile](https://www.linkedin.com/in/developer4-linkedin/)

**Design & Product Management:**

*   **[Designer Name]**: Product Designer, User Experience Architect
    *   [Portfolio/LinkedIn](https://www.linkedin.com/in/designer-linkedin/)
*   **[Product Manager Name]**: Product Manager, Strategic Vision
    *   [LinkedIn Profile](https://www.linkedin.com/in/pm-linkedin/)

**Contributors:**

A special thank you to all community members who have contributed code, reported bugs, or provided valuable feedback. Your contributions are vital to the growth and improvement of LumiForge!
*   [@Contributor1](https://github.com/Contributor1)
*   [@Contributor2](https://github.com/Contributor2)
*   [@Contributor3](https://github.com/Contributor3)
*   *(Add more contributors here as they join)*

If you're interested in joining our team or contributing, please see the [Contributing](#contributing) section.

---

## License

LumiForge - UDHVRIV is released under the **MIT License**.

The MIT License is a permissive free software license, meaning that it comes with very few restrictions. It allows reuse for proprietary software provided that all copies of the software include the MIT License terms and a copyright notice.

You are free to:
*   Use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software.
*   Permit persons to whom the Software is furnished to do so.

Under the following conditions:
*   The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

**THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.**

For the full text of the license, please see the [LICENSE](LICENSE.md) file in the project root. (Hypothetical link to a LICENSE.md file)

---

## Acknowledgments

LumiForge would not be possible without the incredible work of countless individuals and organizations. We extend our deepest gratitude to:

*   **Ruby on Rails Core Team & Community:** For creating and maintaining such an amazing framework and ecosystem that makes building ambitious web applications a joy.
*   **PostgreSQL Development Team:** For providing a world-class, open-source relational database that forms the backbone of LumiForge's data storage.
*   **Redis Development Team:** For their lightning-fast in-memory data store, essential for caching and background job processing.
*   **Sidekiq Creators:** For a robust and performant background processing solution for Ruby.
*   **React & Vite Communities:** For their innovative tools that empower rich, interactive user interfaces.
*   **Tailwind CSS Creators:** For revolutionizing how we approach styling web applications with utility-first principles.
*   **D3.js, Chart.js, ECharts Developers:** For providing powerful and flexible JavaScript libraries that enable stunning data visualizations.
*   **All Gem & NPM Package Maintainers:** The Ruby and JavaScript ecosystems are incredibly rich due to the countless open-source libraries and tools. Thank you to everyone who contributes to these projects.
*   **Open-Source Community:** For fostering a spirit of collaboration and shared knowledge that accelerates innovation for everyone.
*   **Our Early Testers & Feedback Providers:** Your insights and patience have been invaluable in shaping LumiForge into a more robust and user-friendly platform.

Thank you for being a part of this journey!