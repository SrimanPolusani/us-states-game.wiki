<img align="middle" width="400" alt="demo two" src="https://github.com/SrimanPolusani/us-states-game/blob/master/all_us_states.png?raw=true">

# Description
This game is a quiz where the user enters the US state names. It adds the entered name to the map and provides a new dialogue box for the next input. Whoever entered all 50 states wins the game. Exception handling is done for wrong answers, so that game runs without crashing.

# Tools Used
* Frameworks & Modules: Pandas and Turtle
* Backend: Python 3

# Code
1. main.py
```Python
# <---- Import Statements ---->
from turtle import Turtle, Screen
import pandas
from states_name_display import States_Name_Display
from repeated_answers import detect_repeated_ans

# <---- Constants ---->
TOTAL_STATES = 50

# <---- Initializing Turtle Object and the Screen ---->
turtle = Turtle()
screen = Screen()
screen.title("U.S STATES GAME")
image = "./blank_states_img.gif"
screen.addshape(image)
turtle.shape(image)
writing_turtle = States_Name_Display()


# <---- Dialog Box Function ---->
def dialog_box(correct_ans):
    """"
    This function takes no of correct answers and total no of states as augments, displays dialog box and returns received input from the user
    """
    answer = screen.textinput(title=f"{correct_ans}/{TOTAL_STATES} are correct",
                              prompt="Enter a state name?").lower()
    return answer


# 50_states.csv states and their positions on the image black_states_img.gif
states_data = pandas.read_csv("50_states.csv")

# <---- Converting data into a lists ---->
states_lst = states_data.state.to_list()
x_values = states_data.x.to_list()
y_values = states_data.y.to_list()

count_correct_ans = 0
input_ans_lst = []
game_is_on = True

while game_is_on:

    # Taking answer from the user
    answer = dialog_box(count_correct_ans)
    for state in states_lst:
        if state.lower() == answer:

            # <---- Checking if it's a repeated answer ---->
            repeated = detect_repeated_ans(input_ans_lst, answer)
            if repeated:
                break
            elif repeated is None:
                state_index = states_lst.index(state)
                x_value = x_values[state_index]
                y_value = y_values[state_index]
                input_ans_lst.append(answer)
                writing_turtle.write(x_value, y_value, state)
                count_correct_ans += 1

    # <---- End the loop if the game is over ---->
    if len(input_ans_lst) == 50:
        print("YOU WON THE GAME!")
        print("Game Over")
        game_is_on = False

screen.exitonclick()
```
2. repeated_answers.py
```Python
def detect_repeated_ans(list_to_check, answer):
    if len(list_to_check) == 0:
        return None

    elif len(list_to_check) > 0:
        for element in list_to_check:
            if element.lower() == answer:
                return True
```
3. states_name_display.py
```Python
from turtle import Turtle


class States_Name_Display:

    def __init__(self):
        self.turtle = Turtle()

    def write(self, x, y, state_name):
        self.turtle.hideturtle()
        self.turtle.penup()
        self.turtle.goto(x, y)
        self.turtle.write(arg=state_name, font=('Arial', 8, 'normal'))
```