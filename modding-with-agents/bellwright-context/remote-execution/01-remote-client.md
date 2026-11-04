# 01 Remote client

## Goal

`run <script.py>`: run a Python file inside the open Modkit, exactly as if the person had typed
`py "<script.py>"` in the Output Log, and print its output in the agent's shell. Also the base
for `02` to `04`: run generated code with parameters.

## Needs

The engine's own client module, `remote_execution.py`, shipped with the Modkit in
`<Modkit>\Engine\Plugins\Experimental\PythonScriptPlugin\Content\Python\` (add that folder to
`sys.path`). The global Python, nothing from pip. Remote execution enabled (`README.md`).

## Method

1. `r = remote_execution.RemoteExecution(); r.start()`.
2. Wait for `r.remote_nodes` to fill (poll every 0.1 s, up to **20 s**: 5 s was too short
   right after a big compile). None: the Modkit is not running or remote execution is off.
3. Pick the right node: each node's pong data has `engine_root` and `project_root`; keep the
   one that belongs to the Modkit folder (other Unreal editors on the machine answer too).
4. `r.open_command_connection(node["node_id"])`, then
   `res = r.run_command(<absolute path of the file>, unattended=True,
   exec_mode=remote_execution.MODE_EXEC_FILE)`, then `r.stop()` in a `finally`.
5. Print `o["output"]` for each entry of `res["output"]`; `res["success"]` false: print
   `res["result"]` (the error).
6. **Parameters:** write a temporary `.py` file that starts with `PARAMS = <repr of a dict>`
   followed by the code, and run that file.

## Pitfalls

- `MODE_EXEC_STATEMENT` takes **one** statement only: always run files.
- Output comes back as the script printed it; print short, parseable lines (`READY ...`,
  `ABORT: ...`, `saved: True`) and decide in the shell from those.
- `unattended=True` makes modal windows cancel themselves (see the crash rules): a script must
  never rely on a dialog.
- A setup script run remotely still logs to the Modkit log: read it with `../tools/01` after a
  run.

## Done when

- `run` on a script that prints the engine version returns that line.
- With the Modkit closed, the client says so within 20 s instead of hanging.
