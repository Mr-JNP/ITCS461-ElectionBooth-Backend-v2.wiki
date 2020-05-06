## Overview of Security Requirement
According to the project description, the security features that the application needs to maintain are as follows:
### 1. Voter authentication and authorization
> Only authenticated users are allowed to access protected resources.

### 2. Repeated voting protection
> Each user can only vote once.

### 3. Anonymity of voting
> No party should be able to associate the vote with the users.

### 4. Communication Security
> Use SSL to establish a secure communication channel between the server and the client.

### 5. Cheating Protection
> Use JWT to verify the authenticity of the vote.

## Voter authentication and authorization
1. Build an API that registers new users with their name, username, email, and password.

2. Build an API to let users log in using their username/email and password. After validating the user’s credentials, the API should generate a JWT authentication token and return the token in the response.

![Figure 1](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/lzhrko3j6l8uut86tkz1.png)

3. Configure Spring security to restrict access to protected resources.

> Only logged in users are allowed to cast votes
![](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/Screen%20Shot%202563-04-29%20at%2014.10.57.jpeg) 

4. Configure Spring security to throw a 401 unauthorized error if a  client tries to access a protected resource without a valid JWT token. [JWT Explained](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/JWT-Explained)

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

## Communication Security
We implemented SSL on our web application using Spring Security. And of course, we will use a self-signed certificate.

With SSL implemented, the client and server first establish a secure encrypted TCP connection (via the SSL/TLS protocol), and then the client will send the HTTP request (GET, POST, DELETE...) over that encrypted TCP connection.

In order to use SSl we need to create a way for the server and client to exchange the key.
<br> We have to generate an RSA key pair for this. 
```
keytool -genkeypair -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore keystore.p12 -validity 365
```
> The generated key will be stored in the file `keystore.p12`.<br> A PKCS12(Public-Key Cryptography Standards) defines an archive-file format for storing server certificates, intermediate certificate if any, and private key into a single encryptable file.

Next, we have to config out application properties to enable our SSL implementation.

```
server.port=8443
server.ssl.key-store-type=PKCS12
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=SuperSecretPassword
security.require-ssl=true
```

After this, we have to create a configuration file to redirect all HTTP requests to go through the specified port.

**ServerConfig.java**
```
@Configuration
public class ServerConfig {

    @Bean
    public ServletWebServerFactory servletContainer() {
        TomcatServletWebServerFactory tomcat = new TomcatServletWebServerFactory() {
            @Override
            protected void postProcessContext(Context context) {
                SecurityConstraint securityConstraint = new SecurityConstraint();
                securityConstraint.setUserConstraint("CONFIDENTIAL");
                SecurityCollection collection = new SecurityCollection();
                collection.addPattern("/*");
                securityConstraint.addCollection(collection);
                context.addConstraint(securityConstraint);
            }
        };
        tomcat.addAdditionalTomcatConnectors(getHttpConnector());
        return tomcat;
    }

    private Connector getHttpConnector() {
        Connector connector = new Connector(TomcatServletWebServerFactory.DEFAULT_PROTOCOL);
        connector.setScheme("http");
        connector.setPort(8080);
        connector.setSecure(false);
        connector.setRedirectPort(8443);
        return connector;
    }
}
```
> In our implementation, we use a "Tomcat", an embedded server, to do redirect the HTTP connection to the secure channel.

Moreover, we will have to include this in our HTTP configuration as well.

**SercufityConfig.java**
```
http.requiresChannel().anyRequest().requiresSecure();
```
> We will add these lines of codes to enable HTTPS requests.

## Cheating Protection
We must check the authenticity of the vote, and we will use JWT for that. With JWT, User A cannot cast a vote for User B because when casting vote users are required to attach a specific token issue for them or the system will not allow the vote. If the user tries to modify the token, we can use the signature of the token to check whether the token is authentic or not.

![](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/ProjectStructure-API%20-%20Cast%20a%20vote.jpg)

[See the detailed implementation](https://github.com/Mr-JNP/ITCS461-ElectionBooth-Backend-v2/wiki/JWT-Explained)

And that's it.