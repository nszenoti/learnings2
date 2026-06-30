
Github - Host the code (entire code base)

Github Actions - facilitate the execution of diff steps in pipeline
	- provide resources (ie runtime, environment) but often limited
	- So if its heavy task then lift out to somewhere in cloud in the script 
		- ie script should not perform task at its core but get it done elsewhere ie cloud providers
		- this way script itself wont need much resources just async operation to wait
		- which this Github Actions can provide enough resoyrces for

HF
- Host final app (ie StreamLit or Gradio or Docker (customized requriement of runtime))
- So code for frontend, backend must lie in HF space (atleast frontend)

que arise
- Where does version controlling of frontend code happens ?
	- Github or HF
	- If Guthub then do we need to build actions to sync code toHF everytime there is any push to Github code for Frontend app ??

---

## IMP

HF
- Version Control for Specifics of ML model (ie dataset, model artifacts, app)

Github
 - Version control for entire codebase (ie source of inspiration of HF - VCS code !!)
 - Github actions take this codebase as inp and output things that needs to be vcs from ML model perspective

Github (CodeBase Entire)
  -> Github Actions 
        -> HF (ML Specific Versionable Code things (ie Datasets, Model Artifacts, App, etc ...))