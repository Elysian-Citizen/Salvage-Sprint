# Week 1 evidence

Keep this short. Bullet points, a small table and one diagram or code trace are enough. This is your checkpoint record, not an extra report. Replace the prompts as you work.

Name: Jintian "Midas" Meng
Exact Unity version: 6000.3.26f1
Checkpoint commit / repository: 4c65cf9 - Initial Commit / https://github.com/Elysian-Citizen/Salvage-Sprint
Current stage and anything unfinished: Stage 0, everything atm

## Initial prediction

Three observations the rival needs, including one it might not have: Pickup Location, Depot Location, Navigable Surface. 

Seeing a pickup across a gap proves / does not prove reachability because: Visual detection does not prove reachability, because the agent's movement operates on the NavMesh, which can have gaps.

One question about NPC behaviour: Does it remember pickups it has seen previously but did not consider?

## One complete trace

Use one actual situation. Include the observation data, derived facts, selected task and reason, movement request/result, and how feedback affects a later decision. Identify the responsible code locations. A tiny state diagram can accompany this trace.

Situation: Pickup Retrieval

1. RivalBrain default task is explore
2. PickupSensor captures relevant pickup information as observation
3. Observation is processed in DecisionPolicy to generate AgentFacts
4. AgentFacts are then inferred to generate a decision
5. The decision is passed onto the navigator and sets the target destination
6. Navmesh Agent pathfinds towards the target destination
7. Upon pickup, the agent makes a new decision based on its isCarrying status
8. The agent returns back to depo, and drops off cargo
9. The agent continues exploring

## Scenario record

| Scenario | Predicted result | Observed result and short evidence / remaining issue |
|---|---|---|
| Normal loop and restart | traverses through all survey points | goes to pick up pickables |
| Carrying cargo | return to depot | return to depot |
| Hidden / remembered pickup | attempts to reach remembered pickup | picks up visible, sees hidded pickable on its way back but does not remember it, drops carried cargo at depot, goes back to explore until it sees hidden pickable and goes to pickup |
| Target taken | retargets nearest available pickup | retargets nearest pickup, and explores if no pickup is available nearby |
| Unreachable target | ignores target and tries to find something else | ignores the pickup for 6 seconds, explores instead |
| No usable pickup | explores the map | traverses through all survey points and concludes that no pickups exist |

Supplied test result, with any added tests identified: 22/22 passed
Live walkthrough checked by / recording link if used: https://drive.google.com/file/d/1hmrng4lnIxBcS7BioOAnshFkd004IA-i/view?usp=sharing

## One correction and one independent check

The original weakness and why it happened: 
What I changed and why it addresses the cause:
My counterexample or experiment: prediction, observed result, and one limitation:

## Collaboration and help

People I discussed or playtested with: Sam, Charlie, Simon, Theodora
Code, sources or substantive tools/AI assistance I used, and how I verified them: Used no AI, only small brain. Examined code, ran tests, changed map layouts and rebaked navmeshes.
If unfinished: what works, exact reproduction steps, and the help I need: Discussion with group and others help a lot, communication makes understanding easier. 
