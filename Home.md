I have forked this project and now I have in my master a version that adds support for folders.

**What is working**:
* Job templates in any folder.
* Inheritable parameters working.
* Renaming templates also renaming the reference in projects that use them.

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
