# LocalStack Lambda Guide

This project contains documentation for setting up and running a LocalStack Lambda function on Linux using VS Code. The documentation is built using [Mintlify](https://mintlify.com/).

## Prerequisites

- [Node.js](https://nodejs.org/) (version 18 or higher recommended)

## Installation

Install the Mintlify CLI globally:

```bash
npm i -g mintlify
```

## Running the Documentation Server

To start the development server and preview the documentation locally, run the following command in the `docs` directory (or root if configured):

```bash
cd docs
mintlify dev
```

The documentation should now be available at `http://localhost:3000`.

## Project Structure

- `docs/`: Contains the Mintlify documentation files (`.mdx` and `mint.json`).
- `lambda_function.py`: The Python Lambda function code.
- `template.yaml`: AWS SAM template (if applicable).
