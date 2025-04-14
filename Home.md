Welcome to the LLM_app_huggingface wiki!


# High level approach for development and deployment of model and API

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

## Deployment

1. Dockerfile and Docker Compose files defined and tested to build images and run the API in containers.
   * Secrets must be passed using the `secrets mount` and not as environment or `build-args` parameters.

2. Github Actions used to **Build and Test** the code
   * Workflow without Docker: custom code to build and test
   * Workflow with Docker: custom code to test and build a Docker image and pushing it to `ghcr.io`; followed by pulling the image and testing it in a container.
   * Environment: `production` environment created.
