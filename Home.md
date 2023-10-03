### juicenet

```console
> python .\juicenet.py --help
> python .\juicenet.py --help
Usage: juicenet.py [-h] [--public] [--nyuu] [--parpar] [--raw] [--skip-raw] [--match] [--pattern [*/ ...]] [--debug] [--move] [--exts [mkv mp4 ...]] path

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
  --pattern [*/ ...]    Specify the glob pattern(s) to be matched in pattern matching mode
  --debug               Show logs
  --move                Move files into their own directories. This will move foobar.ext to foobar/foobar.ext
  --exts [mkv mp4 ...]  Look for these extensions in <path> (ignores config)
```

As you can see, most of these are quite self explanatory. So I'm only going to cover these two options:

- `--match` - This is just a flag, you'll use it with the next option `--pattern`
- `--pattern` - This accepts one or more [glob patterns](https://docs.python.org/3/library/glob.html). The default value for this is `*/` which matches all the sub directories in the root of `<path>` you passed. The three special chars here are `*` which matches everything, `?` matches a single character and `[]` which matches a range.

This is what you'll use for BDMVs or anything else that can't be handled by extensions alone.

When I say `<path>`, I mean the path you pass to the cli like `python juicenet.py D:\data\usenet\complete`

Some examples:
- `*/` - match all sub directories present in `<path>` *(This is the default if you pass `--match` without `--pattern`)*
- `*/*/` - match subdirectories within the subdirectories present in `<path>`. You can keep on going with like `*/*/*/...` and it's like controlling the depth.
- `**/` - recursively match all subdirectories at all depths in `<path>`
- `*BDMV*/` - match every subdirectory with the word "BDMV" in `<path>`

Notice how the patterns end with `/`, this indicates that you want to match *folders*. If you do `*/*.txt` then it's going to match all text files in the root subdirectories of `<path>`

Feel free to ask ChatGPT about it or https://docs.python.org/3/library/glob.html