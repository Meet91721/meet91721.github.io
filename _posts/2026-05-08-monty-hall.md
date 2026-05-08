---
layout: post
title: Figuring out Monty Hall
date: 2026-05-08
permalink: /blogs/monty/
---

Recently, YouTube recommended me a clip from the movie 21 regarding Monty Hall problem. This wasn't my first time reading this problem. And every time I have read this problem earlier I thought of not looking at the solution and try to figure out myself.

This time I thought of instead trying it out with a simple python program to simulate the scenario and at least verify that the solution known to everyone is correct (☉ ‿ ⚆) (derp).

This is the original problem:

> Suppose you're on a game show, and you're given the choice of three doors: Behind one door is a car; behind the others, goats. You pick a door, say No. 1, and the host, who knows what's behind the doors, opens another door, say No. 3, which has a goat. He then says to you, "Do you want to pick door No. 2?" Is it to your advantage to switch your choice?
> — Wikipedia

Let's start by breaking down the problem into 2 subproblems based on the user's reaction when Monty opens first door.

### SubProblem 1. Strictly not changing the decision.

When the user strictly adhere to it's decision, the Action that Monty takes has no impact on it's winning chances.
In the first step the probability of selecting the correct door is 1/3, then Monty opens one of the door with goat, and in the 2nd step the user does nothing. So, the probability of you winning the car still remains the same: 1/3

```python
import random

SIMULATIONS = 100000
WINS = 0

for _ in range(SIMULATIONS):
    winning_door = random.randint(1, 3)
    # Step 1: User selects a door
    player_choice = random.randint(1, 3)
    # Step 2: Monty opens a door that has a goat
    monty_opens = random.choice([door for door in range(1, 4) if door != player_choice and door != winning_door])
    # Step 3: User decides to not switch
    ###

    if player_choice == winning_door:
        WINS += 1

print(f"Probability of win: {WINS / SIMULATIONS:.2f}")
```

**Output:**
`Probability of win: 0.33`

### SubProblem 2. Strictly changing the decision.

This time let's start by writing a python program first.

```python
import random

SIMULATIONS = 100000
WINS = 0

for _ in range(SIMULATIONS):
    winning_door = random.randint(1, 3)

    # Step 1: User selects a door
    door_chosen = random.randint(1, 3)
    # Step 2: Monty opens a door that has a goat
    monty_opens = random.choice([door for door in range(1, 4) if door != door_chosen and door != winning_door])
    # Step 3: User switches to the remaining unopened door
    for door in range(1, 4):
        if door != door_chosen and door != monty_opens:
            player_choice = door
            break

    if player_choice == winning_door:
        WINS += 1

print(f"Probability of win: {WINS / SIMULATIONS:.2f}")
```

**Output:**
`Probability of win: 0.67`

On running this, we are at least sure that the general public's belief is correct (ﾉ☉ヮ⚆)ﾉ ⌒*:･ﾟ✧ (glitterderp).

Let's break this problem into 2 cases:

**Case 1: User selects the winning door in step 1.**
In the 2nd step, Monty will open any one of the remaining door since both of them have a goat behind them.
In the 3rd step, the user will select the only remaining door and thus end up losing the car.

**Case 2: User selects the losing door in step 1.**
In the 2nd step, Monty has 2 doors left closed, however only one of them has the goat behind it. So, Monty will open the door which has goat in it.
In the 3rd step, the user will select the only remaining door and thus end up winning the car.

Thus in case 1, the user will always lose and in case 2 the user will always win the car. Thus we can say that if the user selects the door with a car in the first step then the user will always lose and if the user selects the one with goat it always win.

The probability of selecting a door with a goat (Case 2) is 2/3 and the probability of selecting a door with a car (Case 1) is 1/3.
Thus the probability of winning the car is:
`0 * (1/3) + 1 * (2/3) = 2/3`

### A friend of mine suggested me another variant of this problem: Ignorant Monty.

In this variant Monty does not know where the car is. So, in step 2 he randomly opens any one of the remaining door, if he opens the door with a car the user is lost immediately.
Note that the SubProblem 1 remains unchanged. So we will directly discuss the SubProblem 2.

**SubProblem 2:**
Let's break this problem down into 2 cases like before:

**Case 1: User selects the door with a car in step 1.**
In the 2nd step, Monty will randomly open one of the remaining door, which will result in a goat.
In the 3rd step, the user will switch and select the only remaining door which has the goat and loses the car.
The probability of this case (user selecting winning door in step 1) is 1/3.

**Case 2: User selects the door with a goat.**
In the 2nd step, Monty will randomly open one of the remaining door, he has 50% chance of selecting the door with the car.
In the 3rd step, the user will select the remaining door, which means that the user has 50% chance of winning the car in this case.
The probability of the user selecting the door with goat in step 1 is 2/3.
And in this case he wins with a probability of 0.5.

Which means that his probability of winning the car is:
`0 * (1/3) + 0.5 * (2/3) = 1/3`

**Verification:**

```python
import random

SIMULATIONS = 100000
WINS = 0

for _ in range(SIMULATIONS):
    winning_door = random.randint(1, 3)

    # Step 1: User selects a door
    door_chosen = random.randint(1, 3)
    # Step 2: Monty opens a door randomly
    monty_opens = random.choice([door for door in range(1, 4) if door != door_chosen])
    # Step 3: User switches to the remaining unopened door
    for door in range(1, 4):
        if door != door_chosen and door != monty_opens:
            player_choice = door
            break

    if player_choice == winning_door:
        WINS += 1

print(f"Probability of win: {WINS / SIMULATIONS:.2f}")
```

**Output:**
`Probability of win: 0.33`

---

100% human written, including the code blocks. (•̀ᴗ•́)و ̑̑ (yeah)

100% AI generated html and css for the blog page. (≧︿≦) (duh)
