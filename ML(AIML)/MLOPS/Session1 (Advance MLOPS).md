
### ML Archi 

- Train on multiple models (2 or 3) + Tuned !!

ML -> Data Collection to training
Deployment -> API and Frontend (Accessebility)

### 1. Data Drifts

- Change in nature of Data (ie distb of data)
- backend model may never seen new data
	- suffers ie good custmoer get loss because of this

### 2. Model Performance Drift

**External Factors Influence Nature**
- dynamic factors
- model trained maybe snapshot of historicak data, ie it doesnt adapt or changes dynamically

### 3. Traditional Manual ML Management

#### Pipeline

1. Prepare Data
2. Train Model
3. Deployment

Data changes and model performance changes are not tracked properly
Manual exec can be tedious/problematic

> Hence process aint sustainable, Hence it's about operations along with AI/ML


**The core problem is not technical performance, but operations sustainability**

We need
- modularity amongst diff components of ML
- can easily switch things around
- track and logs the things and perf seamlessly

MLOPS
- Operationalize ML (ie trained models)

Diff Stages in MLOPs

1. Prep
2. Train/Tune -> Evaluate
3. Deploy & Serve 
4. Monitor

Monitor Stage
	is the stage where we check for data drift, model perf drip, external factor influence, etc...

It's kinda Cycle

where if something noticable observed in Monotor Stage
then it's passed to Prep stage again as feedback to initiate or imprive model !

---

## Pipeline

- System that define MLOPs (ie systematic process)
- Pipeline = System = Protocol !
- Eg Github actions helps to achieve sequqnrital exec from start to end wo worrying us about each step manually
- Every step's inp/output are tracked (ie stoed/cached) somewhere
- Best Model -> Artifacts 
- Logs for each stage
- Errors reporting and catching

#### Utilities 
- Code Readability - comments, docstrings, flowchart 
- Collaboration - VCS (ie Git)

---
## DevOps

- Software is optimized (frontend + backend)
- Points to consider
	- concurrent users
	- response time / latency
- performance drift (checking)

plan > code > build > test > release > deploy > operate > monitor

DevOps vs MLOps

Code only - Devops
Code + data + model + hyperparams - MlOps

MLOps is intial aspect (ie managing ML model delivery)
DevOps is later aspect (ie taking app to prod)

---
## Practical

Github Actions vs HF vs Github Roles

Github will host our code

Github Actions will execute it 
 - our code will store the things in HF (spaces/repos)

Now How Github Actions runs python code
- Github provides access to VM where we can execute code for free
- it will provide linux based runtime/computation
- we can configure steps (ie dependency of steps)f


We upload joblib to hugging face repo (ie model repo)

NOTE:

HF role in entire MLOPS pipeline building is just hoster and storer
- It stores datasets and artifacts
- It host final app (ie kinda frontend)

Rest all code is versioned on github 
- even frontend code can be versioned on github
- whenever there is changes we can trigger 1 action to sync changes of app (ie ftrontend only) to HF space, as HF space needs final app code in its space to host and run the app !

Github actions
- run the scripts (of pipeline) in its own resources/computation/environment
- it orchestrates the flow between steps scripts
- HF has nothing to do with preprocessing, training, modeling, etc..
- All onus on actions
- Hg just stores those things, that's it & that too done via scrpt which actions run sequqntially

> huggingface_hub library provide apis to access dataset, models, etc.. seamlessly for ML workflows

Necessary packages needed for model preprocessing, training, ... will be installed on Virtual Machine on Github itself (not HF !!)
HF will only care anout installing packages needed to run the final app (ie gradio/streamlit app) py file !


#### Remember 

So basically you need 2 requirements.txt file

1) for your github actions steps (ie the compute space provided by github will use to install packages needed to run the step)
2) second needed for HF that will hold only depednency for final frontend app.py to run, which will be used by HF space runtime (ie Docker) to prepare env for frontend to be hosted and run !

To put an **analogy**

HF is github for ML-model (artifacts)
- ie things needed for ML model to work (ie ML model components)

Gitbub is original VCS for entire code base (regardless ML)