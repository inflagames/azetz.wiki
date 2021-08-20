# Build guia

## Start build

```
npm run build
```

## How it works?

The build is based on webpack. We minify the code and make it as short as possible. The same occurs with the CSS and HTML files.

After webpack reduce and minify the code, the script `compress.sh` is used to compress in a *.zip* file the game. After the compression, the script gives feedback if the file is less or greater than the limit of 13kb.
