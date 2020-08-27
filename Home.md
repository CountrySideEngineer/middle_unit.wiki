# middle_unit

This is a test framework a little bit larger than the smallest one, called MinUnit.

## Introduction

Using test framework is always needed in software test, especially unit test.
BUT the popular unit test framework is commercial software.
Some free test framework supports many platform is distributed as library, like *.so.
So, it is hard to customize for our project, and very useful but it can not be used in "embedded" software.
The test framework called MinUnit solves the problem.
But sometime this is no enough.
So, to make the test framework enough, I update it and named it "middle_unit".

## Source code

The updated code below:
```
#define mu_assert(message, expect, actual)                              \
    do {                                                                \
        if (!(expect == actual)) {                                      \
            printf("        = %s : NG\r\n", message);                   \
            printf("            - expected : %d\r\n", (int)expect);     \
            printf("            - actual   : %d\r\n", (int)actual);     \
            return message;                                             \
        } else {                                                        \
            printf("        = %s : OK\r\n", message);                   \
        }                                                               \
    } while (0)

#define mu_run_test(test_name, test)                                    \
    do {                                                                \
        printf("    [%s : START]\r\n", test_name);                      \
        char *message = test();                                         \
        tests_run++;                                                    \
        if (message) {                                                  \
            printf("    [%s : FAILED]\r\n", test_name);                 \
            tests_failed++;                                             \
        } else {                                                        \
            printf("    [%s : PASSED]\r\n", test_name);                 \
            tests_passed++;                                             \
        }                                                               \
    } while (0)

#define mu_run_all_test(test_name, test)                                \
    do {                                                                \
        printf("{%s : START}\r\n", test_name);                          \
        tests_run = 0;                                                  \
        tests_passed = 0;                                               \
        tests_failed = 0;                                               \
        test();                                                         \
        if (0 < tests_failed) {                                         \
            printf("{%s : FAILED}\r\n", test_name);                     \
        } else {                                                        \
            printf("{%s : ALL PASSED}\r\n", test_name);                 \
        }                                                               \
        printf("    [%d tests exeucted.]\n", tests_run);                \
        printf("    [%d tests passed.]\n", tests_passed);               \
        printf("    [%d tests failed.]\n", tests_failed);               \
    } while (0)

extern int tests_run;
extern int tests_passed;
extern int tests_failed;```

The framework is consts of 3 macros, mu_assert(), mu_run_test(), and mu_run_all_test().