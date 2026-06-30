
**What lives inside conda:**

```
anaconda3/
├── envs/          ← 🔴 MOST IMP - your isolated environments
├── pkgs/          ← cache (ignorable, auto-redownloads)
├── lib/           ← base python libraries
├── bin/           ← conda, python executables
└── base env       ← 🔴 IMP - default environment
```

---

**The 3 things that matter:**

### 1️⃣ Environments (`envs/`)

Each project usually has its own env with specific Python version + packages

```bash
conda env list
# base        *  /anaconda3
# ml_project     /anaconda3/envs/ml_project
# web_app        /anaconda3/envs/web_app
```

### 2️⃣ Packages inside each env

Each env has its own isolated packages

```bash
# conda packages
conda list -n myenv

# pip packages inside that env
conda run -n myenv pip freeze
```

### 3️⃣ Python version per env

Critical — different projects need different Python versions

```bash
conda env list --json
```

---

**The FULL backup command flow:**

```bash
# 1. Export every env at once (loop)
for env in $(conda env list | grep -v "^#" | awk '{print $1}'); do
    conda env export -n $env > ~/OneDrive/conda_env_$env.yml
    echo "✅ Exported $env"
done

# 2. Pip packages per env
for env in $(conda env list | grep -v "^#" | awk '{print $1}'); do
    conda run -n $env pip freeze > ~/OneDrive/pip_$env.txt
    echo "✅ Pip exported $env"
done
```

---

**On new system — restore everything:**

```bash
# 1. Install fresh anaconda

# 2. Restore all envs
for file in ~/OneDrive/conda_env_*.yml; do
    conda env create -f $file
    echo "✅ Restored $file"
done

# 3. Restore pip packages per env
for env in $(conda env list | grep -v "^#" | awk '{print $1}'); do
    conda run -n $env pip install -r ~/OneDrive/pip_$env.txt
done
```

---

**Summary of what to always backup:**

|What|Why|How|
|---|---|---|
|`conda_env_*.yml`|Python version + conda packages per env|`conda env export`|
|`pip_*.txt`|pip-only packages per env|`pip freeze`|
|`~/.zshrc`|your aliases, PATH, config|`cp ~/.zshrc ~/OneDrive/`|
|`~/.condarc`|conda preferences/channels|`cp ~/.condarc ~/OneDrive/`|

Just these **4 things** = 100% reproducible setup on any machine! 🎯