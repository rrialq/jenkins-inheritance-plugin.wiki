This fork adds the support for the CloudBees folder plugin.

**What is working**:
* Job templates in any folder.
* Inheritable parameters working.
* Renaming templates also renaming the reference in projects that use them.
* The view section: **Jobs that contribute settings to this job**.

**What inheritance menus work**:
* Configure versions.
* Show Diff between versions.
* Build with specific versions.
* Show Parameter derivation.
* Show References.
* Show advanced options.

**What is not working**:
* When you move a template to another folder, the referenced projects doesn't renames them.

**What is not tested or not fixed (or both)**:
* Compound creation.
* Rendered links to jobs.
* Another features?

This is a two hours work, so it was not tested fully.

I think it is necessary a specific branch for this feature in the original repository.
What do you think?
P.D: This is an in progress work.
