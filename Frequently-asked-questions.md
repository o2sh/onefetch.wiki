### How to avoid duplicate entries in the `Authors` section?

You will need to create a file named `.mailmap` in the root directory of your project.
You can then add mappings to the file in the following format:

```
John Doe <john.doe@example.com> <john.doe@other.com>
Jane Doe <jane.doe@example.com>
```

This will map the email addresses john.doe@other.com and jane.doe@example.com to john.doe@example.com and jane.doe@example.com, respectively.

Learn more about [mailmap](https://git-scm.com/docs/gitmailmap).

Source: https://github.com/o2sh/onefetch/issues/923