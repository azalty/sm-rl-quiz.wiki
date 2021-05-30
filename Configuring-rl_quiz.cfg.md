After making sure you did everything in [Installing rl_quiz](https://github.com/azalty/sm-rl-quiz/wiki/Installing-rl_quiz):

- Go to the Quiz configuration file, located in addons/sourcemod/configs/rl_quiz.cfg

- Open it, read the comments, and edit it to your liking! Here is an example:

```c++
"Rl_quiz"
{
	"Maths" // theme
	{
		"id"	"maths" // A unique id, without spacing and weird characters. Needed for menus to identify.
		
		"Very easy" // difficulty
		{
			"id"				"veryeasy" // A unique id, without spacing and weird characters. Needed for menus to identify.
			
			"order"				"random" // random means it will auto generate math questions
			"reward"			"1" // number of currency to give to the user that finds the correct answer (used with On Round Start mode)
			
			// Add this if "order" is "random"
			"min_individual"	"0" // minimum value a number can have
			"max_individual"	"9" // maximum value a number can have
			
			"min_amount"		"2" // minimum amount of numbers to add/subtract.. ex: 3 will mean you cannot get less than 3 operations: '24+10' will not be possible
			"max_amount"		"2" // maximum amount of numbers to add/subtract..
			
			"type_addition"		"1" // 0 to disallow - 1 to allow
			"type_subtraction"	"1"	// 0 to disallow - 1 to allow
			"type_multiply"		"0" // 0 to disallow - 1 to allow
			"type_divide"		"0" // 0 to disallow - 1 to allow
		}
	}
}
```

You can see the config is similar to a tree:

- Rl_quiz is the main branch, do not touch it!
  - Inside the main branch, we have a **theme**
    - Inside a theme, we find a **difficulty**
      - Inside a difficulty, there are parameters and questions

When creating a new 'branch', we need to keep in mind some things:

- It's position (defined by the number of tabulations, and inside what it is)

- It's format (must have a name "Maths" and 2 brackets {})

The best way to create a new 'branch' is to copy/paste. Try and copy/paste a new difficulty for "Maths"

You should now have:

```c++
"Rl_quiz"
{
	"Maths" // theme
	{
		"id"	"maths" // A unique id, without spacing and weird characters. Needed for menus to identify.
		
		"Very easy" // difficulty
		{
			"id"				"veryeasy" // A unique id, without spacing and weird characters. Needed for menus to identify.
			
			"order"				"random" // random means it will auto generate math questions
			"reward"			"1" // number of currency to give to the user that finds the correct answer (used with On Round Start mode)
			
			// Add this if "order" is "random"
			"min_individual"	"0" // minimum value a number can have
			"max_individual"	"9" // maximum value a number can have
			
			"min_amount"		"2" // minimum amount of numbers to add/subtract.. ex: 3 will mean you cannot get less than 3 operations: '24+10' will not be possible
			"max_amount"		"2" // maximum amount of numbers to add/subtract..
			
			"type_addition"		"1" // 0 to disallow - 1 to allow
			"type_subtraction"	"1"	// 0 to disallow - 1 to allow
			"type_multiply"		"0" // 0 to disallow - 1 to allow
			"type_divide"		"0" // 0 to disallow - 1 to allow
		}
		"Very easy" // difficulty
		{
			"id"				"veryeasy" // A unique id, without spacing and weird characters. Needed for menus to identify.
			
			"order"				"random" // random means it will auto generate math questions
			"reward"			"1" // number of currency to give to the user that finds the correct answer (used with On Round Start mode)
			
			// Add this if "order" is "random"
			"min_individual"	"0" // minimum value a number can have
			"max_individual"	"9" // maximum value a number can have
			
			"min_amount"		"2" // minimum amount of numbers to add/subtract.. ex: 3 will mean you cannot get less than 3 operations: '24+10' will not be possible
			"max_amount"		"2" // maximum amount of numbers to add/subtract..
			
			"type_addition"		"1" // 0 to disallow - 1 to allow
			"type_subtraction"	"1"	// 0 to disallow - 1 to allow
			"type_multiply"		"0" // 0 to disallow - 1 to allow
			"type_divide"		"0" // 0 to disallow - 1 to allow
		}
	}
}
```

Perfect! You now know how to create a new difficulty and a new theme (it's the same, you just copy/paste the entire theme)

We will now go more in depth about what values we have to change

First of all, each theme and difficulty have a unique ID. It consists of some letters and numbers in small caps and without any spacing.\
Go ahead and give a new ID for your new difficulty. Write "hard" for ID and "Hard" as name.

We now have this:
```c++
		"Hard" // difficulty
		{
			"id"				"hard" // A unique id, without spacing and weird characters. Needed for menus to identify.
			
			"order"				"random" // random means it will auto generate math questions
			"reward"			"1" // number of currency to give to the user that finds the correct answer (used with On Round Start mode)
			
			// Add this if "order" is "random"
			"min_individual"	"0" // minimum value a number can have
			"max_individual"	"9" // maximum value a number can have
			
			"min_amount"		"2" // minimum amount of numbers to add/subtract.. ex: 3 will mean you cannot get less than 3 operations: '24+10' will not be possible
			"max_amount"		"2" // maximum amount of numbers to add/subtract..
			
			"type_addition"		"1" // 0 to disallow - 1 to allow
			"type_subtraction"	"1"	// 0 to disallow - 1 to allow
			"type_multiply"		"0" // 0 to disallow - 1 to allow
			"type_divide"		"0" // 0 to disallow - 1 to allow
		}
```

"order" will define the type of questions we will get:
- "random" generates random math questions
- "manual" will let you write your own questions and answers

"reward" will let you give rewards (with the On Round Start mode)

## "random" order

- min_individual is the minimum value a number can have. It can be set to a negative value.

- max_individual is the maximum value a number can have.

- min_amount is the minimum amount of numbers that will be in the math question

- max_amount is the maximum amount of numbers that will be in the math question

- type_ configs will allow or disallow these operations in the math question

Pro tips:
- Don't set the minimum and maximum values to huge numbers, keep them low

- Don't set a higher number of values than 5! It gets hard quickly!

- Set both min&max configs to the same number to only allow a specific number!

## "manual" order

- You can add up to 50 questions, just use this format:
  - question+1 and answer+1  (for example "question4" and "answer4")

- Questions&answers must start at '1' and increment by '1'.

- You can add up to 15 different good answers for each question

- Adding ';' allows for multiple answers. Following this logic, your normal answer cannot contain ';'.

- Answers are NOT cap-sensitive on the user side, meaning that if answer is 'test', writing 'TEST' will be correct

```c++
"question1"			"What is the price of an AWP?"
"answer1"			"4750;$4750;4750$"
			
"question2"			"This is a question with multiple good answers"
"answer2"			"yes;maybe;for sure;yes!"
			
"question3"			"This question only has one good anwser!"
"answer3"			"surely"
```

## What is '//' ?

'//' means the rest of the line will be a comment, meaning that it will not be counted as code.

```c++
"question1"			"What is the price of an AWP?"
// you can write anything!
"answer1"			"4750;$4750;4750$"

// and it will still work!
"question2"			"This is a question with multiple good answers"
"answer2"			"yes;maybe;for sure;yes!" // amazing!
```

------------------------
Aaannnnddd... we're done with rl_quiz.cfg!

But there's more! [Check the next page, [2/2] Configuring plugin.rl_quiz.cfg!](https://github.com/azalty/sm-rl-quiz/wiki/Configuring-plugin.rl_quiz.cfg)\
I promise it's easier.