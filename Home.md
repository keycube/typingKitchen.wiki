# Home

Welcome to the k3kitchen wiki!



## General information about the game

k3kitchen is an open source, arcade typing game in which you play the role of a chef in a restaurant

Learn more about the [[Goal and Rules]]




## Game development information

Unity version: 2022.3.9f1

See the [[Mock‐ups]]

### Recipes

A recipe is a ScriptableObject containing a list of **steps** and a time limit

A step is a ScriptableObject containing a list of words

### Typing

The script WordInputs detects every input from the player and send it to RecipeManger that checks if he wrote the right letter

### RecipeManger

This script manages the recipe process, the score a recipe gives and the stars you lose by taking too much time to prepare a recipe

This script select a random recipe

Manages the recipe typing process:

* Shows the words of the current step

* Checks if the typed letter is correct

* Grey it if so to show the players where they are in the step

* Checks if the step is finished

* Go to the next step if so and grey the line on the recipe to show the players where they are in the recipe

Checks if the time limit has elapsed and make the players lose a star if so

Calculates player's score

_We should divide this script in RecipeManager, ScoreManager and StarManager (accompanied by TimeManager) with an event manager in the future_

## Further development

### Add Recipes

See [[How to add a recipe]]

### Other features

Create another type of step for special actions

Add Highscores feature

Improve UI



[[Home]]



