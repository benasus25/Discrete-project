# Algo-point (Discrete-project)

Algo-point is a small Express website that collects the algorithms covered in a third-semester Discrete Structures course, with a truth table generator built in. Sparsh Sinha and Sourav Pal made it as their Innovative Work submission for Discrete Structures (CO205).

## What it does

- **Algorithm reference pages:** each topic has its own page, reached from the glossary on the left. Most pages cover the theory, pseudo-code and time complexity.
- **Truth table generator:** type a Boolean expression in `p` and `q` to get its four-row truth table.

### Topics covered

| Section | Pages |
| --- | --- |
| Time complexity | Asymptotic analysis, Theta notation, Big-O notation, Omega notation |
| Searching | Linear search, binary search |
| Sorting | Selection sort, bubble sort, insertion sort, counting sort |
| Graphs | Breadth-first search, depth-first search, Prim, Kruskal, Dijkstra |
| Binary search trees | Inorder traversal, search, insert, delete |

## Built with

- [Node.js](https://nodejs.org/) and [Express](https://expressjs.com/) 4
- [EJS](https://ejs.co/) for the truth table result page
- [body-parser](https://github.com/expressjs/body-parser) for the form input
- Bootstrap 4.5 and jQuery, loaded from public CDNs, so the styling needs an internet connection

## Getting started

You need Node.js and npm.

```bash
git clone https://github.com/benasus25/Discrete-project.git
cd Discrete-project
npm install
node app.js
```

Then open <http://localhost:3000>.

The port is set to `3000` in `app.js`. There are no environment variables, and no database is needed.

## Using the truth table generator

Open <http://localhost:3000/table>, enter an expression and press **Generate table**.

| Symbol | Meaning |
| --- | --- |
| `p`, `q` | The two variables, in lowercase |
| `*` | AND |
| `+` | OR |
| `~` | NOT |
| `( )` | Grouping |

For example, `~(p*q)` gives:

| P | Q | ~(p*q) |
| --- | --- | --- |
| F | F | T |
| F | T | T |
| T | F | T |
| T | T | F |

When you write an expression:

- Leave out spaces.
- Use parentheses to set the order. `*` does not take priority over `+`, so write `p+(q*p)` and not `p+q*p`.
- Close every parenthesis. An unclosed `(` makes the server loop forever, and you have to restart it.

## Project structure

```text
app.js          Express server and all routes
js/truth.js     Evaluates an expression for every value of p and q
views/          One HTML page per topic, plus the EJS result page
images/         Diagrams for the notation pages
```

## Known gaps

- The `/mergesort` route exists in `app.js`, but its page, `views/mergesort.html`, does not. The glossary doesn't link to it.
- Dijkstra's algorithm is served at `/warshall`.
- There are no automated tests, and `npm test` only prints an error.

## Authors

- Sparsh Sinha
- Sourav Pal
