# AI House Price Estimator

## Project Overview
The AI House Price Estimator is a machine learning application designed to estimate house prices in King County, Washington. The application combines linear regression models with a conversational AI agent to help homebuyers and sellers make more informed decisions.

## Features
- Detailed house price predictions using 16 property characteristics.
- Quick house price predictions based solely on the number of bedrooms.
- Conversational AI agent powered by Google Gemini.
- Customized Zillow search links based on location, budget, bedrooms, and bathrooms.
- Interactive user interface developed using Gradio.

## Dataset
The project uses the King County House Sales dataset, which contains 21,613 observations and 21 original variables, including house prices, square footage, bedrooms, bathrooms, location, and other property characteristics. The dataset is included in this GitHub repository and is automatically loaded into the notebook, eliminating the need for users to manually upload the CSV file.

## Machine Learning Models
Two linear regression models were developed:
- A detailed prediction model using 16 property characteristics.
- A simplified prediction model using only the number of bedrooms.

Model performance is evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).
## Model Performance

Both linear regression models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

| Evaluation Metric | Detailed Model | Bedroom-Only Model |
|---|---:|---:|
| MAE | $143,194.09 | $226,315.74 |
| RMSE | $228,675.32 | $370,014.60 |
| R² | 0.6541 | 0.0944 |

The detailed model explains approximately 65.41% of the variation in house prices, while the bedroom-only model explains approximately 9.44%. These results demonstrate the importance of incorporating multiple property characteristics when predicting house prices. Although the bedroom-only model provides a quicker estimate, the detailed model provides more accurate predictions.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Gemini API
- Gradio
- Google Colab
- GitHub

## How to Run the Project
1. Open the HousePriceEstimator.ipynb notebook in Google Colab.
2. Install the required Python packages using the installation cells.
3. Obtain a Gemini API key through Google AI Studio.
4. Add the API key to Colab Secrets under the name GEMINI_API_KEY and enable notebook access.
5. Run the data preparation and model training cells.
6. Run the prediction functions, Zillow search function, and AI agent configuration cells.
7. Run the Gradio interface cell.
8. Open the generated Gradio link to interact with the application.

## Project Limitations
- The models are trained on historical housing data from King County, Washington.
- Predictions are estimates and may not reflect current market conditions.
- The bedroom-only model considers fewer factors that influence house prices.
- Zillow search results depend on Zillow's available listings and URL filtering functionality.
- The Gradio interface requires an active Colab session.

## Future Improvements
- Incorporate more recent housing data.
- Expand predictions to additional geographic locations.
- Improve model accuracy through additional machine learning techniques.
- Treat ZIP codes as categorical variables through one-hot encoding.
- Permanently host the user interface independently of Google Colab.
