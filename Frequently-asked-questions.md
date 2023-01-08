### How to avoid duplicate entries in the `Authors` section?

You will need to create a file named `.mailmap` in the root directory of your project.
You can then add mappings to the file in the following format:

`Foo Name <foo@email.xx> Commit Name <commit@email.xx>`

which allows mailmap to replace every occurrence of `Commit Name <commit@email.xx>` with `Foo Name <foo@email.xx>`.

Learn more about [mailmap](https://git-scm.com/docs/gitmailmap).

Source: https://github.com/o2sh/onefetch/issues/923