Link reference definitions after a list are not indented in
CommonMark output, so they don't become part of the last list
item and make a tight list loose.

```
% pandoc -f commonmark -t commonmark --reference-links
- [a](https://example.org/a), one.
- [b](https://example.org/b), two.
^D
- [a], one.
- [b], two.

[a]: https://example.org/a
[b]: https://example.org/b
```

```
% pandoc -f commonmark -t commonmark --reference-links | pandoc -f commonmark -t native
- [a](https://example.org/a), one.
- [b](https://example.org/b), two.
^D
[ BulletList
    [ [ Plain
          [ Link
              ( "" , [] , [] )
              [ Str "a" ]
              ( "https://example.org/a" , "" )
          , Str ","
          , Space
          , Str "one."
          ]
      ]
    , [ Plain
          [ Link
              ( "" , [] , [] )
              [ Str "b" ]
              ( "https://example.org/b" , "" )
          , Str ","
          , Space
          , Str "two."
          ]
      ]
    ]
]
```

```
% pandoc -f commonmark -t gfm --reference-links --reference-location=block
- [a](u)
- b

See [c](v).
^D
- [a]
- b

[a]: u

See [c].

[c]: v
```
