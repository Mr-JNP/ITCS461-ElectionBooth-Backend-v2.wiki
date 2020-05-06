Welcome to the ITCS461-ElectionBooth-Backend-v2 wiki!

# Project Overview
A program to simulate online voting which can
maintain the security close to the real voting, eg., voter
authentication, repeated voting protection, the anonymity of
voting, any type of cheating protection.

# Table of contents:
1. [System Architecture](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/System-Architecture)
2. [Security and authentication mechanism](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/Security-and-authentication-mechanism)
3. [Security Features](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/Security-Features)
4. [JWT Explained](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/JWT-Explained)

# API Path:
## AuthController
* /api/auth/signin [POST]: Sign in
* /api/auth/signup [POST]: Sign up

## UserController
* /api/user/checkEmailAvailability [GET]: Check email availability
* /api/user/checkUsernameAvailability [GET]: Check username availability
* /api/user/me [GET]: Get profile of current user
* /api/users/{username}/polls [GET]: Get polls created by a user

## PollController
* /api/polls [POST]: Create a poll
> Admin only
* /api/polls [GET]: Retrieve polls
* /api/polls/{pollId} [GET]: Retrieve a poll by ID
* /api/polls/{pollId}/votes [POST]: Cast a vote
> User only