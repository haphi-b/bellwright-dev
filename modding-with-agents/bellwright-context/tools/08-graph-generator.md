# 08 Graph generator

## Goal

Write Blueprint graphs as **paste text** (the T3D text the editor puts on the clipboard when
you copy nodes), generated from a script, so a mod's logic lives in readable, diffable code.
The person pastes it into the Blueprint (procedure below), or the remote paste does it
(`remote-execution/03`).

## Needs

Standard library only (`uuid` for GUIDs). A way to put text on the clipboard (on Windows
PowerShell's `Set-Clipboard`, with **CRLF** line ends, as the editor writes them).

## Method

**Learn the format from the editor, not from memory.** Build one example of each node kind by
hand in a scratch Blueprint, select it, Ctrl+C, and paste into a text file. Your generator
must produce the same text. Keep these samples next to the generator.

**Structure of the text:** one block per node.

```text
Begin Object Class=/Script/BlueprintGraph.K2Node_CallFunction Name="K2Node_CallFunction_3"
   FunctionReference=(MemberParent="/Script/CoreUObject.Class'/Script/Engine.KismetSystemLibrary'",MemberName="PrintString")
   NodePosX=400
   NodePosY=0
   NodeGuid=<32 hex>
   CustomProperties Pin (PinId=<32 hex>,PinName="execute",PinType.PinCategory="exec",...,LinkedTo=(K2Node_CustomEvent_0 <PinId>,),PersistentGuid=00000000000000000000000000000000,bHidden=False,...)
   CustomProperties Pin (...)
End Object
```

- Node names must be unique within the paste (`<Kind>_<n>`); GUIDs fresh per run.
- A link is written on **both** pins: each side's `LinkedTo=(<other node name> <other pin id>,)`.
- Pin types: `PinCategory` exec, bool, byte, int, real (with `PinSubCategory` float or
  double), string, text, name, object, class, softobject, struct, interface, delegate;
  `PinSubCategoryObject` names the class, struct or enum
  (`"/Script/CoreUObject.Class'/Script/Engine.Actor'"`,
  `"/Script/CoreUObject.ScriptStruct'/Script/...'"`, `"/Script/CoreUObject.Enum'/Script/...'"`;
  Blueprint classes as `"/Script/Engine.BlueprintGeneratedClass'/Game/...X.X_C'"`, widget
  Blueprints as `"/Script/UMGEditor.WidgetBlueprintGeneratedClass'/Game/...X.X_C'"`);
  `ContainerType=Array` for arrays, `bIsReference`, `bIsConst`.
- Defaults: `DefaultValue="..."`, `DefaultObject="..."`, `DefaultTextValue=INVTEXT("...")`.

**Node kinds you will need** (copy each from the editor once):

| Kind | Key lines |
|---|---|
| Function call | `K2Node_CallFunction`, `FunctionReference=(MemberParent=<class>,MemberName="F")`; static library calls have a hidden `self` pin with `DefaultObject="<pkg>.Default__<Class>"`; `bIsPureFunc=True` for pure calls (no exec pins); a `WorldContextObject` hidden pin where the function takes one |
| Call on an object | the same with a visible `self` pin linked to the object |
| Call of an own custom event | `FunctionReference=(MemberName="E",MemberGuid=<event's NodeGuid>,bSelfContext=True)` |
| Overridden event | `K2Node_Event`, `EventReference=(MemberParent=<class>,MemberName="ReceiveBeginPlay")`, `bOverrideFunction=True` |
| Custom event | `K2Node_CustomEvent`, `CustomFunctionName="E"`; parameters as output pins **and** `CustomProperties UserDefinedPin (PinName=...,PinType=(...),DesiredPinDirection=EGPD_Output)` lines |
| Variable get/set | `K2Node_VariableGet` / `K2Node_VariableSet`, `VariableReference=(MemberName="V",bSelfContext=True)`; a set has an `Output_Get` pin |
| Branch | `K2Node_IfThenElse`: execute, Condition, then, else |
| ForEach | `K2Node_MacroInstance` with `MacroGraphReference=(MacroGraph=".../StandardMacros:ForEachLoop'",GraphBlueprint=...,GraphGuid=<the macro's GUID>)` and `ResolvedWildcardType=(...)`; take the GUID from a copied sample |
| Array functions | `K2Node_CallArrayFunction` for the wildcard `KismetArrayLibrary.Array_*` only |
| Cast | `K2Node_DynamicCast` with `TargetType=<class>`, exec version (pure casts do not paste) |
| Create widget | `/Script/UMGEditor.K2Node_CreateWidget` with Class, OwningPlayer, ReturnValue |
| Add component | `K2Node_AddComponentByClass` (a plain call is dropped) |
| Bind an event to a dispatcher | `K2Node_AddDelegate`, `DelegateReference=(MemberParent=<class>,MemberName="OnClicked")`, the delegate pin's `PinSubCategoryMemberReference` names the signature |
| Comment box | `/Script/UnrealEd.EdGraphNode_Comment` with position, size, colour, `NodeComment`, and **both** `bCommentBubbleVisible_InDetailsPanel=False` and `bCommentBubbleVisible=False` (no bubble when zoomed out) |

**Checks the generator runs before writing** (each one caught a real bug):
- an exec output linked to more than one node (the editor refuses to compile it);
- a node whose exec input nothing leads to (it never runs, and the editor compiles it
  silently), unless it is marked as wired by hand;
- comment text clean (no names, dates, "our"/"my": assets get handed out);
- the right pin defaults in the text (bools and enums wired from literal nodes instead).

**Pasting by hand** (tell the person exactly this, per Blueprint, in paste order: callees
first):
1. Open the Blueprint's graph, Ctrl+A, Delete.
2. Ctrl+V. If the "function references could not be resolved" window opens: **Do Nothing**.
3. Right-click the graph background: **Refresh All Nodes**.
4. Compile, then Save.
Several Blueprints in one batch; the person says "done" once at the end, then the agent checks
the log (`01`) and deploys (`02`).

## Pitfalls

All the silent paste failures in `LEARNINGS.md` section 3 apply. The most expensive ones:
- A call to a custom event of another Blueprint that does not exist yet is dropped: order the
  pastes callee first, and paste callers again after their callee was re-pasted.
- Typed `false` on bool pins and enum defaults in Make Struct nodes can be lost: wire literals.
- Get Actor Of Class and Does Save Game Exist have exec pins here.
- Generate `"` inside defaults as `\"` and check `\n` handling.
- Lay nodes out roughly (x by step, y by branch): unreadable graphs are hard for the person to
  check.

## Done when

- A generated graph pastes without the Fix Self Context window (or with it, answered Do
  Nothing), compiles with no `[Compiler]` errors, and behaves in game as designed.
- Re-generating without changes yields text that pastes to the same graph (only GUIDs differ).
- Optional, with remote execution: an export of the pasted graph matches the generated text
  node for node (`remote-execution/02`).
