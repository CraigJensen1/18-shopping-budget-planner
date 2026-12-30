# Lesson: 18: Shopping Budget Planner

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# program that works out the total cost of buying several of one item.

## Concepts

Choosing between int.Parse() and decimal.Parse(), multiplying an int by a decimal, putting variables into sentences, and a yes or no check.

## Instructions (step by step)

Lesson: Shopping Budget Planner. The student writes a C# program that works out the total cost of buying several of one item.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Read the item. The student asks what the user is buying and stores it as text. The next question can use that word, as in the example. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Pick the right type. Ask the student which type fits a price and which fits a count, and why. The price uses decimal.Parse and the quantity uses int.Parse.
4. Total. The student multiplies price and quantity and shows the total with two decimals. Multiplying an int by a decimal gives a decimal.
5. Bonus, only if the student wants it: ask "Are you sure?", clean the answer with Trim() and ToLower(), and show a message for yes. The assignment does not say what to show for any other answer, so the student decides. The example adds an s to the item: that is optional.
6. Explain it. Ask the student, in their own words, why the price and the quantity use different types.

Common mistakes: int.Parse on the price, which stops the program at 0.75, storing the total in an int, adding where multiplying is needed, using the item name before it is read, treating the bonus as required.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Write the confirmation so the user can see exactly what they are about to buy and for how much. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Ask for the item and price**
   Student must show: The program asks for the item name and its price, and the price is converted with decimal.Parse().
3. **Ask for the quantity**
   Student must show: The program asks how many and converts the answer with int.Parse().
4. **Show the total cost**
   Student must show: The program multiplies price and quantity and shows the total with a label, a dollar sign and two decimals.
5. **Test it**
   Student must show: The student ran it with at least two different items and checked the totals. The confirmation question is a bonus and is not required.
6. **Explain it**
   Student must show: The student explains in their own words why the price and the quantity use different types.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A whole number and an exact amount

```csharp
int laps = int.Parse("8");
decimal seconds = decimal.Parse("61.5");
Console.WriteLine(laps);
Console.WriteLine(seconds);
```

### int times decimal gives decimal

```csharp
int weeks = 3;
decimal hoursPerWeek = 7.5m;
decimal hours = weeks * hoursPerWeek;
Console.WriteLine(hours);
```

### A question that uses an earlier answer

```csharp
string sport = "tennis";
Console.Write("How often do you play " + sport + "? ");
string often = Console.ReadLine();
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
