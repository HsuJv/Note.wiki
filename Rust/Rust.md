# Rust Notes

## Content

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Rust Notes](#rust-notes)
  - [Content](#content)
  - [Work with strings](#work-with-strings)
    - [Transposition](#transposition)
    - [Formatted Strings](#formatted-strings)
  - [Auto Fix](#auto-fix)

<!-- /code_chunk_output -->

## Work with strings

### Transposition

```plain
&str    -> String  | String::from(s) or s.to_string() or s.to_owned()
&str    -> &[u8]   | s.as_bytes()
&str    -> Vec<u8> | s.as_bytes().to_vec() or s.as_bytes().to_owned()
String  -> &str    | &s if possible* else s.as_str()
String  -> &[u8]   | s.as_bytes()
String  -> Vec<u8> | s.into_bytes()
&[u8]   -> &str    | s.to_vec() or s.to_owned()
&[u8]   -> String  | std::str::from_utf8(s).unwrap(), but don't**
&[u8]   -> Vec<u8> | String::from_utf8(s).unwrap(), but don't**
Vec<u8> -> &str    | &s if possible* else s.as_slice()
Vec<u8> -> String  | std::str::from_utf8(&s).unwrap(), but don't**
Vec<u8> -> &[u8]   | String::from_utf8(s).unwrap(), but don't**

* target should have explicit type (i.e., checker can't infer that)

** handle the error properly instead
```

### Formatted Strings

```Rust
macro_rules! comment_fmt {
    () => {
        "<ul>\n<li>{comment}</li>\n</ul>\n"
    };
}
```

## Auto Fix

- `cargo clippy --fix -Z unstable-options --allow-dirty`