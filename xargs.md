`find -name "debug_markdown*" -print0 | xargs -0 du -h`


`find ~ -name "core.txt" | xargs du -sh`

https://stackoverflow.com/questions/18312935/find-file-in-linux-then-report-the-size-of-file-searched/18313251


`find . | grep "FooBar" | tr \\n \\0 | xargs -0 -I{} cp "{}" ~/foo/bar`