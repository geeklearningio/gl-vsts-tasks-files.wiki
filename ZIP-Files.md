![Icon](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Tasks/Zip/icon.png)

This task zips files and is supported both on Windows and xplat agents.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Extension/Screenshots/Add-Task-Zip.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-Zip](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Extension/Screenshots/Configure-Zip.png)

### General

* **Copy Root** - Root folder to apply copy patterns to.  Empty is the root of the repo.  Use variables if build steps building outside the repo. Example: $(agent.builddirectory)
* **Contents** - File or folder paths to include as part of the artifact. Supports multiple lines or minimatch patterns. [More Information](http://go.microsoft.com/fwlink/?LinkID=613725)
* **Zip Name** - The name of the artifact to create.
* **Path** - The path where to create the zip file
