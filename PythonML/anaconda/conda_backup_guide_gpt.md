
# Anaconda Environment Backup & Restore Guide

This guide focuses on the **cleanest, most portable approach**: backup environments, not the entire Anaconda installation.

---

# Why Not Backup Entire Anaconda?

Avoid copying:

```text
~/anaconda3
```

Reasons:

- Huge size (often 5–20+ GB)
    
- OS-specific
    
- Architecture-specific (Intel vs Apple Silicon)
    
- Contains caches and temporary files
    
- Can break when restored elsewhere
    

Instead, backup only the environments you care about.

---

# Step 1: List Existing Environments

```bash
conda env list
```

Example:

```text
base                  *  /Users/user/anaconda3
ml                       /Users/user/anaconda3/envs/ml
llm                      /Users/user/anaconda3/envs/llm
data-science             /Users/user/anaconda3/envs/data-science
```

---

# Step 2: Export Each Environment

## Recommended Export

For each environment:

```bash
conda activate ml

conda env export --no-builds > ml.yml
```

```bash
conda activate llm

conda env export --no-builds > llm.yml
```

Result:

```text
backup/
├── ml.yml
├── llm.yml
└── data-science.yml
```

### Why `--no-builds`?

Without it:

```yaml
numpy=2.3.1=py312h123456
```

With it:

```yaml
numpy=2.3.1
```

This makes restoration much more portable across machines.

---

# Step 3: Save Installed Environment Names

Optional but useful:

```bash
conda env list > env-list.txt
```

---

# Step 4: Backup Jupyter Assets

If applicable:

```bash
~/Documents/Jupyter
~/notebooks
```

or wherever your notebooks live.

These are not included in environment exports.

---

# Step 5: Backup Custom Conda Configuration

If present:

```bash
~/.condarc
```

Copy it:

```bash
cp ~/.condarc backup/
```

---

# Step 6: Save Backup Folder

Example:

```text
conda-backup/
├── env-list.txt
├── ml.yml
├── llm.yml
├── data-science.yml
└── .condarc
```

Store in:

- Git repository
    
- iCloud
    
- Google Drive
    
- External SSD
    

---

# Optional: Create One-Shot Backup Script

```bash
mkdir conda-backup

for env in $(conda env list | awk '{print $1}' | grep -v "^#"); do
    conda env export -n $env --no-builds > conda-backup/${env}.yml
done
```

---

# Fresh Machine Restore

---

## Step 1: Install Conda

Choose one:

### Lightweight (Recommended)

- Miniconda
    

or

- Micromamba
    

### Full Distribution

- Anaconda
    

---

## Step 2: Verify Installation

```bash
conda --version
```

---

## Step 3: Restore Environment

```bash
conda env create -f ml.yml
```

Example:

```bash
conda env create -f llm.yml
```

---

## Step 4: Activate

```bash
conda activate ml
```

---

## Step 5: Verify Packages

```bash
conda list
```

or

```bash
python -V
pip list
```

---

# Restoring Multiple Environments

```bash
for file in *.yml; do
    conda env create -f "$file"
done
```

---

# GPU / ML Projects

If environment contains:

- PyTorch
    
- TensorFlow
    
- CUDA
    

After restore verify:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

GPU drivers are **not** included in the backup.

They must be installed separately.

---

# Cleanup Before Backup

Can save several GB:

```bash
conda clean --all
```

Then export environments.

---

# Disaster Recovery Checklist

Before uninstalling Anaconda:

```text
✓ Export all environments (*.yml)
✓ Backup notebooks/projects
✓ Backup .condarc
✓ Store backup in cloud/git
✓ Test at least one restore
```

---

# Gold Standard Workflow (2026)

Whenever you make significant environment changes:

```bash
conda env export --no-builds > environment.yml
```

Commit alongside your project:

```text
project/
├── src/
├── notebooks/
├── environment.yml
└── README.md
```

Then any machine can recreate the exact setup with:

```bash
conda env create -f environment.yml
```

This is the most reliable, portable, and maintenance-friendly way to "snapshot" Anaconda environments without carrying around the entire Anaconda installation.