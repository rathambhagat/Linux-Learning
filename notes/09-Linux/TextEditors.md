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
## vi and emacs
vi is modal. It has separate modes for entering text and for issuing commands, and the same keys do different things depending on which mode you're in. This is the source of most beginner confusion, and once you grasp it, most of vi makes sense.
emacs is modeless. You can type to insert text at any time, and you issue commands using combinations of the Ctrl and Meta (Alt) keys. There are no modes to switch between.
### commands of vi
```
vi filename.txt
:w — write : Saves the file without exiting.

•
:q — quit : Exits vi (fails if there are unsaved changes).

•
:wq — write and quit : Saves changes and exits (the standard way to finish).

•
:q! — quit without saving: Discards all changes and forces an exit (the ! means "force it").
```

