If this is your first time running od2_img_md, follow these steps.

## Setup to Use Program
1. Install [Python](https://www.python.org/downloads/) if you don't have it
2. Create a [Virtual Environment](https://docs.python.org/3/library/venv.html) (Optional but recommended)
   - Run `python -m venv venv`in terminal if you want to skip reading the above guide
   - You can use conda or any other venv setup you prefer instead of this too
3. Run `pip install -r requirements.txt` (Required)
   - If this isn't working, you may want to run `python -m pip install -r requirements.txt` instead to make sure the packages install in the venv

## Setup to Generate Alt Text With AI (Optional)
1. Follow steps 1-3 above
2. Install [Ollama](https://ollama.com/)
3. Pull the relevant model with ollama
   - In `config.py` you can select the model you want to use by uncommenting it. Whichever you uncomment is the model you'll use. If you're using the API instead of running locally, make sure CLOUD_MODEL = True. If you're running locally set it to False.
   - Run `ollama pull [model name]`, copying the model name from the MODEL variable with no quotes
4. Ensure the Ollama app is running when you run `generate_captions.py`. On Mac and Windows running just means it's open in the background -- you don't have to click anything in the app. On Linux or if you have Ollama through terminal rather than as an app this may require using the serve command.

## Setting Up the API (Optional)
If you want to use the Ollama API to run a model on the cloud, you'll have to do extra setup. After finishing the above steps (including the optional ones, which you need for this part):
1. Make an [Ollama](https://ollama.com) account if you don't have one.
2. Create an [API Key](https://ollama.com/settings/keys) and copy it.
3. Copy `env-example` in the repo files and rename it to `.env`.
4. Paste your API key inside the quotes in `.env`.