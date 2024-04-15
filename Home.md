# Codestract: Intelligent Codebase Context Extraction

## Overview

Codestract is a command-line tool designed to intelligently extract and consolidate text-based files from your codebase into a comprehensible context file. This powerful tool is tailored for developers working with Large Language Models (LLMs), enabling them to efficiently prepare their codebase for analysis, fine-tuning, or integration with LLMs.

## Key Features

- **Recursive Directory Traversal**: Codestract seamlessly traverses through all subdirectories within a specified directory, ensuring that no file is overlooked during the context extraction process.

- **Intelligent File Filtering**: The tool automatically excludes specified files, such as `main.py` and output files, from processing. Additionally, it filters out image files based on their extensions (e.g., `.jpg`, `.png`), focusing solely on extracting text-based content.

- **Timestamp-based Output Files**: Each time the script is executed, a new output file with a timestamp is generated and saved in the `context-out` folder, ensuring organized and easily referenceable context files.

- **Project Structure Summary**: Codestract generates a comprehensive summary of the project structure, including directories and files, and inserts it at the top of each exported context file, providing valuable context.

- **Encoding Support**: The script supports various file encodings, ensuring compatibility with a wide range of files and enabling seamless integration with diverse codebases.

- **Flexible Configuration**: CodexTract can be customized through command-line arguments and configuration files, allowing users to specify options such as the directory, output directory, excluded files, file encoding, and logging settings.

- **Detailed Logging**: The tool provides comprehensive logging to both the console and a log file, facilitating monitoring and debugging of the execution process.

## Getting Started

To get started with Codestract, follow these simple steps:

1. **Install Python**: Ensure that Python 3.8 or higher is installed on your system.
2. **Clone the Repository**: Clone the Codestract repository from GitHub using `git clone https://github.com/rishavkundu/codestract.git`.
3. **Navigate to the Project Directory**: Change your current working directory to the cloned repository using `cd codestract`.
4. **Run the Script**: Execute the script by running `python3 main.py` in your terminal.

For more detailed instructions, including command-line arguments, configuration options, and advanced usage, please refer to the [README.md](https://github.com/rishavkundu/codestract/blob/main/README.md) file.

## Roadmap

Codestract is an active project with exciting plans for future improvements, including:

- **GUI Implementation**: Enhancing user interaction and providing a more user-friendly experience through a graphical user interface (GUI).
- **Support for Additional File Types**: Expanding the types of files that can be processed, allowing for a more comprehensive codebase context extraction.

## Contributing

Contributions to Codestract are warmly welcomed! If you have any ideas, suggestions, or bug reports, please open an issue or submit a pull request on the [GitHub repository](https://github.com/rishavkundu/codestract-content-tool). Together, we can make CodexTract even more powerful and versatile.

## License

This project is licensed under the [MIT License](https://github.com/rishavkundu/codestract-content-tool/blob/main/LICENSE), ensuring that it remains open-source and accessible to the community.