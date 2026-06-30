
**Steps:**

```sh
cd /Users/nipunshah/Code/zenoti/temp2/hyperconnect
graphify hook uninstall

# cleanup leaked artifacts at repo root
rm -rf graphify-out
echo "graphify-out/" >> .gitignore
```

**Manual cycle:**

```sh
cd /Users/nipunshah/Code/zenoti/temp2/hyperconnect/HyperConnect
graphify update .       # after edits / before querying graph
graphify .              # weekly-ish, refresh semantic LLM layer
```