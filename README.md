# Backend-notes-
all about the backend files 
What is NPM?

Originally stood for Node Package Manager, it's now a repository for various packages used in different technologies like React and Angular. [01:02]

It differentiates between modules (core with Node.js) and packages (downloaded from NPM). [03:09]

Installation and Management

Use npm install <package-name> to install. [05:43]

Use npm uninstall <package-name> to uninstall. [07:11]

To install a specific version, use the @ syntax, for example, npm install accessibility@3.0.9. [09:26]

node_modules and Dependencies

The node_modules folder contains all installed packages and their dependencies. [10:41]

Dependencies are packages needed for the application to run in a production environment. [13:36]

DevDependencies are packages only required for development (e.g., testing tools). Install them with the --save-dev flag, like npm install nodemon --save-dev. [15:10]

NPM Scripts

Scripts are custom commands defined in the package.json file. [16:10]

Special scripts like start and test don't require the run keyword. [17:53]

Custom scripts are run using npm run <script-name>. [19:45]

Scripts can be used for tasks such as running multiple servers simultaneously. [23:43]

