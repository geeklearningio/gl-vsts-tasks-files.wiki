![Icon](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Tasks/CopyExt/icon.png)

This task is very similar to native copy task. It uses micromatch to perform exclusions in a gulp like style.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Extension/Screenshots/Add-Task-CopyExt.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-CopyExt](https://github.com/geeklearningio/gl-vsts-tasks-files/blob/master/Extension/Screenshots/Configure-CopyExt.png)

### General

* **Source Folder** - The source folder that the copy pattern(s) will be run from.  Empty is the root of the repo.  Use [variables](http://go.microsoft.com/fwlink/?LinkID=550988) if files are not in the repo. Example: $(agent.builddirectory)
* **Contents** - File paths to include as part of the copy. Supports multiple lines of minimatch patterns. [More Information](http://go.microsoft.com/fwlink/?LinkID=708389)
* **Target Folder** - Target folder files will copy to. Use [variables](http://go.microsoft.com/fwlink/?LinkID=550988). Example: $(build.artifactstagingdirectory)
* **Clean Target Folder** - Delete all existing files in target folder before copy
* **Overwrite** - Replace existing file in target folder