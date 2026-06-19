Test Case ID: CFS_SIGNUP_002

Test Title: Verify username length validation (Max character limit).

Pre-conditions: None


Test Steps:

1. Navigate to [https://confessme.online](https://confessme.online).
2. Click on the 'create one' link beneath the login button to open the signup window.
3. Inside the 'Choose a username' input field, type a string of 30 characters (e.g., AhsanAhmad12345678901123456789)
4. Observe the real time validation message.


Expected Result: . The real time validation should immediately flag an error: "Username must be 20 characters or fewer.

Real-time validation shows no flag for usernames exceeding the 20-character limit, allowing infinite input. [STATUS: FAIL - BUG RAISED]

