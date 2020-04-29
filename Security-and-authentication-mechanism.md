## Overview of security mechanism
1. Build an API that registers new users with their name, username, email, and password.

2. Build an API to let users log in using their username/email and password. After validating the user’s credentials, the API should generate a JWT authentication token and return the token in the response.

   > The clients will send this JWT token in the Authorization header of all the requests to access any protected resources.

    **JWT Structure**
    * Base64 (Header)
    * Base64 (Header)
    * HMAC SHA-256

3. Configure Spring security to restrict access to protected resources. For example.
    * APIs for login, signup, and any static resources like images, scripts, and stylesheets should be accessible to everyone.
    * APIs to create a poll, vote to a poll, etc, should be accessible to authenticated users only.

4. Configure Spring security to throw a 401 unauthorized error if a  client tries to access a protected resource without a valid JWT token.

5. Configure Role-based authorization to protect resources on the server.

    **Permission Configuration**
    * Only users  with role “Admin” can create a poll
    * Only users with role “User” can cast a vote.

6. Use parameterized queries to protect against SQL injection attack.

## Configuration File
### **@EnableWebSecurity**
> In SecurityConfig.java
```
@EnableWebSecurity
```
This is the primary spring security annotation that is used to enable web security in a project.
### **@EnableGlobalMethodSecurity**
> In SecurityConfig.java
```
@EnableGlobalMethodSecurity(
        securedEnabled = true,
        jsr250Enabled = true,
        prePostEnabled = true
)
```
This annotation allows us to enable **method level security**

The annotation that we will use is `@PreAuthorize("hasRole('USER')")`.
This annotation decides whether a method can actually be invoked or not. This means that access will only be allowed for users with the role "ROLE_USER"
> See the implementation in UserController.java
```
    @GetMapping("/user/me")
    @PreAuthorize("hasRole('USER') or hasRole('ADMIN')")
    public UserSummary getCurrentUser(@CurrentUser UserPrincipal currentUser) {
        UserSummary userSummary = new UserSummary(currentUser.getId(), currentUser.getUsername(), 
                                                  currentUser.getName());
        return userSummary;
    }
```
> Or the implementation below (In the PollController.java)

```
    @PostMapping
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<?> createPoll(@Valid @RequestBody PollRequest pollRequest) {
        Poll poll = pollService.createPoll(pollRequest);

        URI location = ServletUriComponentsBuilder
                .fromCurrentRequest().path("/{pollId}")
                .buildAndExpand(poll.getId()).toUri();

        return ResponseEntity.created(location)
                .body(new ApiResponse(true, "Poll Created Successfully"));
    }

    @PostMapping("/{pollId}/votes")
    @PreAuthorize("hasRole('USER')")
    public PollResponse castVote(@CurrentUser UserPrincipal currentUser,
                                 @PathVariable Long pollId,
                                 @Valid @RequestBody VoteRequest voteRequest) {
        return pollService.castVoteAndGetUpdatedPoll(pollId, voteRequest, currentUser);
    }
```

### **WebSecurityConfigurerAdapter**
> In SecurityConfig.java
```
public class SecurityConfig extends WebSecurityConfigurerAdapter {
       /*
       * Some Code
       */
}
```
The `SecurityConfig` class in our project extends Spring's implementation of SecurityConfigurerAdapter. We overrides several methods in this class to suits our implementation.
### **UserDetailsService**
> In CustomUserDetailsService.java
```
@Service
public class CustomUserDetailsService implements UserDetailsService {

    @Autowired
    UserRepository userRepository;

    @Override
    @Transactional
    public UserDetails loadUserByUsername(String usernameOrEmail)
            throws UsernameNotFoundException {
        // Let people login with either username or email
        User user = userRepository.findByUsernameOrEmail(usernameOrEmail, usernameOrEmail)
                .orElseThrow(() ->
                        new UsernameNotFoundException("User not found with username or email : " + usernameOrEmail)
                );

        return UserPrincipal.create(user);
    }

    // This method is used by JWTAuthenticationFilter
    @Transactional
    public UserDetails loadUserById(Long id) {
        User user = userRepository.findById(id).orElseThrow(
                () -> new UsernameNotFoundException("User not found with id : " + id)
        );

        return UserPrincipal.create(user);
    }
}
```
Our `CustomUserDetailService` extends the implementation of `UserDetailsService`.

This class allows us to load the users' data from our database to perform role-based checking.

