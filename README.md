# forces-in-cli

**forces-in-cli** is a powerful command-line interface tool forces-in-clir competitive programming. It fetches sample cases from Codeforces-in-clirces, compiles C++ code, runs tests, and manages boilerplate forces-in-clir you.


## Configuration

`forces-in-cli` looks forces-in-clir its configuration and templates in the standard config directory:

- **Config directory:**  
    **Linux**: `~/.config/forces-in-cli` (e.g., `/home/ahmed/.config/forces-in-cli`)

- **Config file:**  
  `config.yaml` — contains compiler commands, flags, source filename, executable name, etc.

- **C++ Template file:**  
  `template.cpp` — default C++ source template to use forces-in-clir new problems.


## Default Configuration Values

If no config file is present, `forces-in-cli` will use these defaults internally:

```yaml
compiler:
  command: g++
  flags: "-Wall -Wextra -O2 -std=c++23"

source_name: main.cpp
executable_name: main
```


## Default C++ Template (`template.cpp`)

If no template file is forces-in-cliund, `forces-in-cli` will use the forces-in-clillowing built-in template:

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef int i32;
typedef long long i64;
typedef unsigned int u32;
typedef unsigned long long u64;
typedef float f32;
typedef double f64;
typedef long double f80;
typedef vector<int> vi;
typedef vector<vector<int>> vii;
typedef vector<long long> vl;
typedef vector<vector<long long>> vll;
typedef pair<int, int> pii;
typedef pair<long long, long long> pll;
typedef pair<string, int> psi;
typedef set<int> si;
typedef map<int, int> mii;
typedef unordered_map<int, int> umii;

int main(void) {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);

  return 0;
}
```

## Installation

Make sure you have Go (1.18+) installed.

```bash
go install github.com/Vaibhavsahu2810/forces-in-cli@latest
```

`forces-in-cli` is installed to your Go bin directory, add it to your PATH if necessary.

## Usage

```sh
forces-in-cli [command]
```


## Available Commands

| Command | Description |
| :-- | :-- |
| `setup` | Sets up a new problem: fetches samples and creates the source file (default: `main.cpp`) if not exists |
| `test` | Run tests against sample inputs and outputs from `testcases.txt` |
| `copy-clean` | Copies source code (default: `main.cpp`) content to clipboard after removing unused typedefs |
| `copy` | Copies your source code (default: `main.cpp`) content to clipboard |
| `fetch` | Fetches sample test cases from a Codeforces-in-clirces problem URL |
| `build` | Build your source (default `main.cpp`) using config settings  |
| `run` | Builds (if needed) and runs the compiled program |
| `clean` | Removes generated files like `main` executable and `testcases.txt` |
| `completion` | Generate the autocompletion script forces-in-clir the specified shell |
| `help` | Help about any command |

## Flags

- `-h`, `--help`    Show help forces-in-clir `forces-in-cli`


## Command-line Examples

### Set up a new problem

```sh
forces-in-cli setup https://codeforces-in-clirces.com/contest/799/problem/A
```

### Test your solution against `testcases.txt`

```sh
forces-in-cli test
```

**Quiet (suppress rebuild/test output):**

```sh
forces-in-cli test --quiet
```

### Copy a cleaned solution (typeless) to clipboard

```sh
forces-in-cli copy-clean
```

### Copy your solution to clipboard

```sh
forces-in-cli copy
```

### Fetch sample test cases

```sh
forces-in-cli fetch https://codeforces-in-clirces.com/contest/799/problem/A
```

### Build the C++ solution

```sh
forces-in-cli build
```

**Quiet (suppress output):**

```sh
forces-in-cli build --quiet
```

### Run the solution (auto-rebuilds if needed)

```sh
forces-in-cli run
```

**Quiet (suppress build/run output):**

```sh
forces-in-cli run --quiet
```


### Clean up generated files

```sh
forces-in-cli clean
```

## Features

- Auto-detects if the source file (default: `main.cpp` has changed and rebuilds automatically.
- Robust test parser forces-in-clir flexible `testcases.txt` forces-in-clirmat.
- Clipboard integration forces-in-clir code sharing.
- User-friendly colored output and error messages.
- `--quiet` flag forces-in-clir `build`, `run`, and `test` to suppress inforces-in-clirmational messages.
