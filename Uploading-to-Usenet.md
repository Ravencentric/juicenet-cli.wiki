# Manually uploading to usenet

This page merely exists as a source to learn how the uploading works. You don't need to know this for using the script but this is essentially what the script does.

## Prerequisites

### Linux

1. Install [nvm](https://github.com/nvm-sh/nvm) by running `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.4/install.sh | bash`
2. Run `nvm install node`. Restart your terminal after this.
3. Run `npm install yencode` in your terminal
4. Run `npm install -g git+https://github.com/animetosho/Nyuu.git --production` in your terminal
    - You must not install the release [v0.4.1](https://github.com/animetosho/Nyuu/releases/tag/v0.4.1). This lacks alot of the features that are currently only available on git.
5. Run `npm install -g @animetosho/parpar` in your terminal

### Windows

1. [animetosho/Nyuu](https://github.com/animetosho/Nyuu) - You need version [`a4b1712`](https://github.com/animetosho/Nyuu/commit/a4b1712d77faeacaae114c966c238773acc534fb) or newer. [v0.4.1 is outdated and you shouldn't use it](https://github.com/animetosho/Nyuu/releases/tag/v0.4.1). Until animetosho uploads a new release, you can grab the [Windows binary here](https://github.com/Ravencentric/Nyuu/releases/latest).
2. [animetosho/ParPar](https://github.com/animetosho/ParPar)

## Getting Started

Let's assume I want to upload this file:

```txt
Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
```

## Parpar

Parpar is a tool to create PAR2 files. PAR2 files are very important because they are parity data that can be used to recover missing or damaged files. You must generate PAR2 files for every single file you upload. This can be done easily with the following command:

```shell
parpar -s700k --slice-size-multiple=700K --max-input-slices=4000 -r1n*1.2 -R --filepath-format basename -o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv"
```

In this case, I'm uploading a singular episode where paths don't matter so I'll use `--filepath-format basename` which discards all the paths and only keeps the basename. `path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv` will become `Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv`.

`juicenet-cli` has a very basic check for whether the input is a file or not, and uses `basename` for files and `outrel` for not files. `outrel` preserves all the paths relative to the output. SABnzbd can then reconstruct the folder structure from the PAR2 files, allowing you to preserve folder structure where it matters, e.g, BDMVs, without RAR.

`--filepath-format` has more options and might change depending on your use case. You can read more about it [here](https://github.com/Ravencentric/juicenet-cli/wiki/ParPar-Filepath-Formats).

You can read what the other options do [here](https://github.com/animetosho/ParPar/blob/master/help.txt) but they'll mostly remain constant.

After this, you will now have additional par2 files like this:

```txt
.
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol00+01.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol01+02.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol03+04.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol07+08.par2
└── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol15+16.par2
```

## Nyuu

Now that we have the a file with par2 files, we have to upload it. You can checkout the nyuu config [here](https://github.com/Ravencentric/juicenet-cli/wiki/Nyuu-config). The upload command will look something like this:

```shell
nyuu -C "/path/to/config.json" -o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.nzb" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.par2" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol00+01.par2" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol01+02.par2" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol03+04.par2" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol07+08.par2" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol15+16.par2"
```

As you can see, you have to explicitly pass each file and it's par2 files to Nyuu and tell it to make a single output `nzb` with `-o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.nzb"`. Not really ideal, considering doing this for every episode would be tedious.

This is also what `juicenet-cli` does, it grabs the corresponding par2 files with a glob match and then passes them to Nyuu like the above command.

Alternatively, you can move the files into a folder as such:

```txt
Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group/
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol00+01.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol01+02.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol03+04.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol07+08.par2
└── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv.vol15+16.par2
```

And, then uploading gets much simpler because you can just pass the folder to Nyuu and it'll make a single nzb out of them:

```shell
nyuu -C "/path/to/config.json" -o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.nzb" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group/"
```

Both of the above commands will start uploading our video and par2 files and output the `.nzb` file once it's done. It will also dump any failed posts to a user defined folder in the config. We'll have to repost these failed posts by running the following command:

```shell
nyuu -C "/path/to/config.json" --log-time --skip-errors all --delete-raw-posts --input-raw-posts "/path/to/your/dump/as/defined/in/config"
```
And, this is what "reposting raw articles" is. By default, `juicenet-cli` will check for and try reposting raw articles every run.