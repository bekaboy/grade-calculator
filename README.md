# Student Grade Calculator

A simple, beginner-friendly grade calculator built with HTML, CSS, and JavaScript in one file.

Enter a student's marks for five subjects (out of 100). The page calculates the average and shows whether the student passed or failed.

## Subjects

- Mathematics
- English
- Science
- Social Studies
- Computer Studies

## Rules

- Average = total of the five scores ÷ 5
- Average of **80 or above** → **Passed!**
- Average **below 80** → **Failed**
- Every score must be a number from 0 to 100

## How to use

1. Open `grade-calculator.html` in any web browser.
2. Enter a score from 0 to 100 for each subject.
3. Click **Calculate Average**.
4. The average and pass/fail result appear below the button.

## Files

| File | Description |
| --- | --- |
| `grade-calculator.html` | The complete app — HTML, CSS, and JavaScript in one file |

## Customizing

- **Change the pass mark:** In the JavaScript, change `average >= 80` to another value. To require strictly more than 80, use `average > 80`.
- **Change the subjects:** Edit the labels and input `id`s in the HTML, then update the `scoreInputs` list in the JavaScript.
