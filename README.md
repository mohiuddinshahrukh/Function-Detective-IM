# Function Detective (Individual Module version)

Function Detective is a single-player [clembench](https://github.com/clp-research/clembench) game.
A model sees the signature of a hidden Python function, chooses test inputs, receives the exact
outputs, and submits Python code that should behave like the hidden function.

I developed this version as my Individual Module project in the MSc Cognitive Systems at the
University of Potsdam (November 2025 to April 2026). It is the starting point of my master's thesis.
The later six-mode version is joint work and lives in
[Alien-Abduction](https://github.com/mohiuddinshahrukh/Alien-Abduction).

## About this copy

This is a snapshot of the final project code from 25 April 2026. The code files are unchanged.
The development history, old results and presentations are not included.

## Contents

- `function_detective/`: the game (game master, instance generator, hidden functions, prompt, scoring and tests)
- `sandbox_runner/`: the Docker sandbox that runs submitted code

See [`function_detective/README.md`](function_detective/README.md) for the rules, metrics and commands.

## Running

The game needs `clemcore`, `numpy` and Docker. Build the sandbox image first:

```bash
docker build -t functionigma-sandbox sandbox_runner
```

Then, from this folder:

```bash
clem run -g function_detective -m <model_name>
```

## License

Apache License 2.0, see [`LICENSE`](LICENSE).

Author: Shahrukh Mohiuddin
