# cprg303-adr

Team members: Vincent Manimtim, Prince Pande, Noah Stanich

# Architecture Decision Record

# Summary

# Issue 1:
We must decide on a development framework.
The app must be compatible with the Android platform.
We want to use a framework that our developers are familiar and comfortable with using.

# Decision:
We will be using the React Native development framework.

# Status:
Accepted

# Issue 2:
We need to decide on a method to navigate between pages.
We want to do this while keeping the code reasonably readable and easy to maintain.

# Decision:
We will use the expo router as it is clean, simple and makes the source code easier to maintain.

# Status:
Accepted

# Issue 3:
We may or may not decide to work with external hardware components, such as a fingerprint scanner for authentication.

# Decision:
We will not be working with any additional hardware add-ons as it does not fit into our timeframe.

# Status:
Accepted

# Issue 4:
We need to be able to track transactions and update account statements in real-time.
We need to be able to manage information for many clients at the same time.

# Decision:
We will use a remote database using PostgreSQL.

# Status:
Accepted



