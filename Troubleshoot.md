This page contains some of the errors that the script might throw at you and how to solve them.

### Could not find {script_config}. Make sure it exists.

Rename `juicenet.yaml.example` to `juicenet.yaml` and replace the dummy values with your own. This must exist next to your `juicenet.py` and named the same as the py file which in this case would result in `juicenet.yaml`.

### No {EXTENSIONS} files found in {input_path}

Script couldn't find any files with the defined [extensions](https://github.com/Ravencentric/juicenet/blob/main/juicenet.yaml.example#L6). This could be simply because the folder you gave doesn't have those files or the folder itself doesn't exist.

### No .par2 files found in {input_path}

Self explanatory.

### Cannot move {current_path} because it is being used by another process

You passed `--move` and it can't move that file because it's being actively used by something else (e.g. Qbittorrent is actively seeding it).

### dump-failed-posts is not defined in your Nyuu config

When you upload stuff to usenet, it gets divided it several small chunks called articles (equivalent of pieces in bittorrent). Sometimes these articles will fail to post. You have the define path to a folder in your [nyuu config](https://github.com/Ravencentric/juicenet/wiki/Nyuu-Config) with `dump-failed-posts`. This is where those failed articles will get dumped and the script will try to repost them next run.

On Linux:
```json
  "dump-failed-posts":  "/path/to/folder",
```
On Windows:
```json
  "dump-failed-posts":  "C:\\Users\\raven\\path\\to\\folder",
```
Note how I used `\\` instead of `\`. This is very important on Windows. Won't work if you used a single `\`.

### Failed to repost {final_count} articles. Either retry or delete these manually

As stated above, the script tries to repost the failed articles on each run. Sometimes they might fail again and again and again... You get the idea. In this case consider those articles dead and empty your `dump-failed-posts` folder.