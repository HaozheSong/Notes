# Path & URL

## File Paths

- Path separator
  - Linux: `/`. Example: `/home/alex/docs/report.txt`
  - Windows: `\`. Example: `C:\Users\Alex\docs\report.txt`
- Forbidden filename characters
  - Linux: `/` and the null character (`\0`)
  - Windows: `\`, `/`, `:`, `*`, `?`, `"`, `<`, `>`, `|`, and control characters

## URL Paths

- Path separator: `/` between segments
- Segment name
  - Preferred style: lowercase words with hyphens. Example: `path-and-url`
  - Case sensitivity
    - Browser: preserves path capitalization
    - Server: determines whether paths with different capitalization map to the same resource
    - Example: `/Notes` and `/notes` may differ
- Character encoding

  ```text
  Before encoding: https://example.com/~alex/docs/Path and URL_v1-2.pdf
  After encoding:  https://example.com/~alex/docs/Path%20and%20URL_v1-2.pdf
  ```

  - No encoding needed: ASCII letters, digits, `-`, `.`, `_`, and `~`
  - Space: `%20`. Example: `Path%20and%20URL`

- URL parts

  ```text
  https://example.com/notes/path-and-url?view=full&sort=date#examples
  ```

  - Path: `/notes/path-and-url`
  - Query: `view=full&sort=date` after `?`
    - Parameters: `view=full` and `sort=date`, separated by `&`
  - Fragment: `examples` after `#`
