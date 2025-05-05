- Tests are functions located inside files in the `src/Tests` directory.
- Each function is a single testcase.
- Each file is a single test module.
- The test suite can be launched by starting the engine with the `-t` argument.
  - The test suite is unavailable in fused mode (cannot be launched from within an executable).
  - You need to start the engine from source in order to use it.
- When started with the `-t` argument, the engine is launched into test suite mode. All tests are run immediately.
- The test results are shown on the screen. Each test case can either succeed of fail.
  - The test succeeds if the returned value is `nil` (no `return` specified) or `true`.
  - The test fails when the testcase raises an error or returns `false`.
- When the test crashes, its traceback is printed in the console, and the error message is listed on the screen.

![obraz](https://github.com/user-attachments/assets/d679db3d-5f61-4a60-b515-a9b299485a17)
