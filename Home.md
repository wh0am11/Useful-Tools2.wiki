Hello. Here's a quick explanation of some of the tools available.

----------------------------------

`grab` - A really, really, REALLY, simple text grabber. Feed it a text file, and it'll return the line number, word number, and the contents of the line that contains the word you're looking for. Usage is as follows

`grab [word] [filename]`

`word` - Key word you're looking for, and

`filename` - The filename of the file to search for

------------------------------------

`add_alias.sh` - A bash script that easily adds aliases to your `.bashrc` (not directly, but in `.bash_aliases`)
Usage is as follows

`add_alias.sh [alias] [command]` 

`alias` - The name for your alias, and

`command` - The command to execute with this alias

-------------------------------------

`back.sh` - A bash script that goes back a directory. This is different from `cd -` because:

1. It doesn't return any inconvenient, annoying output.
2. It doesn't go the directory you were in before. It will only ascend to the parent directory.

Just type `back`, to go to the parent directory on the command line.

----------------------------------

`mvf.sh` - A bash script that moves all regular files to a directory of your choice. Usage is as follows

`mvf.sh [directory]`

`directory` - This is a directory of your choice. If the directory does not exist, it will be created.

------------------------------------

`qgit.sh` - A bash script that quickly commits files in the current directory to GitHub. Usage is as follows

`qgit.sh [commit_message] {directory}`

`commit_message` - The message to commit (Normally committed with `git commit -m <insert message here>`)

`directory` - This is an OPTIONAL argument. If you are not in a Git repository, then you can specify without having to `cd` to it.

--------------------------------------

That's all I've got so far. You can leave now.