Note that, the `loadUserByUsername()` method returns a `UserDetails` object that Spring Security uses for performing various authentication and role-based validations.

In our implementation, We’ll also define a custom `UserPrincipal` class that will implement Spring's `UserDetails` interface, and return the `UserPrincipal` object from `loadUserByUsername()` method.
### **UserPrincipal**
> In UserPrincipal.java

`UserPricipal` class is the implementation of UserDetails interface. This class is used to create an instance of current users and stores their information in the server memory.

This class is used by `CustomUserDetailService` to create an instance of current users after they successfully log in to the system.

```
public class UserPrincipal implements UserDetails {
    private Long id;

    private String name;

    private String username;

    @JsonIgnore
    private String email;

    @JsonIgnore
    private String password;

    private Collection<? extends GrantedAuthority> authorities;

    public UserPrincipal(Long id, String name, String username, String email, String password, Collection<? extends GrantedAuthority> authorities) {
        this.id = id;
        this.name = name;
        this.username = username;
        this.email = email;
        this.password = password;
        this.authorities = authorities;
    }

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

    /*
    * Other @Overrides methods
    */
}
```

### **JwtAuthenticationEntryPoint**
> In JwtAuthenticationEntryPoint.java
```
@Component
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private static final Logger logger = LoggerFactory.getLogger(JwtAuthenticationEntryPoint.class);
    @Override
    public void commence(HttpServletRequest httpServletRequest,
                         HttpServletResponse httpServletResponse,
                         AuthenticationException e) throws IOException, ServletException {
        logger.error("Responding with unauthorized error. Message - {}", e.getMessage());
        httpServletResponse.sendError(HttpServletResponse.SC_UNAUTHORIZED, e.getMessage());
    }
}
```
With JWT enabled, each authorized user will get a unique token. To tell the server that they are authorized, they need to attach this token to each of the header request they make afterward.
This class will return `401 Unauthorized` response to unauthorized users who try to access protected resources.
### **JwtAuthenticationFilter**
> In JwtAuthenticationFilter.java
```
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Autowired
    private JwtTokenProvider tokenProvider;

    @Autowired
    private CustomUserDetailsService customUserDetailsService;

    private static final Logger logger = LoggerFactory.getLogger(JwtAuthenticationFilter.class);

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
}
```
This class will perform token validation. Once the server receives the request, this class will retrieve the token from the authorization header of the request. After that, it will validate the token, and load the data of the current user's who is associated with the token.

The class `CustomUserDetailsService`, which is mentioned earlier, use the method in this class to retrieve the current user's information from the database to perform role-based checking.
### **AuthenticationManager**
> In AuthController.java

Java Spring provides us a security interface to authenticate the users using our policy.
```
public ResponseEntity<?> authenticateUser(@Valid @RequestBody LoginRequest loginRequest) {

        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        loginRequest.getUsernameOrEmail(),
                        loginRequest.getPassword()
                )
        );

        SecurityContextHolder.getContext().setAuthentication(authentication);

        String jwt = tokenProvider.generateToken(authentication);
        return ResponseEntity.ok(new JwtAuthenticationResponse(jwt));
    }
```
This method is the key to building our login API, which return a valid JWT token to successfully logged in users.

### **HTTP Configuration**
> In SecurityConfig.java
```
@Override
    protected void configure(HttpSecurity http) throws Exception {
        http
                .cors()
                .and()
                .csrf()
                .disable()
                .exceptionHandling()
                .authenticationEntryPoint(unauthorizedHandler)
                .and()
                .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                .and()
                .authorizeRequests()
                .antMatchers("/",
                        "/favicon.ico",
                        "/**/*.png",
                        "/**/*.gif",
                        "/**/*.svg",
                        "/**/*.jpg",
                        "/**/*.html",
                        "/**/*.css",
                        "/**/*.js")
                .permitAll()
                .antMatchers("/api/auth/**")
                .permitAll()
                .antMatchers("/api/user/checkUsernameAvailability", "/api/user/checkEmailAvailability")
                .permitAll()
                .antMatchers(HttpMethod.GET, "/api/polls/**", "/api/users/**")
                .permitAll()
                .anyRequest()
                .authenticated();

        // Add our custom JWT security filter
        http.addFilterBefore(jwtAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class);

    }
```
In this configuration, we allow all users to access the static resources, such as images, or other public API. However, we restrict access to other API to authenticated users only.