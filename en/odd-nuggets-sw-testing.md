# Odd nuggets of sw testing


## 1 "We should have automatic tests, not manual ones"

- "manual is so wasteful / we should do automatic"

  - in English: "... manual testing is beneath me"

  - in English: "you are incompetent"

- $\rightarrow$ neither manual nor automatic tests exist

### Recommendation

- _Do not scorn manual testing_

  - level 0: independent ad-hoc manual testing

    - non-reproducible, non-transparent, unless the steps are recorded

  - level 1: manual tests (cases, instructions) are written down

    - e.g. test plugin [Zephyr](https://www.softwaretestinghelp.com/zephyr-for-jira/)

    - reproducible

    - clear test cases, test suites, curated test plans, transparent test execution progress

  - level 2: manual tests are semi-automated

  - level 3: fully automated (preferred)

  - manual tests

    - are the first step to (semi-)automated tests

    - clarify the requirements for a QA position

- Automated tests are not _better_

  - matter of trade-offs

  - One-time manual is cheaper _and_ open for exploration, i.e. finding stuff by chance

    - most importantly _omission errors_, which is 30% of all bugs

    - especially relevant for UX, DX testing (automatic UX test suites are a particular pain)

- ["There is no silver bullet"](https://en.wikipedia.org/wiki/No_Silver_Bullet)


## 2 Who should test?

### Recommendation

- Everyone

- SW engineers their own work

- _engineers in testing_ (QA)

  - independent testers

  - 1 dedicated QA person / 4-6 developers in sw teams


## 3 Make test read like BDD

- [Behavioral Driven Design](https://en.wikipedia.org/wiki/Behavior-driven_development)

  - requirement specification = test case specification = documentation = code example

  - to be read and understood by: customer, PO, QA, developer, and their grandmother

```
Scenario: Access granted to GDS reporting view
    Given a user account A that is member of the group 'SQL Users'
    When user A queries views in schema 'reporting' of analytical db D
    Then the query successfully yields a result set
```

- IMHO that syntax above is mostly a dream, haven't seen an infra that delivered this clarity

  - in practice a lot more scripty, defeating the purpose

    - E.g. [Robot Framework](https://robotframework.org/)

- Python doctests have similar idea

- Test-execution of jupyter demo notebooks have similar idea

- one can organize pytest suites with BDD mind:

```
# Scenario: Access granted ...
def test_access_granted_to_gds_reporting_view(account_in_group_iqm_users):
    # When user A ...
    with create_connection(account_in_group_iqm_users) as connection:
      # Then the query ...
      _ = polars.read_database("SELECT * FROM reporting.dut;", connection)

# Given a user account ...
@pytest.fixture
def account_in_group_sql_users(group_sql_users):
    account = ... # create + grant
    yield account
    drop_account(account)
```


### Recommendation

- Consider some test plugin for JIRA

- an automatic test should

  - should be readable by a PO

  - should be readable by a dedicated QA

  - should serve as a "feature demo" to colleagues


## 4 Coding tests is _more_ difficult than production

In _successful_ software, initial development cost is 20-40%
of the entire cost (including evolution, maintenance) of software during its lifetime

- All the contradictory goals of production code applies

- plus some extra contradictory goals

  - production code: copy-paste is not recommended

  - test code with many common factored out helpers, utils, checkers, ...

    - they don't read like BDD anymore, they read like scripts

    - you are forced to navigate

    - factoring out common bits in testing is usually done in haste, the resulting home-bred lil'
      test infra tends to be a lot more fragile


### Recommendation

- "can someone else give a full and accurate account, just by reading this test suite"?

  - optimize for reading with minimal navigation

- do use established applicable test frameworks (pytest, pytest-docker, pytest-mockito, ...)

  - be suspicious of home-bred lil helpers, frameworks, etc ...

- pytest fixtures (both as input data and as pre-conditions), parametric tests go a long way

- be careful re-using existing test & input data fixtures, out of convenience

  - they will be _coupled_ by data and implementation

  - when production code evolves, (automated) tests will protect you

  - but when test suites themselves evolve, who protects you?

  - efficient, streamlined test suites $\rightarrow$ broken tests, _or worse_, useless tests

  - test suites should be more independent, self-sufficient than parts of production code


## 5 Specific, concise tests

- A single test function = a single statement (requirement)

- or, test cases should have a single reason to fail

  - Just like "S" in SOLID (single responsibility): every class (function)
    should have a single reason for making a change to it

- ideally: pre-condition(s) $\rightarrow$ single action $\rightarrow$
  verify results

```
# ANTIPATTERN: sequence test
def test_everything_plus_more_in_a_sequence(): # AVOID THIS STYLE

    user_accout = create_user_account(...)
    assert ... # verify newly created user account

    user_account2 = update_user_account(user_account, ...)
    assert ... # verify changes made to user account

    drop_user_account(user_account2)
    assert ... # verify user account dropped
```

### Recommendation

```
@pytest.fixture
    def user_account_details():
    return { ... }

def test_user_account_creation(user_accout_details):
    user_accout = create_user_account(user_accout_details)
    assert ... # verify newly created user account

@pytest.fixture
    def user_account(user_account_details):
    user_account = create_user_account(user_accout_details)
    yield user_account
    drop_user_account(user_account)

def test_user_accout_update(user_account):
    user_account_updated = update_user_account(user_account, ...)
    assert ... # verify changes made to updated user account

def test_user_accout_drop(user_account):
    drop_user_account(user_account)
    assert ... # verify user account dropped
```

- these tests above can

  - fail, evolve independently

  - troubleshooting: test function name + failed stack trace should guide you

- Strive for single `assert` statement

  - ofc: verification of object equivalence often requires multiple `assert` statements

  - ofc: sometimes not even a single `assert` statement is needed

- resist the urge to add "just another step"

- resist the urge to add "just another assertion"


## 6 Avoid MD5 tests like plague

MD5 test is a long, complex test - often a sequence test like above

- named after `MD5` hash:

  - a failure of an `MD5` test only tells that "something somewhere somehow has changed"

- no one understands it, no one wants to touch it

- _at best_ such tests are first just disabled, later deleted

- _at worse_ it may prevent cleaning up _production logic_

  - "doing X would make sence, but that would break test T, no time for changing production logic _and_
    T both, let's just hack around"

  - ... and now you have two problems

- _at the very worst_, the entire enterprise of testing is given up

### Recommendation

- Read the tests of an MR

  - If you don't understand them (easily), that's, by definition, something the MR author should work on


## 7 Don't "just make tests pass", one "cannot just add tests"

When a test fails, what's the correct action?

- It may be that the test is irrelevant now $\rightarrow$ drop it

- It may be that the test verifiction needs to change $\rightarrow$ update it

- It may be that the MR for production code indeed broke something $\rightarrow$ fix the MR

Untested production logic is not only untested, but likely to be _untestable_

- the exercise of adding tests

  - will reveal bugs, that you want to fix

  - tests may often _cover up_ deeper issues by treating symptoms

    - sometimes production code should evolve where a test is unnecessary

  - will also force you to re-organize production code more testable (modular, evolvable, ...)

- (bulk of) automatic tests MUST BE written by the author of the production code

  - "testing is beneath me" attitude harms the project, the product, team members,
    and also the author of the product code themselves, as they will miss out on valuable
    feedback

### Recommendation

- You need to understand both the test's purpose and the reason for its failure

- Allocate time for production-code changes, when adding tests

  - "just adding tests" may solidify legacy crap into your code base

- "Test your test" after writing & making it pass

  - e.g. break the production logic under test (or test data), will you test fail as it should?

  - often, signalling some processing error in a specific way is part of the
    contract (e.g. specific HTTP status codes, or raising specific exceptions)

    - pytest has `with pytest.raises(...)` construct where you should use specific
      error types like `ValueError`, an `IndexError`, never `Exception`


## 8 TDD (Test Driven Development)

- "production code should be modified only in response to a failing test"

  - or simpler: "write tests first"

### Recommendation

- bear test cases in mind when you code, even if you don't write them first

- do write them first:

  - when fixing bugs

  - when doing something complex, like bunch of regular expressions interacting

  - when the feature is a little API

    - the tests, written in advance, will showcase the little API to your peers ...

    - ... before anything is implemented!

- ask yourself: "nice idea, but do I want to test it?"

- organically leads you to produce more testable production code


## 9 Fighting complexity

- Consider a function with 2 independent arguments, both of which can be `None`

```
def silly(a: int | None, b: str | None) -> str:
    ... # common logic
    if a is None:
    builder += "Nada"
    else:
    builder += str(a)
    ... # common logic
    if b is None:
    builder += "NIL"
    else:
    builder += b
    ... # common logic
    return ... # common logic
```

- with 2 tests you have full statement and branch coverage both

  - e.g. [Coverage.py](https://coverage.readthedocs.io/en/7.8.2/) supports both statement and branch coverage

- however, there are 4 possible paths ([path coverage](https://www.testbytes.net/blog/path-coverage-testing/))

  - full path coverage testing is a whole lot more demanding

- a similar silly function with $n$ parameters will have $2^n$
possible paths

  - No one is going to author or even maintain $2^n$ tests ...

- and then ofc you could have arguments with 3 (or more salient cases), e.g.
  `None`, 0, and positive integers, in which case the coefficient is not 2, but 3 ...

  - ... every additional function argument (or query param to a RESTful API, ...) _multiplies_
    the number of all test cases to cover, it doesn't simply _add_ new test cases ...

  - ... and we didn't even discuss loops ...

### Recommendation

- try and decompose to be able to _unit_ test

  - turn a $f(a_1, a_2, ..., a_n)$ function into a $g(a_1, a_2, ..., a_n)$
    that merely invokes $f_1(a_1), ..., f_n(a_n)$ functions

    - a test of $g()$ invoking _mocked_ $f_1(a_1), ..., f_n(a_n)$ is _unit_ testing $g()$

    - test count: the sum of test case counts for $g(), f_1(a_1), ..., f_n(a_n)$: $O(n)$
  
  - dependency injection is not really popular in python

  - patch-mocking (e.g. pytest-mockito) is supported

- Resist features requests, resist complexity, resist "nice ideas"

  - resist the pressure to add "just one more" arguments to function

    - or "just one more" query arguments to a RESTful endpoint

  - resist the urge to implement more because it would be "nice"

    - will you be willing to write full coverage test suite for it?

  - resist implementing own processing utilities

    - if you need them, test them as if they were a public release!

    - rely on Python platform features (comprehensions, functools, itertool, ...)

    - rely on well-written, community-supported 3rd party library

  - avoid deep nested control structures within functions

  - avoid deep nested layering in your modules

- Testing will teach you to be more economical: fewer features, less complexity, shallow nesting


## 10 Don't use production logic to test production logic

By doing so, you may end up not testing much.

### 10.1 Testing non-pure functions (with side effects) against one another

- E.g. `.save()` and `.load()` are very tempting to test against each other

```
... # fixtures: user_service, user_info

# ANTIPATTERN: persistence itself is untested
def test_save_and_load(user_service, user_info):
    user_id = user_service.save(user_info)
    user = user_service.load(user_id)
    assert user.xxx == user_info.xxx
```

#### Recommendation

```
... # fixtures: db_connection, user_service, user_info

def test_save_persists(db_connection, user_service, user_info):
    user_id = user_service.save(user_info)

    # pseudo-code
    raw = db_connection.query(
        "SELECT * FROM user WHERE id = :id;",
        {"id": user_id}
    )
    assert raw ... # verify 

@pytest.fixture
def persisted_user_id(db_connection, user_info):
    # pseudo-code
    raw = db_connection.execute(
        "INSERT INTO user (...) VALUES (:name, ...) RETURNING id;",
        **user_info
    )

    yield raw["id"]

    # pseudo-code
    db_connection.execute(
        "DELETE FROM user WHERE id = :ids",
        {"id": raw["id"]}
    )

def test_load_from_persistence(user_service, user_info, persisted_user_id):
    user = user_service.load(persisted_user_id)
    assert user ... # verify 

def test_delete_from_persistence(user_service, user_info, persisted_user_id):
    ... # re-uses fixtures
```

### 10.2 However: test pure, inverse functions against one another

- For pure functions (no side effects, return value depends only on arguments)

```
# f() and f_inverse() are both pure inverse functions
assert f(f_inverse(a)) == a

# construct() and parse() are both pure inverse functions
assert construct(parse(thing)) == thing
```

### 10.3 Function under test itself ends up in formulating expectations

- "too smart" here: uses a facility to make parametrized input data nicer

```
# ANTIPATTERN: this tests only that no exceptations are raised
@pytest.mark.parametrize("input,expected_number", [
  (input, parse_number_from_middle(input)) for input in (
    "hello_123_world",
    "hola_321_mundo"
  )
])
def test_parse_number_from_middle(input, expected_number):
    assert parse_number_from_middle(input) == expected_number
```

#### Recommendation:

```
@pytest.mark.parametrize("input,expected_number", [
  ("hello_123_world", 123),
  ("hola_321_mundo", 321)
])
def test_parse_number_from_middle(input, expected_number):
    assert parse_number_from_middle(input) == expected_number
```


## 11 Don't test 3rd party software (unintentionally)

- it can happen without you noticing

  - e.g. back in EXA GraphQL days we had several tests for each entities
    (queries), _most_ of which were _generated_

- sometimes you have to test 3rd party software

  - e.g. as long as there were pickled numpy binaries in EXA DB, there
    were tests to make sure the _current_ version of numpy in
    use can still load pickled numpy arrays persisted by previous
    versions of numpy

### Recommendation

- always ask yourself whether you are testing your implementation or
  some 3rd parties

- if you have to test 3rd party, make it a deliberate choice and
  document why you are doing it


## 12 Track coverage, test execution times

- e.g. SonarQube

### Recommendation

- track trends with the correct tool

- strife to raise coverage, or at least avoid downward trends

- do NOT prescribe hard thresholds for coverage of automatic tests, e.g. "must be 95% or above"

  - test suites are costly + remember the law of diminishing returns

    - do raise from 20% $\rightarrow$ 50%, and if you can, further ...

      - being aware that writing automatic tests _will_ (should) affect production code

    - a hard high threshold will backfire

  - data engineering projects are different to software (backend) engineering projects

  - even with 100% coverage, you _will_ have bugs

    - e.g. because branch coverage is not as complete as control flow coverage
  
    - e.g. because of threading
  
    - e.g. because, most importantly, 30% of bugs are _omission_ errors

      - only peer-review, MR and _independent manual_ testing can potentially spot omission errors

    - again, "There is no silver bullet"


## 13 Testing is _not_ beneath of any master

Can you guess the area of expertise and the expert by this description?

- X is recognized globally as a grandmaster of expertise area Y

- His contemporaries (including other recognized grandmasters) revered (and feared) him

- The year of his death marks the end the school era he belonged to

- He was also practical and he tested newly consructed devices

- During this era, experts of this field were experimenting with new ways of calibrating / fine-tuning
  devices

- X also had his own calibration / fine-tuning, and wrote a _test suite_, with
  full coverage, i.e. for each of the 2x12=24 test case he wrote 2 tests, so that's 48 test cases
  ("Test Suite I")

- Then, he did it _again_, he didn't call this second test suite anything, but people today refer to
  this 2nd body of work as "Test Suite II"

- These two test suites, with 96 test cases total are referred to, in expertise area Y, as
  "Old Testament"

- There is also a "New Testament", by some other author

- 

-

-

-

-

-

- 

-

-

-

-

-

- 

-

-

- The "New Testament": Bethoowen's 32 Sonatas

- expertise area Y: classical music

-

-

-

-

- 

-

-

-

-

-

- 

-

-

-

-

-

-

- Johann Sebastian Bach, the grand master of contrapoint

  - 1750, the year of his death, marks the end of Baroque music

  - he often was asked to test newly built organs

- devices: keyboard instruments, fine-tuning: tuning musical instruments

- Renaissance tuning was different, today it sounds "odd" and "off"

  - But it was mathematically accurate

  - But renaissance musicians could not compose with full freedom, you can only use a limited set
    of chords, because the others are very out-of-tune

- Modern tuning is not as accurate,  it is slightly, but deliberately broken,
  but no scale sounds horrible

- Das Wohltemperierte Klavier I

    - he wrote a Prelude and a Fugue, in both major and minor, for each key of the chromatic scale (12 keys)

    - 2x2x12 = 48

    - "Test your tuning by playing these 48 pieces. If they sound good, then you have a _well-tempered keyboard_"

  - plus he also wrote Das Wohltemperierte Klavier II


