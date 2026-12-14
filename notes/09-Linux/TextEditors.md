# Text Editors in Linux

## Creating Files Without Using an Editor
### Using echo with Redirection
```
$ echo line one > myfile

$ echo line two >> myfile

$ echo line three >> myfile
```
### Using cat with a "here document"
```
$ cat << EOF > myfile
> line one
> line two
> line three
> EOF
$
```

## nano
nano is a lightweight, beginner-friendly text editor that runs directly inside your terminal. Its main advantage is accessibility
```
nano filename.txt
```

