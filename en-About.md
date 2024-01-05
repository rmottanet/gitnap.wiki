GitNap is a Bash-based automation toolkit developed to streamline and automate interactions with multiple Git hosting platforms. By interfacing directly with the official APIs of major version control services—including GitHub, GitLab, and Bitbucket—GitNap provides a unified, intuitive command-line interface for executing a wide range of repository management and operational tasks efficiently.

Its architecture adheres to the Unix philosophy: "Do one thing and do it well," relying on small, composable scripts that encapsulate discrete responsibilities. This design promotes modularity, maintainability, and reusability, enabling users to chain commands seamlessly and adapt the toolkit to fit complex, multi-step Git workflows without sacrificing clarity or control.

## How does it work?

GitNap uses the **jq** and **curl** tools to communicate with the versioning platforms' APIs. The **jq** is responsible for processing the JSON responses, extracting the relevant information and formatting the results. The **curl** is used to make HTTP requests, allowing creation, editing, deletion and other operations on the repositories.

## Why Use GitNap?

* **Automation:** Eliminate repetitive tasks and save time.
* **Efficiency:** Perform several operations in a few commands.
* **Consistency:** Ensure your actions are standardized across different repositories.
* **Flexibility:** Adapt GitNap to your specific needs through its configuration.
* **Openness:** GitNap's source code is publicly available, allowing for customization and community contributions.

## Key Benefits

* **Quick creation of new repositories:** Set the parameters and GitNap takes care of the rest.
* **Simplified management of existing repositories:** Edit names, descriptions, add collaborators and much more.
* **Integration with other tools:** GitNap can be easily integrated into your existing workflows.
