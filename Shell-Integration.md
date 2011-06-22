# Shell Integration

It can be convenient sometimes to access a system shell from within a REPL session. Pry allows arbitrary shell commands to be executed inside the REPL itself as well as providing a few custom shell commands.

**Execute arbitrary shell commands**

In Pry a line of input that begins with a '.' will be forwarded to the command shell. This enables us to navigate the file system, spawn editors, and run git and rake directly from within Pry.

Example:
```
pry(main)> .ls -l
total 104
-rw-r--r--   1 john  staff   5109 21 Jun 03:16 CHANGELOG
-rw-r--r--   1 john  staff   1106 21 Apr 19:52 LICENSE
-rw-r--r--   1 john  staff  20538 18 Jun 06:13 README.markdown
-rw-r--r--   1 john  staff   2248 18 Jun 06:13 Rakefile
drwxr-xr-x   4 john  staff    136 21 Jun 03:18 lib
pry(main)> .git log -1 --stat
commit 5c4feac5005b7f74451fd860fa4002f7a2d316e1
Author: John Mair <jrmair@gmail.com>
Date:   Tue Jun 21 03:17:04 2011 +1200

    version 0.9.2 release, updated CHANGELOG and version

 CHANGELOG          |    5 +++++
 lib/pry/version.rb |    2 +-
 2 files changed, 6 insertions(+), 1 deletions(-)
pry(main)> 
```

Ruby code can also be interpolated into shell commands using the normal `#{}` string interpolation syntax.

Example:
```
pry(main)> x = "[mM]"
=> "[mM]"
pry(main)> .ls | grep #{x}
Documents
Movies
Music
VirtualBox VMs
pry(main)> 
```

**Shell mode**

As a further convenience Pry features a `shell-mode` command to incorporate the present working directory into the Pry prompt and bring in (limited at this stage, sorry) file name completion. `shell-mode` makes it easier to make effective use of shell commands. Entering `shell-mode` a second time returns you to the ordinary Pry prompt.

Example:
```
pry(main)> shell-mode
pry main:/Users/john/ruby/projects/pry $ .cd ..
pry main:/Users/john/ruby/projects $ .cd ~
pry main:/Users/john $ .pwd
/Users/john
pry main:/Users/john $ shell-mode
pry(main)>
```

**The cat command**

The standard system `cat` command is accessible via `.cat` (note the preceding '.' indicating a shell command) however Pry also features its own `cat` command invoked simply by `cat` (no `.` prefix). Pry's built-in `cat` command features automatic syntax highlighting for a number of file types, including: `.rb, .py, .cpp, .java, .json, .php, .xml` and more. Further, a pager is automatically used when the output spans more than one page. 

Pry's `cat` command supports a number of options: 
The `-l` option causes line numbers to be displayed along side each line. 
The `-t [FILE_TYPE]` forces the file to be syntax highlighted as the specified file type. Accepted types include: `ruby`, `cpp`, `python`, `c`, `html`, `javascript`, `diff`, among others.
The `-s [START_LINE]` specifies the line of the file to begin 

