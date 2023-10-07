You can read what all the options do [here](https://github.com/animetosho/Nyuu/blob/master/help-full.txt).

## Private

This config obfuscates everything so public indexers can't index it.
This will be the config you pass to [NYUU_CONFIG_PRIVATE](https://github.com/Ravencentric/juicenet/blob/main/juicenet.yaml.example#L3).

```json
{
    " *** Server Options *** ":0,
    "host":               "your.provider.com",
    "port":               563,
    "ssl":                true,
    "ignore-cert":        false,
    "user":               "coolusername",
    "password":           "123password",
    "connections":        20,
    
    " *** Article Options *** ":0,
    "article-size":       "700K",
    "subject":            "${rand(20)}",
    "comment":            "",
    "from":               "${rand(10)}@${rand(5)}.${rand(3)}",
    "groups":             "alt.binaries.boneless",
    "yenc-name":          "${rand(15)}",
    
    " *** Check Options *** ":0,
    "check-connections":  5,
    "check-tries":        2,
    "check-delay":        "5s",
    "check-retry-delay":  "30s",
    "check-post-tries":   2,
    
    " *** NZB Options *** ":0,
    "out":                "{filename}.nzb",
    "overwrite":          true,
    "nzb-subject":        "[{filenum}/{files}] - \"{filename}\" yEnc ({part}/{parts}) {filesize}",
    
    " *** Other Options *** ":0,
    "skip-errors":        "all",
    "dump-failed-posts":  "/path/to/folder",
    "quiet":              false,
    "token-eval":         false,
    
    " *** UI Options *** ":0,
    "log-time":           true,
    
    " *** Input Files *** ":0,
    "subdirs":            "keep"
    }
```

## Public

This config does not obfuscate anything and public indexers will index it.
This will be the config you pass to [NYUU_CONFIG_PUBLIC](https://github.com/Ravencentric/juicenet/blob/main/juicenet.yaml.example#L4).

The `"from": "${rand(10)}@${rand(5)}.${rand(3)}"` is still randomized but you can always change it.

```json
{
    " *** Server Options *** ":0,
    "host":               "your.provider.com",
    "port":               563,
    "ssl":                true,
    "ignore-cert":        false,
    "user":               "coolusername",
    "password":           "123password",
    "connections":        20,
    
    " *** Article Options *** ":0,
    "article-size":       "700K",
    "comment":            "",
    "from":               "${rand(10)}@${rand(5)}.${rand(3)}",
    "groups":             "alt.binaries.boneless",
    
    " *** Check Options *** ":0,
    "check-connections":  5,
    "check-tries":        2,
    "check-delay":        "5s",
    "check-retry-delay":  "30s",
    "check-post-tries":   2,
    
    " *** NZB Options *** ":0,
    "out":                "{filename}.nzb",
    "overwrite":          true,
    "nzb-subject":        "[{filenum}/{files}] - \"{filename}\" yEnc ({part}/{parts}) {filesize}",
    
    " *** Other Options *** ":0,
    "skip-errors":        "all",
    "dump-failed-posts":  "/path/to/folder",
    "quiet":              false,
    "token-eval":         false,
    
    " *** UI Options *** ":0,
    "log-time":           true,
    
    " *** Input Files *** ":0,
    "subdirs":            "keep"
    }
```

## Schizo

This is an alternative private config that randomizes the length of the randomizer for the schizophrenic.

Explanation:
```js
${rand(Math.floor(Math.random()*(30-10)+10))}
/*
Format: Math.floor(Math.random()*(MAX-MIN)+MIN)
Replace the Max and Min values with whatever you feel like it.

In this example, this creates a random integer between 10 and 30,
which is then used as an argument for the rand() function to generate
a random string of that length
*/
```

Config:
```json
{
" *** Server Options *** ":0,
"host":               "your.provider.com",
"port":               563,
"ssl":                true,
"ignore-cert":        false,
"user":               "coolusername",
"password":           "123password",
"connections":        20,

" *** Article Options *** ":0,
"article-size":       "700K",
"subject":            "${rand(Math.floor(Math.random()*(30-10)+10))}",
"comment":            "",
"from":               "${rand(Math.floor(Math.random()*(20-10)+10))}@${rand(Math.floor(Math.random()*(10-5)+5))}.${rand(Math.floor(Math.random()*(5-2)+2))}",
"groups":             "alt.binaries.boneless",
"yenc-name":          "${rand(Math.floor(Math.random()*(20-10)+10))}",

" *** Check Options *** ":0,
"check-connections":  5,
"check-tries":        2,
"check-delay":        "5s",
"check-retry-delay":  "30s",
"check-post-tries":   2,

" *** NZB Options *** ":0,
"out":                "${filename}.nzb",
"overwrite":          true,
"nzb-subject":        "[${filenum}/${files}] - \"${filename}\" yEnc (${part}/${parts}) ${filesize}",

" *** Other Options *** ":0,
"skip-errors":        "all",
"dump-failed-posts":  "/path/to/folder",
"quiet":              false,
"token-eval":         true,

" *** UI Options *** ":0,
"log-time":           true,

" *** Input Files *** ":0,
"subdirs":            "keep"
}
```