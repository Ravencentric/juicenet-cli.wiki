### juicenet

```console
> python .\juicenet.py --help
Usage: juicenet.py [-h] [--public] [--nyuu] [--parpar] [--raw] [--skip-raw] [--match] [--pattern PATTERN] [--debug] [--move] [--exts [mkv mp4 ...]] path

Crude CLI tool to upload files to Usenet using Nyuu and ParPar

Positional Arguments:
  path                  Directory containing your files

Options:
  -h, --help            show this help message and exit
  --public              Use your public config
  --nyuu                Only run Nyuu
  --parpar              Only run ParPar
  --raw                 Only repost raw articles
  --skip-raw            Skip reposting raw articles
  --match               Enable pattern matching mode
  --pattern PATTERN     Specify the glob pattern to be matched in pattern matching mode
  --debug               Show logs
  --move                Move files into their own directories. This will move foobar.ext to foobar/foobar.ext
  --exts [mkv mp4 ...]  Look for these extensions in <path> (ignores config)
```

As you can see, most of these are quite self explanatory. So I'm only going to cover these two options:

- `--match` - This is just a flag, you'll use it with the next option `--pattern`
- `--pattern` - This accepts [glob patterns](https://docs.python.org/3/library/glob.html). The default value for this is `*/` which matches all the sub directories in the root of `<path>` you passed. The three special chars here are `*` which matches everything, `?` matches a single character and `[]` which matches a range.

This is what you'll use for BDMVs or anything else that can't be handled by extensions alone.

Some examples:
- `*/` - match subdirs 
