
# 1. Install uv
brew install uv

# 2. Let uv install its own Python versions
uv python install 3.14
uv python install 3.13

# 3. For any project, create a venv with specific version
cd myproject
uv venv --python 3.14
source .venv/bin/activate

# 4. Install packages
uv add requests numpy