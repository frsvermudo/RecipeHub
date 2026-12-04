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
```mermaid
flowchart TD
    Start(["Start"]) --> Load["LOAD saved recipes from JSON file"]
    Load --> Menu[/"PRINT RECIPEHUB & Menu Options 1-8"/]
    Menu --> InputChoice[/"INPUT Choice"/]
    InputChoice --> Loop{"Choice != 8?"}

    Loop -- False --> ExitMsg[/"PRINT Thank you for using RecipeHub"/]
    ExitMsg --> End(["End"])

    Loop -- True --> C1{"Choice == 1?"}

    C1 -- True --> In1[/"INPUT Recipe Name & Difficulty Rating"/]
    In1 --> ValidRating{"Rating < 1 OR Rating > 5?"}
    ValidRating -- True --> ErrRating[/"PRINT Invalid Difficulty Rating"/]
    ValidRating -- False --> In1Details[/"INPUT Ingredients & Instructions"/]
    In1Details --> Save1["SAVE recipe to JSON file"]
    Save1 --> PrintAdded[/"PRINT Recipe Added Successfully"/]
    ErrRating --> NextPrompt
    PrintAdded --> NextPrompt

    C1 -- False --> C2{"Choice == 2?"}
    C2 -- True --> ViewAll[/"DISPLAY all saved recipes"/]
    ViewAll --> NextPrompt

    C2 -- False --> C3{"Choice == 3?"}
    C3 -- True --> In3[/"INPUT Recipe Name"/]
    In3 --> Search3["SEARCH for matching recipe"]
    Search3 --> Found3{"Recipe Found?"}
    Found3 -- True --> Disp3[/"DISPLAY matching recipe"/]
    Found3 -- False --> NextPrompt
    Disp3 --> NextPrompt

    C3 -- False --> C4{"Choice == 4?"}
    C4 -- True --> In4[/"INPUT Recipe Name"/]
    In4 --> Search4["SEARCH for recipe"]
    Search4 --> Found4{"Recipe Found?"}
    Found4 -- True --> UpdIn4[/"INPUT Updated Recipe Details"/]
    UpdIn4 --> Save4["SAVE changes to JSON file"]
    Save4 --> PrintUpd[/"PRINT Recipe Updated"/]
    Found4 -- False --> NotFound4[/"PRINT Recipe Not Found"/]
    PrintUpd --> NextPrompt
    NotFound4 --> NextPrompt

    C4 -- False --> C5{"Choice == 5?"}
    C5 -- True --> In5[/"INPUT Recipe Name"/]
    In5 --> Search5["SEARCH for recipe"]
    Search5 --> Found5{"Recipe Found?"}
    Found5 -- True --> Del5["DELETE recipe & UPDATE JSON file"]
    Del5 --> PrintDel[/"PRINT Recipe Deleted"/]
    Found5 -- False --> NotFound5[/"PRINT Recipe Not Found"/]
    PrintDel --> NextPrompt
    NotFound5 --> NextPrompt

    C5 -- False --> C6{"Choice == 6?"}
    C6 -- True --> In6[/"INPUT Difficulty Rating"/]
    In6 --> Disp6[/"DISPLAY recipes with matching difficulty"/]
    Disp6 --> NextPrompt

    C6 -- False --> C7{"Choice == 7?"}
    C7 -- True --> Calc7["CALCULATE total & count per difficulty"]
    Calc7 --> Disp7[/"DISPLAY statistics"/]
    Disp7 --> NextPrompt

    C7 -- False --> InvalidChoice[/"PRINT Invalid Choice"/]
    InvalidChoice --> NextPrompt

    NextPrompt[/"PRINT Enter another choice or 8 to exit"/] --> NextInput[/"INPUT Choice"/]
    NextInput --> Loop
```

---

## 📂 GitHub Repository Link
`(https://github.com/frsvermudo/RecipeHub.git)`  

---
