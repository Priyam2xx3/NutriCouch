# NutriCouch 🍽️

An AI-powered Nutrition Coach built using the Mistral Agents API and Gradio. NutriCouch allows users to log their meals naturally (including Indian/Hindi terminology like "paneer masala"), estimates the calorie content, logs the meal history, and even suggests a healthy follow-up meal accompanied by an AI-generated appetizing image.

## Workflow

1. **User Input:** The user describes their meal (e.g., "Chicken salad with olive oil dressing" or "Paneer Butter Masala") through the Gradio web interface.
2. **Calorie Estimation:** A web search agent (or a fallback estimation model) calculates the total calories in the described meal.
3. **Meal Logging:** A logger agent records the user's meal, estimated calories, and an automatic timestamp.
4. **Meal Suggestion:** Based on the consumed calories and the user's dietary preferences, the agent suggests a specific, healthy next meal.
5. **Image Generation:** A dedicated image generation agent creates an appetizing, realistic image of the suggested follow-up meal.

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Priyam2xx3/NutriCouch.git
   cd NutriCouch
   ```

2. **Set up a virtual environment (recommended):**
   ```bash
   # Using venv
   python -m venv mistral_env
   source mistral_env/bin/activate  # On Windows: mistral_env\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables:**
   Create a `.env` file in the root directory and add your Mistral API Key:
   ```env
   MISTRAL_API_KEY=your_mistral_api_key_here
   ```

5. **Run the App:**
   ```bash
   python app.py
   ```
   The Gradio interface will be available in your browser at `http://localhost:7860`.

## Deployment to Hugging Face Spaces (Recommended for Gradio)

While GitHub directly doesn't host Python backend apps, the easiest way to deploy this Gradio app for free is via **Hugging Face Spaces**.

1. Create a free account on [Hugging Face](https://huggingface.co/).
2. Create a new "Space", choose **Gradio** as the Space SDK.
3. In the "Settings" tab of your new Space, add your `MISTRAL_API_KEY` under **Variables and secrets**.
4. Push your GitHub repository files to the Hugging Face Space repository.
   - You can connect your GitHub directly or upload the files manually.
5. The App will build and run live directly on the Hugging Face platform!
