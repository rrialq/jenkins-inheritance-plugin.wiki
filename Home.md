This fork adds the support for the CloudBees folder plugin.

**What is working**:
* Job templates in any folder.
* Inheritable parameters working.
* The view section: **Jobs that contribute settings to this job**.

**What inheritance menus work**:
* Configure versions.
* Show Diff between versions.
* Build with specific versions.
* Show Parameter derivation.
* Show References.
* Show advanced options.
* View full build flow.

**What is not working**:
* Renaming templates also should renaming the reference in projects that use them, but when you shutdown Jenkins, the reference keeps the old name.
* When you move a template to another folder, the references aren't relocated.

**What is not tested or not fixed (or both)**:
* Compound creation.
* Another features?
* Upgrading from previous version (it is not yet the time).

It was not tested fully, and it is not a final work.

Use at your own risk.