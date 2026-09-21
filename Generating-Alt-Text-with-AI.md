# What Is This?
You can automatically generate alt text through LLMs viewing your files. You just run `generate_alt_text.py` in your terminal and give the files and csv paths. It takes a small amount of configuration to choose which way you want to run the model. You can either make an Ollama account and have hundreds of free images to process weekly, or you can run it on your own computer. If you run it on your own computer, you will need solid specs for it to be high quality and fast enough -- probably at least 8GB of VRAM on a GPU, and 16GB of RAM.

Before trying these steps, make sure you've completed the [setup](https://github.com/briesenberg07/od2_img_md/wiki/Setup).

# Generating Alt Text Via Cloud Models
1. Make sure you've set your API key in `.env`, you've pulled the right model, and Ollama is running in the background (see setup).
2. In `config.py`, edit the prompt and model variables if needed and set cloud model to True. You must use the gemma4:31b model unless you have a paid plan.
4. Run `generate_alt_text.py` by entering `python generate_alt_text.py` in the terminal and enter your files and csv paths.
5. Your alt text is automatically added to the right field in alt_text.csv.

# Generating Alt Text Locally
1. Ensure that you've pulled the right model and that Ollama is running in the background (see setup).
2. In `config.py`, edit the prompt and model variables if needed and set cloud model to False. Make sure you have the hardware capacity if you're running a large model, or it will not work / take hours.
3. Run `generate_alt_text.py` by entering `python generate_alt_text.py` in the terminal and enter your files and csv paths.
4. Your alt text is automatically added to the right field in alt_text.csv.