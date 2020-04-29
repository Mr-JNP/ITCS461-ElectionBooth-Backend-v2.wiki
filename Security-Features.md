## Overview of Security Requirement
According to the project description, the security features that the application needs to maintain are as follows:
### 1. Voter authentication
> Only authenticated users are allowed to access protected resources.
### 2. Repeated voting protection
> Each user can only vote once.
### 3. Anonymity of voting
> No party should be able to associate the vote with the users.

## Voter authentication
1. Build an API that registers new users with their name, username, email, and password.
2. Build an API to let users log in using their username/email and password. After validating the user’s credentials, the API should generate a JWT authentication token and return the token in the response.
3. Configure Spring security to restrict access to protected resources.
> Only logged in users are allowed to cast votes
![](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/Screen%20Shot%202563-04-29%20at%2014.10.57.jpeg) 
4. Configure Spring security to throw a 401 unauthorized error if a  client tries to access a protected resource without a valid JWT token.
5. Configure Role-based authorization to protect resources on the server.
> Only users with `ROLE_ADMIN` are allowed to create polls.
![](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/Screen%20Shot%202563-04-29%20at%2014.12.04.jpeg)

See detail implementation of [Security and authentication mechanism](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/Security-and-authentication-mechanism)

## Repeated Voting Protection
Each user can only vote once. In this implementation, we defined an integrity constraint in the database schema. If a user tries to repeatedly vote, the system will throw an exception.

**Integrity Constraint**
```
@Entity
@Table(name = "votes", uniqueConstraints = {
        @UniqueConstraint(columnNames = {
                "poll_id",
                "user_id"
        })
})
```

**Exception Handling**

```
try {
    vote = voteRepository.save(vote);
    choiceVote = choiceVoteRepository.save(choiceVote);
} catch (DataIntegrityViolationException ex) {
    logger.info("User {} has already voted in Poll {}", currentUser.getId(), pollId);
    throw new BadRequestException("Sorry! You have already cast your vote in this poll");
}
```

> This is an example case when the user tries to repeatedly cast a vote.
![](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/Screen%20Shot%202563-04-29%20at%2013.56.13.jpeg)

## Anonymity of voting
We separate the vote requests and store them in 2 tables.
1. `Vote`: This table keeps track of users' voting status.
2. `ChoiceVote`: This table keeps track of the choice that users have chosen.

With no foreign keys, we cannot associate votes with users.