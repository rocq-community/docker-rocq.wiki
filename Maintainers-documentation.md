## How to locally test a docker-rocq PR

- Update the `images.yml` file
- Run `./external/docker-keeper/keeper.py write-artifacts`
- Inspect the `generated/*` files

## How to install missing PyPI dependencies on macOS

If one get the `ModuleNotFoundError: No module named 'requests':

```sh
cd .../docker-rocq
python3 -m venv ./venv
source ./venv/bin/activate
python3 -m pip install --no-cache-dir --upgrade pip
python3 -m pip install --no-cache-dir -r external/docker-keeper/requirements.txt
```