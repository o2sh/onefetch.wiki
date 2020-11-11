Onefectch is installed, what then?

### Dependencies

Make sure that you have [Git](https://git-scm.com/) is installed; onefetch invokes git commands to examine the contents of your repository, so it is required that the git command be in your PATH when you run git-sizer.

### Usage

```sh
> onefetch /path/of/your/repo
 ```
 Or
 
```sh
> cd /path/of/your/repo
> onefetch
```

### Misc

By @spenserblack
```sh
# Runs `onefetch -a Assembly`, `onefetch -a C`, etc.
onefetch -l | while read line; do echo "$line"; onefetch -a $line; done;
```

By @mbrehin
```sh
# Add Git alias for onefetch.
git config --global alias.project-summary '!which onefetch && onefetch'
```
