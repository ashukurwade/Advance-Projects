# Color Name to RGB Generator Using Keras

This project uses a deep learning model built with Keras to generate RGB color values from arbitrary color names. The model learns the relationship between character-level color names and their corresponding RGB values from a labeled dataset.

## Project Overview

- Tokenizes color names character-wise with one-hot encoding.
- Uses a stacked LSTM model to capture sequential patterns in color names.
- Predicts normalized RGB values which are then scaled to standard [0,255].
- Visualizes predicted colors with matplotlib.

## Dataset

`colors.csv` contains the dataset with color names and their RGB values. It has no header row but columns in this order:
- `color_id` (string)
- `color_name` (string)
- `hex` (string)
- `red` (integer 0-255)
- `green` (integer 0-255)
- `blue` (integer 0-255)

## Setup Instructions

1. Clone this repo or download the files.

2. Install required Python packages:

3. Place `colors.csv` in the project root directory.

## Running the Model

1. Load and preprocess data:
- Assign headers manually to CSV.
- Tokenize color names at character level.
- Pad sequences to fixed length.
- One-hot encode input sequences.
- Normalize RGB outputs.

2. Build and compile the Keras model with stacked LSTM layers.

3. Train the model:

4. Generate RGB predictions from color names with the `predict()` function.

## Example Predictions

predict("tensorflow orange")
predict("forest")
predict("keras red")

## Customize

- Change LSTM layers or units for experimentation.
- Increase epochs for better convergence.
- Use your own dataset of color names and RGB tuples.

## License

MIT License - feel free to reuse and modify!

## Contact

For questions or collaboration, reach out to me on LinkedIn or GitHub.

---

This project demonstrates character-level sequence modeling for regression tasks using Keras and serves as a creative way to explore deep learning for text-to-color conversion.
