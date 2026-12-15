# Node.js File Counter CLI

A simple command-line tool built with Node.js that reads a text file and counts its lines, words, and characters.

This project is part of the [roadmap.sh Node.js Projects](https://roadmap.sh/projects/nodejs-file-counter) challenge.

## Features

- **File Input:** Accepts a file path as a command-line argument.
- **Line Counter:** Counts the total number of lines in a text file.
- **Word Counter:** Counts the total number of words using whitespace as a separator.
- **Character Counter:** Counts the total number of characters in the file.
- **File Name:** Displays only the file name instead of the complete path.
- **Error Handling:** Displays friendly error messages when no file path is provided or the file cannot be read.
- **Exit Code:** Sets a non-zero exit code when an error occurs.

## Technologies Used

- Node.js
- JavaScript
- File System Promises (`node:fs/promises`)
- Path Module (`node:path`)

## Getting Started

### Prerequisites

Make sure you have Node.js installed on your system.

Check your Node.js version:

```bash
node --version
```

### Installation

1. Clone the repository:

```bash
git clone https://github.com/sameer-dev-106/nodejs-file-counter.git
```

2. Navigate to the project directory:

```bash
cd nodejs-file-counter
```

3. Create a `notes.txt` file with the following content:

```text
Node makes CLI tools useful.
Files are common input.
```

## Usage

The tool accepts a file path as a command-line argument.

### 1. Count File Statistics

```bash
node file-counter.js notes.txt
```

Reads the specified file and displays its statistics.

### 2. Handle a Missing File

```bash
node file-counter.js missing.txt
```

If the specified file does not exist or cannot be read, the tool displays an error message.

### 3. Handle Missing Arguments

```bash
node file-counter.js
```

If no file path is provided, the tool displays an error asking the user to provide one.

## Example Output

**Successful Execution:**

```text
File: notes.txt
Lines: 2
Words: 9
Characters: 52
```

**File Not Found:**

```text
error: could not read file: missing.txt
```

**Missing File Path:**

```text
error: please provide a file path
```

All error messages are written to `stderr`, and the process exits with a non-zero exit code.

## How It Works

The application uses the following Node.js APIs and JavaScript methods:

| API / Method       | Purpose                                                           |
| ------------------ | ----------------------------------------------------------------- |
| `process.argv`     | Reads the file path from command-line arguments.                  |
| `readFile()`       | Reads the file contents asynchronously.                           |
| `path.basename()`  | Extracts the file name from its path.                             |
| `split(/\r?\n/)`   | Splits text into lines, supporting both LF and CRLF line endings. |
| `trim()`           | Removes leading and trailing whitespace before word counting.     |
| `split(/\s+/)`     | Splits text into words using whitespace.                          |
| `filter(Boolean)`  | Removes empty entries from the word array.                        |
| `text.length`      | Counts UTF-16 code units in the file content.                     |
| `console.error()`  | Prints error messages to `stderr`.                                |
| `process.exitCode` | Sets the process exit status when an error occurs.                |

### Core Logic

1. Read the file path from `process.argv[2]`.
2. Check whether a file path was provided. If not, display an error and stop execution.
3. Read the file asynchronously using `readFile()` with UTF-8 encoding.
4. Handle file-reading errors using `try...catch`.
5. Calculate the total number of lines by splitting the text using a newline pattern.
6. Calculate the total number of words by splitting the trimmed text using whitespace.
7. Calculate the total number of characters using the string's `length` property.
8. Display the file name and calculated statistics.

## What I Learned

Through this project, I practiced:

- Reading command-line arguments using `process.argv`.
- Reading text files asynchronously in Node.js.
- Working with file paths using the `path` module.
- Understanding string methods such as `trim()` and `split()`.
- Using regular expressions to handle different newline formats.
- Counting lines, words, and characters programmatically.
- Handling asynchronous errors with `try...catch`.
- Writing error messages to `stderr`.
- Understanding process exit codes.

## Project Challenge

[roadmap.sh - Node.js File Counter](https://roadmap.sh/projects/nodejs-file-counter)
