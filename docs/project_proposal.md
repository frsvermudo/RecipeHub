# Project Proposal

## Project Title  
RecipeHub 

---

## Team Members
1. Vermudo, Faith Reginald Sanin
2. Balicano, Marcia Carmelle Sipalay
3. Baroga, Eula Ryz Beato
4. Taduran, Summer Jasmine Pesebre
5. Burce, Rionelle Josheanne Hombre

---

## Brief Description
RecipeHub is a Python-based application that lets users save, organize, search, and manage their personal recipes. Users can store recipe ingredients, measurements, difficulty ratings, and cooking instructions in one place.

---

## Problem Statement
People tend to forget to write their own recipes, they forget to store it in a secured place, and there are times when that secured place lacks organization or space. Our idea is made to solve this problem.  

---

## Target Users / Beneficiaries
- People who enjoy cooking and want to keep their personal recipes organized
- Home cooks who want to store their own recipes digitally
- Individuals who often forget recipes or have difficulty finding their handwritten or previously saved recipes

---

## Project Objectives  
Write at least **2–3 clear objectives** your project aims to achieve. Example:  
- Objective 1: To provide users with an organized digital storage for personal recipes.
- Objective 2: To allow users to easily access, search, update, and manage their saved recipes.  
- Objective 3: To help users keep their personal recipes complete, organized, and easily accessible whenever needed.

---

## Planned Features  
- Feature 1: Add Recipe: Save a recipe with its ingredients, measurements, difficulty, and instructions.
- Feature 2: View Recipes: Display all saved recipes. 
- Feature 3: Search Recipe: Find recipes by name. 
- Feature 4: Edit Recipe: Modify an existing recipe.
- Feature 5: Delete Recipe: Remove an unwanted recipe.
- Feature 6: Filter by Difficulty: Find recipes based on their difficulty rating
- Feature 7: Recipe Statistics: Display the total number of saved recipes and their difficulty distribution.

---

## **Data Requirements**

**Data to Be Collected:**
- Rating of Difficulty - ONLY within the values of 1 to 5.
- List of ingredients - Including their measurements listed in parentheses.
- Instruction steps - Includes steps ordered numerically.


**Data Storage:**
The data will be stored in the JSON file, as a text file


**Sample Data Record:**

Difficulty(1-5): 
Ingredients:
- ingredient 1 (measurement)
- ingredient 2 (measurement)
- ingredient 3 (measurement)

Instructions:
1. First step
2. Second step
3. Third step (and so on..)

## Planned Inputs and Outputs  

- **Inputs**  
  - What kind of data will the user provide (if any)?  
  - Rating of Difficulty - integer/numerical
  - List of Ingredients - alphanumerical/string
  - Instruction steps - alphanumerical/string

- **Outputs**  
  - What kind of results will your program display?  
  - A copy of the data inputted by the user.

---

## Logic Plan  
Describe your program’s logic:  

### Pseudocode
```text
LOAD saved recipes from JSON file

PRINT "RECIPEHUB"
PRINT "1. Add Recipe"
PRINT "2. View Recipes"
PRINT "3. Search Recipe"
PRINT "4. Edit Recipe"
PRINT "5. Delete Recipe"
PRINT "6. Filter by Difficulty"
PRINT "7. View Recipe Statistics"
PRINT "8. Exit"

INPUT Choice

WHILE Choice != 8

    IF Choice = 1
        INPUT Recipe Name
        INPUT Difficulty Rating

        IF Difficulty Rating < 1 OR Difficulty Rating > 5
            PRINT "Invalid Difficulty Rating"
        ELSE
            INPUT Ingredients
            INPUT Instructions
            SAVE recipe to JSON file
            PRINT "Recipe Added Successfully"
        ENDIF

    ELSE IF Choice = 2
        DISPLAY all saved recipes

    ELSE IF Choice = 3
        INPUT Recipe Name
        SEARCH for matching recipe
        DISPLAY matching recipe if found

    ELSE IF Choice = 4
        INPUT Recipe Name
        SEARCH for recipe
        IF Recipe is found
            INPUT Updated Recipe Details
            SAVE changes to JSON file
            PRINT "Recipe Updated"
        ELSE
            PRINT "Recipe Not Found"
        ENDIF

    ELSE IF Choice = 5
        INPUT Recipe Name
        SEARCH for recipe
        IF Recipe is found
            DELETE recipe
            UPDATE JSON file
            PRINT "Recipe Deleted"
        ELSE
            PRINT "Recipe Not Found"
        ENDIF

    ELSE IF Choice = 6
        INPUT Difficulty Rating
        DISPLAY recipes with matching difficulty

    ELSE IF Choice = 7
        CALCULATE total number of recipes
        COUNT recipes for each difficulty rating
        DISPLAY statistics

    ELSE
        PRINT "Invalid Choice"
    ENDIF

    PRINT "Enter another choice or 8 to exit"
    INPUT Choice

ENDWHILE

PRINT "Thank you for using RecipeHub"
```

### Flowchart  
Attach or draw a flowchart showing how the program will work.  

---

## 📂 GitHub Repository Link  
Paste your GitHub repository link here:  
`(https://github.com/username/project-proposal](https://github.com/frsvermudo/RecipeHub.git)`  

---
