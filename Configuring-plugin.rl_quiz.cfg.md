Make sure you did everything in [Installing rl_quiz](https://github.com/rlevet/sm-rl-quiz/wiki/Installing-rl_quiz)

Make sure you also read [[1/2] Configuring rl_quiz.cfg](https://github.com/rlevet/sm-rl-quiz/wiki/Configuring-rl_quiz.cfg)

- Go to the plugin configuration file, located in cfg/sourcemod/plugin.rl_quiz.cfg

- Open it, read the comments, and edit it to your liking, nothing easier than that!

```c++
// When the answer is found... 0 = ..write the first answer in the list (the first answer should be the best formulated one) | 1 = ..write the answer that the client found
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
rl_quiz_answer "0"

// Delay in seconds people have to answer a question
// -
// Default: "30.0"
// Minimum: "5.000000"
// Maximum: "60.000000"
rl_quiz_delay "30.0"

// 0 = Disabled | 1 = Enable this mode. It will send a Quiz at the start of the round
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "1.000000"
rl_quiz_onroundstart_core "0"

// Delay in seconds after Round Start to send the Quiz
// -
// Default: "5.0"
// Minimum: "1.000000"
// Maximum: "90.000000"
rl_quiz_onroundstart_delay "5.0"

// 0 = Only send random math questions ('order random') | 1 = Only send manual questions ('order manuel') | 2 = Send everything
// -
// Default: "2"
// Minimum: "0.000000"
// Maximum: "2.000000"
rl_quiz_onroundstart_questions "2"

// 0 = No reward | 1 = Zephyrus store | 2 = SM Store | 3 = Custom (use the forward and include rl_quiz)
// -
// Default: "0"
// Minimum: "0.000000"
// Maximum: "3.000000"
rl_quiz_onroundstart_reward "0"

// 0 = Disabled | 1 = Enable this mode. It will allow the warden to use the !quiz command to start a Quiz. (REQUIRES MyJailBreak Warden module)
// -
// Default: "0.0"
// Minimum: "0.000000"
// Maximum: "1.000000"
rl_quiz_myjailbreak_core "0"
```