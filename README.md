# Einmaleins-Trainer · Çarpım Tablosu

A multiplication table trainer for children, in Turkish and German.

**Live demo:** https://einmaleinsde.netlify.app

## Why

Some children still need to understand the table, others already want to get faster. The app offers a separate mode for each step.

## Features

- **See the table:** choose a number and look at its row
- **Practise freely:** numbers 1 to 5, 6 to 10 or mixed, without time pressure
- **Against the clock:** as many correct answers as possible in 60 seconds, with a personal best

## Decisions

- **Time pressure is optional:** in free practice a child can try again until the answer is right.
- **No ranking:** the personal best is stored in the browser and only compares a child with itself.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://127.0.0.1:8000. Everything is in `index.html`.
