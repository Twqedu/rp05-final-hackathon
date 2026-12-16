# Hackathon Team Sign-up

A small Python rules module that decides whether a hackathon team can register and whether a team stays active after a member drops out.

How to use it:

1. Make sure Python 3 and pytest are installed: `pip install pytest`
2. Import the rules in your code:
   ```python
   from rules import can_register, team_status

   can_register(4, True, 72)   # True: 4 members, has a designer, 72 h before start
   team_status(2, 10)          # "waiting": team is short, still inside its 24 h grace period
   ```
3. Run the tests from the project folder: `pytest`

Rules:
- A team needs 3 to 5 members and at least one designer.
- Sign-up closes 48 hours before the hackathon starts.
- If a member drops out and the team is short, it has 24 hours to replace them. After that it is cancelled.

How to add a change:

1. Create an issue that describes the change.
2. Make a new branch from `main`.
3. Make your change, and add or update a test case in `test_rules.py`.
4. Run `pytest` and make sure every test passes.
5. Open a pull request, fill in the template, and link the issue with `Closes #<number>`.

Team: Mohammad Alruwaili, Yahya Alsalem, Hadi Al Ghazwi, Hashim Al Saif
