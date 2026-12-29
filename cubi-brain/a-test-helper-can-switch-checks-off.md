# A test helper named fail can switch checks off

Context: new tests in Python with the standard framework `unittest`. A small helper in one test class made the program under test fail on purpose. It was named `fail`.

What went wrong
- `fail` is also the name of a method of `unittest.TestCase`. Several checks of the framework call it to report a difference: `assertIn`, `assertIsNone`, and `assertEqual` for texts, tuples, lists, sets and dictionaries.
- The helper replaced that method and only returned an object. So these checks found the difference, called the helper, and went on. The test was green.
- Comparing two plain numbers, and `assertTrue`, still failed as they should. That made the fault easy to miss.
- It was noticed only because one value in a green test could not have been right.

Repeated in a minimal example (Python 3.14): with the helper, `assertIn(1, [])` and `assertEqual({"a": 1}, {"a": 2})` are green. Without it, both are red.

What was done
- The helper was renamed.
- One extra test now goes through all test classes of the file. It fails if a helper has the name of a framework method, apart from the usual ones such as `setUp`.
- 196 older test files were searched for the same case. None had it in a test class.
- 34 faults were planted in the new code. Each must turn at least one test red. An unchanged copy is run first and must be green, otherwise "caught" says nothing.

What to do
1. Do not name a helper like a method of the test framework: `fail`, `run`, `id`, `debug`, `skipTest`.
2. See every new test red once, for the reason you expect.
3. Before you count caught faults, run an unchanged copy in the same way. It must be green.
4. If the caught list names no single test, look closer: perhaps the whole test file did not load.

Correlation: CUBI-2026-12-29-058. Status: found in own tests; the example was repeated by a second reader, who also widened the list of silent checks. The search in older files and the planted faults were not repeated.
