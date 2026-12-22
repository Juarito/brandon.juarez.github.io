# Linux file permissions and troubleshooting

CEIS 106 · Introduction to Operating Systems · DeVry University

## What I did

I used an Ubuntu virtual machine to practice navigating the filesystem, creating and finding files, and interpreting who could read, write, or run them. I also wrote a Bash exercise that appended text to a file and worked through a `command not found` message by checking how the shell searches `PATH`.

The useful troubleshooting distinction was between **finding a file** and **having permission to use it**. I checked the working directory and path first, then used the mode and ownership shown by `ls -l` to narrow down the problem.

## Reproduce the permission check

This short demo is based on the course lab. Run it in Bash on Linux. It creates a temporary directory under the system temp directory and changes permissions only on the demo file.

```bash
(
  set -eu
  lab_dir="$(mktemp -d)"
  cd "$lab_dir"
  mkdir -p course/logs
  printf '%s\n' 'Initial lab entry' > course/logs/notes.txt

  chmod 640 course/logs/notes.txt
  pwd
  ls -l course/logs/notes.txt
  test "$(stat -c '%a' course/logs/notes.txt)" = 640

  printf '%s\n' 'Follow-up entry' >> course/logs/notes.txt
  test "$(wc -l < course/logs/notes.txt)" -eq 2
  cat "$lab_dir/course/logs/notes.txt"
)
```

The mode should read `-rw-r-----`. The owner can read and write, the group can read, and other users have no access through the mode bits. The two lines at the end show that `>>` appended to the file. The demo checks the mode numerically and gives the absolute path to the temporary folder if you want to inspect it.

## How I would diagnose an access ticket

| Symptom | What I would check |
| --- | --- |
| A file works from one directory and fails from another | Run `pwd` and compare the relative path with the full path. |
| A user can read a file but cannot update it | Check file ownership and mode with `ls -l`, then compare the results with the user's groups from `id`. |
| The mode looks correct but access still differs from expectations | Check traversal permissions on the parent directories and inspect any access control list with `getfacl`, if available. |
| A script exists but the shell says `command not found` | Run `command -v` and inspect `PATH`. For a script in the current directory, check its execute bit and use `./script-name` when appropriate. |

[Original course presentation](https://juarito.github.io/brandon.juarez.github.io/#CEIS106FinalProject)
