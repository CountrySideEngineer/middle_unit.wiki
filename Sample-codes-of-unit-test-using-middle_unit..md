# Sample unit test

In this page, the sample codes of unit test using middle_unit framework.

## Target function

In this sample, run the unit test of function below:
```
int add(int val1, int val2, int* result)
{
    int res = 0;
    if (NULL == result) {
        return 0;
    } else {
        *result = val1 + val2;
        if (*result < 0) {
            res = (-1);
        } else if (0 <= *result) {
            res = 1;
        }
    }
    return res;
}
```
### Code of a test case 

A test code of the method is like below:
```
static char* target_test_add_001()
{
    int val1 = 0;
    int val2 = 0;
    int result = 0;
    int res = 0;

    res = add(val1, val2, &result);

    mu_assert("result", result, 0);
    mu_assert("res", res, 1);

    return 0;
}
```
This is one of the test case. In this test case, the expected and actual value is compared by the macro named "mu_assert".
If the values are matched or not, a message showing it will be shown in console.
Always the unit test has many test case. So, to run those test cases in a time, write code like below:
```
char* run_target_test_add()
{
    mu_run_test("target_test_add_001", target_test_add_001);
    mu_run_test("target_test_add_002", target_test_add_002);
    mu_run_test("target_test_add_003", target_test_add_003);
    mu_run_test("target_test_add_004", target_test_add_004);

    return 0;
}
```
To run the method above, call it by using a macro "mu_run_all_test()" by code like below:
```
int main()
{
    mu_run_all_test("run_target_test_add", run_target_test_add);

    return 0;
}
```    
### The result of the test

A result of test is shown in console like below:
```
{run_target_test_add : START}
    [target_test_add_001 : START]
        = result : OK
        = res : OK
    [target_test_add_001 : PASSED]
    [target_test_add_002 : START]
        = result : OK
        = res : OK
    [target_test_add_002 : PASSED]
    [target_test_add_003 : START]
        = result : OK
        = res : OK
    [target_test_add_003 : PASSED]
    [target_test_add_004 : START]
        = res : OK
    [target_test_add_004 : PASSED]
{run_target_test_add : ALL PASSED}
    [4 tests exeucted.]
    [4 tests passed.]
    [0 tests failed.]
```





