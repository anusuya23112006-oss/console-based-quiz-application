# console-based-quiz-application
   printf("=====================================\n");
    printf(" CONSOLE BASED QUIZ APPLICATION \n");
    printf("=====================================\n");

    // Question 1
    printf("\n1. What is the size of int in C?\n");
    printf("1) 2 bytes\n2) 4 bytes\n3) 8 bytes\n4) Depends on compiler\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if (answer == 4)
        score++;

    // Question 2
    printf("\n2. Which keyword is used to exit a loop?\n");
    printf("1) exit\n2) break\n3) stop\n4) return\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if (answer == 2)
        score++;

    // Question 3
    printf("\n3. Which loop executes at least once?\n");
    printf("1) for\n2) while\n3) do-while\n4) none\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if (answer == 3)
        score++;

    // Question 4
    printf("\n4. Which symbol is used for logical AND?\n");
    printf("1) &\n2) &&\n3) |\n4) ||\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if (answer == 2)
        score++;

    // Question 5
    printf("\n5. What is the correct extension of C program?\n");
    printf("1) .cp\n2) .c\n3) .cpp\n4) .cs\n");
    printf("Enter your answer: ");
    scanf("%d", &answer);

    if (answer == 2)
        score++;

    // Result
    printf("\n=====================================\n");
    printf("Quiz Completed!\n");
    printf("Your Score: %d / 5\n", score);

    if (score >= 4)
        printf("Result: Excellent!\n");
    else if (score >= 2)
        printf("Result: Good Try!\n");
    else
        printf("Result: Needs Improvement.\n");

    return 0;
}
