# Modding with agents
I want to share how I mod with an AI agent.

AI agent helps me with these things:
- Get data about the game and what can be called from a mod
- Get data from the game that is not mod readable during run time but can be hard coded into the mod (this allows to recreate some icons, styles, buttons etc)
- Create super complex node logic
- Create lovely vanilla looking UIs for me
- I never worked with any game (3D) assets and don't plan to but I suppose that also has much potential
- Fixing cooking or compile errors or general issues with the Modkit

**Safety:**  
I treat the agent like a different person is working on that machine. It might break/brick the OS, delete everything or leak all data. This could even happen without any ill intent or any prompt injection hack: It's a coding setup and should be isolated from my personal and financial data. **Even more so nowadays!** Putting the AI dev environment into a virtual machine is not really feasible. But I'd strongly recommend against letting it run together with your private data on the machine. I have some exceptions: My GitHub, Steam and Google account. But all with no passwords stored on the machine

## Requirements
- Have an LLM (subscription). I mostly use Claude Opus 5.5 at "high". For my usage the smaller ~$20 subscription is enough. If you want to get another LLM go check https://artificialanalysis.ai/ to find a model and subscription with a similar intelligence index.
- Have a coding agent harness. I use Claude Code but there are coding agent harnesses from many providers that might be just as efficient. The agent must be able to run scripts, read and write files etc. Claude's auto-mode feels well checked to me and comes with all the needed AI tools. I didn't need to set anything up there.
- I let the agent run on the same computer that also has the game (for deploying and testing the mod). I let Claude run in auto mode because it's much faster but it writes code and works on your system files. This comes with a higher risk. Check again safety above (that warning is no joke).

**Prepare:**
- I have a fixed working folder with the following contents:
  - general context and agent memory files (my agent creates them for itself) about all learnings about how to use the Modkit. This could be its own folder.
  - A project folder for each specific mod where you keep all relevant stuff related to that mod only without the mod itself.
  - A folder for general helper tools for the agent to work with the Modkit (reading and writing to it).
- install:
  - Git for Windows
  - python 3.x
  - install the usually needed libs by running this `python -m pip install pefile==2024.8.26 capstone==5.0.9 numpy==2.5.2`
- If you want your agent being able to do things in the Modkit by itself: In `C:\Program Files\Epic Games\BellwrightModkit\Game\Config\DefaultEngine.ini` allow python remote execution by adding the two lines:
   ```ini
   [/Script/PythonScriptPlugin.PythonScriptPluginSettings] 
   bRemoteExecution=True
   ```

## Starting first time and using
So initially I "trained" my agent on the Modkit to get me data for Bellmaps. So I used it to extract data. Step by step we created several py scripts to interact with the Modkit.

This "guide" is intended for anyone not only coders. I want to give you something you can read as well, so I just provide the human readable context and instructions to your agents to re-create the python tools. Also these findings and context might actually be more helpful to your agent than just the code (although claude has a tendency to write comments like novels into the code).

Furthermore I assume you have the Modkit installed and a mod ready. It can be an empty mod.

### For the first setup session
1. Get the agent and create your working folder
2. Ask your agent to set up Git. At least locally. Or do it yourself and create a first commit to save the state.
3. Ask your agent to set up any form of memory or context in that folder or anywhere else. Each new session should load that memory so it knows what this project of yours is about.
4. Put the `bellwright-context` folder into your working folder and make a second commit. Let the agent read that folder and build the tools as described in the `bellwright-context\README.md`. Check that each tool is done before moving on.

### For subsequent sessions
1. Start the Modkit and load your mod. Start the agent in your work folder and let it load the relevant general memories about modding that you organized before.
2. Ask it about the mod you have open in Modkit. Ask it what that mod does. Ask if the agent is now able to change that mod technically or if something is missing. If so: try to fix that "together".
3. Tell the agent to create a project folder for the mod inside your working folder. Create a plan there about the changes you want to do. Also use the individual mod folder to store and save the scripts the agent will need to create in order to make the changes. So each mod needs a couple of files. Those should regularly be saved and committed in Git so you can revert to those earlier steps. Your agent should be able to help you with handling Git.
4. Let the agent create the needed changes. For me this usually is either user widgets or any logic nodes. The change steps often require some manual steps on your side. Even more if you don't have remote execution on. If you don't have it enabled you need to manually run python scripts that the agent created for you in the Modkit. Often this will create nodes that are stored in your PC clipboard and need to be pasted in a node graph.
5. Once done let the agent check if it can cook and deploy your mod by itself without using the ModManager. Usually that works better/faster and full cooks are not needed.