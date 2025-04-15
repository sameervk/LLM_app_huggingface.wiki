Welcome to the wiki!


# High level approach for development and deployment of model using API and on HuggingFace Space

## Development

1. `uv`: for python package management
    * `uvx`: for linting and formatting. See `makefile` in `api` folder
    * Separate `venv` used for API (`api`) and model development (`RnD`) contained in respective folders. A single `venv` in root repository should suffice.

2. `transformers`: for tokenization
    * `gpt2`: tokenization model used.

3. `torch+cuda`: for dataloaders, LLM model development and training.
    * Supporting packages: `torchmetrics` and `torchinfo`

4. `mlflow`: for experiments and MLOps.
    * When saving the model, the pytorch model class used must also be saved.
    * This was done by packaging (`.whl` file) the model class and its dependencies by running the command `python -m build` in the root folder containing the `pyproject.toml`.
    * The built package was then passed to the `code_paths` and `pip_requirements` arguments when logging the model in mlflow.

5. `fastapi`: for backend api server.
    * When the server starts, the model parameters are downloaded from the saved mlflow's `mlartifacts` and a model object is built using the saved `.whl` model package, which is added to the virtual environment.

## Deployment: Docker

1. Dockerfile and Docker Compose files defined and tested to build images and run the API in containers.
   * Secrets must be passed using the `secrets mount` and not as environment or `build-args` parameters.

2. Github Actions used to **Build and Test** the code
   * Workflow without Docker: custom code to build and test
   * Workflow with Docker: custom code to test and build a Docker image and pushing it to `ghcr.io`; followed by pulling the image and testing it in a container.
   * Environment: `production` environment created.

## Deployment: HuggingFace Gradio Space

1. First set up ssh login by adding the SSH key to HF Space in the Profile Settings.
2. Create a repo on HF Gradio Space.
3. Then add the Spaces app as an additional remote to the github repo:
   * `git remote add space https://huggingface.co/spaces/HF_USERNAME/SPACE_NAME`
   * Ideally the github remote and space remote must have the same local repo.
   * However, in this case, given the complexity of the project, the above command was executed inside the root github repo.
   * This created a git space repo inside a github repo.
   * CD into the space repo and do `git pull origin main`: the standard git operating procedures apply.
4. A new `uv` environment was set up to manage dependencies.
   * NOTE: HF Space requires `requirements.txt`.
5. In `RnD` directory, a python script `hf_hub_push_model.py` downloads the production model and the LLM config, and pushes the model to HF hub creating a `Model` on HF Hub.
   * A new GPT model class - `GPT2HF` - was written extending the class to `PyTorchModelHubMixin` so that this model can be published to HF Hub.
   * An instance of `GPT2HF` is initiated and updated with the weights of the production model before pushing to HF Hub along with the `llm_config`.
6. Back in the **Gradio** App directory (`GPT2_Arch_TestApp`), `app.py` downloads the `config.json`, creates an instance of `GPT2HF` using the data from `config.json` and updates its weights using the standard `.from_pretrained` method specifying the uploaded model: `SPACE_USER_NAME/MODEL_NAME`.
   * Access token is required to download the model and corresponding files from the HUB.
   * In the local machine, access token is set in `.env` file. On the web app, set is as a `secret` in the Settings of the app.



