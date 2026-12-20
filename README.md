# Assessment Submission for Module Computational Theory

This repository contains my submission for the Computational Theory module. This project implements the SHA-256 hashing algorithm in Python using a single Jupyter Notebook. It follows the Secure Hash Standard FIPS PUB 180-4.

## Quick Look

1. You can click on `problems.ipnb` in the repository to view the notebook directly on GitHub.
2. You can also open the notebook using [Google Colab.](https://colab.research.google.com/)
3. The Notebook can be downloaded and run locally using Jupyter Notebook.

## Technologies Used

- Python 3.14.2 - Main programming language.
- NumPy 2.5.5 - Used for 32-bit unsigned integer operations.
- Jupyter Notebook - Used to implement, explain and test the algorithm.
- `hashlib` - Used to verify the generated SHA-256 hashes against Python's build in implementation. 

## Running the Notebook

### Google Colab
1. Open [Google Colab.](https://colab.research.google.com/)
2. Select file -> Upload notebook.
3. Upload `problems.ipynb`.
4. Run the following command in a code cell:
   ```bash 
   !pip install numpy
   ```
5. Select Runtime -> Run all to execute the notebook

### Running Locally

1. Ensure you have [Python](https://www.python.org/) installed. An easy way to get Python is to use [uv](https://docs.astral.sh/uv/)

2. Clone or download this repository.

3. Open a terminal in the project directory.

4. Install the dependencies:
  ```bash
  pip insatll -r requirements.txt
  ```
5. Start Jupyter Notebook:
  ```bash
  jupyter notebook
  ```
6. Open `problems.ipynb` and select run All

## Project Structure

The assignment is divided into six problems:

| Problem | Description |
|---|---|
|Problem 1| Representing SHA-256 data |
|Problem 2| Implementing SHA-256 bitwise operations |
|Problem 3| Generating the SHA-256 constants |
|Problem 4| Message padding and parsing into 512 bit blocks |
|Problem 5| Implementation of the SHA-256 compression function |
|Problem 6| Combining all components into a complete SHA-256 implemenation|

## Tested Environment
- Python: 3.14.2
- NumPy: 2.5.5
- Editors/Environment: GitHub Codespaces and Visual Studio Code.

## Dependencies
The project requires the following Python package:

- **NumPy 2.5.5**

All required dependencies are listed in `requirements.txt` and can be installed using:

  ```bash
  pip install -r requirements.txt
  ```
  
## References
National Institute of Standards and Technology. FIPS PUB 180-4: Secure Hash Standard.

- [NIST FIPS PUB 180-4](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf)

## Author
**Tomasz Gorczyca**

GitHub [Tomasz Gorczyca Profile](https://github.com/TomaszGorczyca12)
