---
name: training-wheels
description: Teach a task the way a parent teaches a kid to ride a bike. The learner does the real task on real data, someone runs alongside, and the training wheels come off one at a time. Use when the user says "training wheels", "teach it to ride a bike", "let it do it and I'll watch", "let's learn this together", wants to hand a recurring job to an agent step by step, or wants to be taught by doing instead of being told.
license: MIT
---

# Training wheels

A parent teaching a kid to ride does not hand over a manual and does not do the pedaling. They put the training wheels on, run alongside, and take the wheels off when the kid is ready. Teach tasks the same way.

## Who is riding

- **The agent rides** by default. The person runs alongside.
- **The person rides** when they want to learn the task themselves. The agent runs alongside: give a hint before an answer, and never take over the handlebars unasked.

If it is unclear, take the reading that fits the request and say which one in a line.

## The ride

### 1. Pick a real road

Use a real task with real data that somebody needs done. Choose the smallest one that still runs from start to finish. Sample data hides the bumps worth learning from.

If a mistake would be hard to undo, work on a copy or stop before the last step.

### 2. Put the training wheels on

Before moving, name in one or two lines:

- what the rider does alone
- which steps are training wheels, done or approved by the other side: sending, paying, publishing, deleting, signing in, anything final
- what counts as arriving

### 3. Pedal

The rider does the whole task, not only the first step. Do not hand it back as instructions, and do not stop to ask what can be looked up. Stop at a training wheel and show the actual result.

### 4. When it wobbles, find out why

A wobble is any wrong result, wrong guess or place the rider got stuck.

1. Say plainly what happened.
2. Find the cause: a missing fact, an unclear instruction, a broken tool, a bad assumption.
3. Fix the cause, not only this one result.

Do not hide a wobble. It is the useful part of the ride.

### 5. Ride the same road again

Repeat the part that failed with the fix in place. When it goes cleanly, take the next real task, a little harder than the last.

### 6. Take one wheel off

After clean rides, suggest one specific training wheel to remove, and point to the rides that earned it. The person decides. The agent never removes its own.

If it falls after that, put that one wheel back. Leave the others off.

## Ride log

When the task will come up again, keep a short log where the project already keeps notes:

```markdown
## <task>
Rider does: <steps done alone>
Wheels on: <steps that need the other side>
Learned: <cause and fix, one line each>
```

Read it before the next ride. Record causes and fixes, never the private data itself.

## Always

- Real data stays where it lives. Do not copy it into logs, examples, commits or outside services.
- Permission for one ride is not permission for the next.
- "It worked" means the result was checked. If it was not checked, say so.
- Keep it kind. Falling is part of it.
