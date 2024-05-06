# Getting Started with Chaturbate-AppV2-DevKit

Welcome to the Chaturbate-AppV2-DevKit! This guide will walk you through the initial setup and basic usage of the development kit, ensuring you're ready to start developing applications for the Chaturbate App v2 platform.

## Prerequisites
Before you begin, ensure you have the following installed on your system:
- Node.js
- npm (typically comes with Node.js)
- Git

## Step 1: Clone the Repository
Start by cloning the DevKit repository to your local machine. Open a terminal and run the following command:
```bash
git clone https://github.com/recursivedesire/Chaturbate-AppV2-DevKit.git
cd Chaturbate-AppV2-DevKit
```

## Step 2: Install Dependencies
Navigate into the project directory and install the required dependencies:
```bash
npm install
```
This command installs all necessary npm packages as defined in `package.json`.

## Step 3: Explore the Library Modules
Familiarize yourself with the new libraries added in the `src/libs` directory, including:
- **Data Processing**
- **StorageKV**
- **Template Engine**
- **Command System**

Each library is designed to enhance your development experience by providing robust tools and features.

## Step 4: Understand the Macro Plugin
Explore the `macro-plugin` functionality which allows you to execute code at compile-time, similar to macros in C++. This powerful feature can optimize your code by performing computations during compilation instead of runtime. Learn more about how to define and use macros in your projects by visiting [Macros Plugin Documentation](./plugins/Macros.md).

## Step 5: Start Developing
Now that your environment is set up, you can start developing your applications. Utilize the extensive API and libraries provided by the DevKit to create innovative and powerful applications.

## Step 6: Compile Your Application
Compile your TypeScript code to JavaScript, which is suitable for deployment:
```bash
npm run build
```
This process includes macro evaluation and ensures your final JavaScript files in the `dist` directory are optimized for deployment.
