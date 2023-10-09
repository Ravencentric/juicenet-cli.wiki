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

## Getting your files ready

Let's assume I have this file:

```txt
Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
```

Now first thing we'll do is move it inside a folder named exactly like the filename.

```txt
Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group/
└── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
```

That's pretty much it. You'll have to do this for every episode, whether manually or automatically is up to you.

## Parpar

Parpar is a tool to create PAR2 files. PAR2 files are very important because they are parity data that can be used to recover missing or damaged files. You must generate PAR2 files for every single episode you upload. This can be done easily with the following command:

```shell
parpar -s700k --slice-size-multiple=700K --max-input-slices=4000 -r1n*1.2 -R --filepath-format outrel -o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv"
```

The `--filepath-format` is extremely important and might change depending on your use case. I heavily encourage you to read [this](https://gist.github.com/cannibalChipper/af6ee62afa0302b581b7e7a8ac3f9a19)

You can read what the other options do [here](https://github.com/animetosho/ParPar/blob/master/help.txt) but they'll mostly remain constant.

After this, your folder will look like this:

```txt
Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group/
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.mkv
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.vol00+01.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.vol01+02.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.vol03+04.par2
├── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.vol07+08.par2
└── Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.vol15+16.par2
```

## Nyuu

This is the simplest step. All you have to do is just run `nyuu` on the folder `Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group` containing our video and par2 files.

```shell
nyuu -C "/path/to/config.json" -o "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group.nzb" "path/to/Show.S01E01.BluRay.1080p.FLAC2.0.H.265-Group"
```

This will start uploading the folder containing our video and par2 files and output the `.nzb` file once it's done. It will also dump any failed posts to a user defined folder in the config. We'll have to repost these failed posts by running the following command:

```shell
nyuu -C "/path/to/config.json" --log-time --skip-errors all --delete-raw-posts --input-raw-posts "/path/to/your/dump/as/defined/in/config"
```