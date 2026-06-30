k
### Challanges & Robust requirement 

- Test Significance / Coverage
- Unintended mistakes in code (unnoticed)

Diff Environment
- Production
- Test
- Dev
Hence diff api keys and env variables likewise 
Diff api keys for llms

- Some bugs we discovered in prod env only !!
- Sometimes forget updating config file may cause error!

1. Rollback Strategy Misses for new model -> Old Model ! 
2. Missing History of Tuned models
3. No track of perf improvement or which param led to what  

So Seamless Integration & Deployment
- is not only going from deployment to prod
- but handle all above efficiently
- ensuring dev and test env replicate closely prod env for maintaining perofrmance and realiability

### CI/CD 

1. automated build system
2. automated test system
3. feedback loop (alert for anything break (potentially goes wrong))
4. Continuous merge mechanism (collab betwen multiple teams seamless)
5. Staging env (equivalent to prod but not prod)
6. Rollbacks (ie automated way to go back)
7. Save and collect various metrics during learning rate to get best combination for fruitful results (Experimentation Tracking)

We need dynamic MLOps soln 
- where we can dynamically integratek new changes seamlessly
- Automated build, test and deployment  <- CI/CD -> Ship code fastlt/reliably

### CI

- common repo
- testing is integrated in commit process
- post that trigger build process
- frequent sync to common repo (inorder to avoid diverged or stale branch)
- Automated build, Automated Test and Continuous Feedback Mechanism

### CD

- automated test 
- deploy app to prod
- tested and ready but require approval (defines CD)
- 

Continuous Delivery
- small pieces at time
- hence test small chunks efficiently
- stage ground act as middleware to test before app goes live

Infra as code
- Ensures consistency across diff stages
- easier to replicate environment

Rollback
Release automation
- automatically deploy from your repo to hosting service
	(github -> HF-Spaces)
- Once test in staging passes, without approval do full release to hosting service (ie full release automation)

### CI + CD

Delivery
- Packaging step means minifying model to joblib format for an example

Trigger automate approve changes once model is ready for deployment after CI stage (ie delivery)
Post which it will be taken to prod as part of CD and then monitored as well

Delivery -> Deployment is CI/CD pipeline

- CI/CD pipleine automates the entire process from code integration to deploymentm with build-in checks for quality (testing, linting, etc ) & perofrmance
- CI - tests, train, evaluate, validate
- CD - Deploy to prod, observe, rollback

### ML Flow

Experiment Tracking
manage model files

enables tracking and management of artifacts generated during training and evaluation

Problem
- If we dont track or log then we wont have history, hence every new training seems new baseline rather than extending earlier one !
So it is important to track experiments and decisions that lead to best model in production

So think this way
- we train numerours model in our experiment
- then to track such trials, we can use MLFlow
- MlFlow is something like a Custom Logger made available for ML-task tracking !!

> It's not just abt best model we pick, but also rationale and association behind it !

Experiment tracking helps us to take scientific approach to train ML model and get reliable ML impl

Features
- tracking
- lgging hyper param, metrics
- model registry
- meta info of model training step can be packed here 

It's not only choosing best models
but association also that led to this...

Preprocess stage 
	- if we remove duplicate, we then check if does impact distb of original (ie shift the data or what ?)

Over time best model picked among others may degrade
How can we track experiment leading to best model
or diagnosis for this (ie find potential issue and go with diff model) ?

System needed & exisiting issue ?
- we need to track results of other candidate models too ... !
- team dont store HyperParam History
	- problem in finding baseline model and better model
- lack of documentation for respective model
	- why we choose particular model
- hence we need log record for each experiment we do 

Choosing best model != robust experimenation lifecycle
- maybe this best may perofrm worst after a month
- then we need second best quickly to offer continuois delivery in small gap

For Test
- we can leverage Gen-AI/ LLM to write or take out test cases

MlFlow runs on local machine as server ans watches ...
If you wanna track the things we can use ngrok to sync or transfer things logged/tracked locally to cloud (ie for visualization)
We need to keep binding between ngrok and mlflow via publick link from ngrok