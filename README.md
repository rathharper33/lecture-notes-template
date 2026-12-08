## LaTeX lecture notes template

```
├── lectures
│   └── lecture_01.tex
├── main.pdf
├── main.tex
├── neu_seal.png
├── preamble.tex
└── README.md
```

Store each lecture as `lectures/lecture_xx.tex` and begin the file with `\lecture{date}{lecture title}`. To include it in the final document, add `\input{lectures/lecture_xx.tex}` to the bottom of `main.tex`.