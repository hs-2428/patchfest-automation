# How to Run Scripts

## Prerequisites
- Required software (Python, Node, Bash, Docker, etc.)
- Environment variables that must be set.

## Creating New Scripts

To create a new automation script, use the provided template:

1. Copy `templates/automation_script_template.py` to `scripts/your_script_name.py`
2. Customize the argument parser, logging, and main logic as needed
3. Test your script following the guidelines below

The template includes:
- Command-line argument parsing with `argparse`
- Logging setup for info and error messages
- Sample `main()` function structure
- Error handling examples

## Script Directory Structure
- Overview of /scripts/* and what each script does.

## Running Scripts

### Running Shell Scripts
./scripts/script_name.sh

### Running Python Scripts
python scripts/script_name.py --options

### Running Node Scripts
npm run script_name



## Passing Arguments
- Examples of using flags or parameters.

## Environment Setup
- How to configure environment variables or .env files.

## Troubleshooting
- Common errors and fixes.

## Examples
- Practical examples of typical script runs.

