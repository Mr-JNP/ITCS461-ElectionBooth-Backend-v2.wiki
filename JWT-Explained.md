## What is JSON Web Token

According to the documentation, **JSON Web Token** (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the **HMAC** algorithm) or a public/private key pair using **RSA** or **ECDSA**. [1]

## Motivation for JWT
* **Authorization**: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. 

* **Information Exchange**: JSON Web Tokens are a good way of securely transmitting information between parties. Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are. Additionally, as the signature is calculated using the header and the payload, you can also verify that the content hasn't been tampered with.

## JWT implementation in our Web App
### Authorization
In **authentication**, when the user successfully logs in using their credentials, a JSON Web Token will be returned.

![Figure 1](https://github.com/Mr-JNP/ITCS461-ElectionBooth-BackEnd/blob/master/lzhrko3j6l8uut86tkz1.png)


Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the **Authorization header** using the **Bearer** schema. The content of the header should look like the following:

```
Authorization: Bearer <token>
```

### Information Exchange
JWT also plays an essential role in cheating protection. We use JWT for integrity checking to ensure that the vote comes from the right users.

**PollController.java**
```
@PostMapping("/{pollId}/votes")
    @PreAuthorize("hasRole('USER')")
    public PollResponse castVote(@CurrentUser UserPrincipal currentUser,
                                 @PathVariable Long pollId,
                                 @Valid @RequestBody VoteRequest voteRequest) {
        return pollService.castVoteAndGetUpdatedPoll(pollId, voteRequest, currentUser);
    }
```

As you can see here, we use an instance of `UserPricipal` as voter identification.
This `UserPricipal` class allows us to retrieve the data of the user when given a valid JWT.

**CustomUserDetailService.java**
```
@Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        try {
            String jwt = getJwtFromRequest(request);

            if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt)) {
                Long userId = tokenProvider.getUserIdFromJWT(jwt);

                UserDetails userDetails = customUserDetailsService.loadUserById(userId);
                UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

                SecurityContextHolder.getContext().setAuthentication(authentication);
            }
        } catch (Exception ex) {
            logger.error("Could not set user authentication in security context", ex);
        }

        filterChain.doFilter(request, response);
    }

    private String getJwtFromRequest(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (StringUtils.hasText(bearerToken) && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7, bearerToken.length());
        }
        return null;
    }
```
> Retrieve JWT from the request, validate it, and retrieve the user detail from the database using the token.

**UserPrincipal.java**
```
    public static UserPrincipal create(User user) {
        List<GrantedAuthority> authorities = user.getRoles().stream().map(role ->
                new SimpleGrantedAuthority(role.getName().name())
        ).collect(Collectors.toList());

        return new UserPrincipal(
                user.getId(),
                user.getName(),
                user.getUsername(),
                user.getEmail(),
                user.getPassword(),
                authorities
        );
    }
```
> Create an instance of the current user logged in with the valid token. Additionally, to make it easier to refer to the current user, we will define the `@CurrentUser` annotation.



Moreover, if the attacker tries to tamper with the JWT body, we can detect the token authenticity (Using HMAC-SHA256) by comparing the Hash of the JWT (Header and Payload)and the signature attached in the JWT.

**JWT Structure**

```xxxxxxx.yyyyyyyyyyyy.zzzzzzz```

Where:<br>
x = Header(Base64Url)<br>y = Payload(Base64Url)<br>z = Signature(HMAC-SHA256)

**JwtTokenProvider.java**
```
public boolean validateToken(String authToken) {
        try {
            Jwts.parser().setSigningKey(jwtSecret).parseClaimsJws(authToken);
            return true;
        } catch (SignatureException ex) {
            logger.error("Invalid JWT signature");
        } catch (MalformedJwtException ex) {
            logger.error("Invalid JWT token");
        } catch (ExpiredJwtException ex) {
            logger.error("Expired JWT token");
        } catch (UnsupportedJwtException ex) {
            logger.error("Unsupported JWT token");
        } catch (IllegalArgumentException ex) {
            logger.error("JWT claims string is empty.");
        }
        return false;
    }
```


As a result, we can ensure that the vote really comes from the right user.

## References:
<br>[1] Introduction to JSON Web Tokens: https://jwt.io/introduction/
<br>[2] Figure 1: https://dev.to/mattgahrns/what-is-a-jwt-fb5