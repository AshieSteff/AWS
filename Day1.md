Git: DVCS and Essential Commands
1. What is DVCS?
A Distributed Version Control System (DVCS) records changes to files over time. In a normal Git clone, each developer has a local repository containing the project history. Developers commit locally and share commits through a remote repository.
A Centralized Version Control System (CVCS), such as SVN, keeps the main repository and history on a central server. Developers typically work with a local working copy and commit to that server.
Advantages of DVCS over CVCS
•	Offline work: Create commits, inspect history and compare versions without a network connection.
•	Fast local operations: Most everyday operations run locally instead of contacting a server.
•	Resilience: Full clones provide additional copies of committed history; separate backups are still useful.
•	Flexible teamwork: Developers use branches and merge changes; they can share through one or more remotes.
2. Git workflow
Working Directory Edit files	Staging Area Choose changes	Local Repo Save commits	Remote Repo Share commits
Working Directory → Staging Area → Local Repo → Remote Repo
git add → git commit → git push
The staging area (index) holds the snapshot for your next commit. A commit saves that staged snapshot locally. A push sends local commits to a remote; committing alone does not upload them.
3. Stage and save changes
git add
Stages new files, modifications or deletions for the next commit. If you edit a file again after staging, run git add again to include those newer edits.
git add notes.txt     # Stage one file
git add .             # Stage changes under this folder
git commit
Creates a local commit from staged changes. Use a short message describing the change. Unstaged edits are excluded.
git commit -m "Add Git study notes"

 4. Restore and stop tracking files
git restore
Restores tracked files in the working directory or staging area, depending on the options.
git restore notes.txt
Discards unstaged edits to notes.txt, restoring it from the staging area by default. Warning: those discarded edits may be unrecoverable. Untracked files are not removed.
git restore --staged notes.txt
Unstages notes.txt by restoring its staged version from HEAD (the current commit). Your working file and its edits remain. Use this to undo accidental staging in a repository with an existing commit.
git rm --cached
Removes a file from the staging area while keeping the local file. For a previously committed file, this stages its removal from version control; commit that removal to stop tracking it.
git rm --cached config.local
Then add config.local to .gitignore and commit both changes. Otherwise, the file can be staged again. For a folder, use git rm -r --cached foldername/.
Removing a file this way does not erase it from earlier commits. For routine unstaging, prefer git restore --staged.
5. View commit history
git log
Shows commits reachable from the current branch, newest first by default. Each entry includes the full commit ID, author, date and commit message.
git log
git log -3            # Show the latest three commits
git log --oneline
Displays a compact history: an abbreviated commit ID and the first line of the message for each commit.
git log --oneline
a1b2c3d Add Git study notes 9e8f7a6 Create project
