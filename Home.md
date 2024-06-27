# Home


## Welcome to the Admin tool Wiki

This wiki provides all the information you need to understand, set up project. Below are the main sections of the wiki:

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Usage](#usage)

---

## Introduction

The Jetpack Compose project is designed to allow users to manipulate event data in MongoDB through a GUI app. It allows users to edit and delete the existing data, scrape data from the official websites of 1. divisions for football and handball, as well as generate new data and insert it into the database. This wiki will guide you through the setup process and best practices for contributing to the project.

---

## Getting Started

### Prerequisites

- IntelliJ desktop application
- [JDK 21](https://www.oracle.com/java/technologies/downloads/#java21)
- Kotlin 1.9.20 or newer
- [SportsWebApi](https://github.com/StackUnderflowProject/API)

### OkHttp
OkHttp is a modern and efficient HTTP client for Android and Java applications. It simplifies making network requests and managing responses, providing features like synchronous and asynchronous calls, connection pooling, caching, and interceptors for logging and modifying requests.

Resources
[OkHttp Documentation](https://github.com/square/okhttp)
### Jetpack Compose

Jetpack Compose is Android's modern toolkit for building native UIs. It uses a declarative approach, enabling developers to create UI components with less code and more intuitive Kotlin APIs. Compose offers real-time previews and supports advanced UI features like animations and state management.

Resources
[Jetpack Compose Documentation](https://developer.android.com/jetpack/compose/documentation)

### Installation

1. **Clone the Repository:**
    ```bash
    git clone https://github.com/StackUnderflowProject/ComposeVmesnik.git
    cd ComposeVmesnik
    ```

2. **Open the Project in IntelliJ:**
   - Launch IntelliJ desktop app.
   - Click on `File-Open`.
   - Navigate to the cloned repository and open it.

3. **Build the Project:**
   - Click on `Build` to build the project.

4. **Run the API:**
   - Make sure to run the API in order for the app to work as intended.
   - Instructions for setting up the API web service are here [SportsWebApi](https://github.com/StackUnderflowProject/API).

5. **Run the Project:**
   - Click on the `Run` button or press `Shift + F10` to run the application.

---

## Usage

After user logs in via his username and password he can do the following tasks:
- manipulating data in the MongoDB
- scrape data from official websites of Slovenian 1.division for football and handball, after which he can edit data before inserting it into the database
- generate data within defined parameters

Here  is a short video shoving usage of the tool:

[Video](https://github.com/StackUnderflowProject/ComposeVmesnik/assets/135854030/d68be447-a045-4da7-9d9d-846908a66fa5)


