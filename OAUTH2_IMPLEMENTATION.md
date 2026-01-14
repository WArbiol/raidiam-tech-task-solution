# OAuth2 Implementation - Summary

This document details the changes made to protect the API using OAuth2 with Opaque Tokens and Introspection.

## 1. Dependencies (`api/build.gradle`)

The **`spring-boot-starter-oauth2-resource-server`** dependency was added.
*   **Why?** This library contains all the necessary classes to transform the Spring Boot application into a Resource Server, capable of validating tokens received in the `Authorization` header.

## 2. Configuration (`api/src/main/resources/application.properties`)

A new properties file was created to externalize sensitive and environment configurations.

```properties
# Endpoint used to validate if the token is real and active
spring.security.oauth2.resourceserver.opaquetoken.introspection-uri=http://localhost:8081/token/introspect

# Credentials for the API to authenticate itself with the Auth Server during introspection
spring.security.oauth2.resourceserver.opaquetoken.client-id=client1
spring.security.oauth2.resourceserver.opaquetoken.client-secret=abcde12345
```

*   **Why?** Since we are using **Opaque Tokens** (which do not contain readable information by themselves, unlike JWTs), the API needs to ask the Auth Server if the token is valid (**Introspection**). The introspection endpoint is usually protected, requiring the API itself to authenticate (using client-id/secret) to perform the query.

## 3. Security (`api/.../SecurityConfig.java`)

A configuration class (`@Configuration`) was created to define the `SecurityFilterChain`.

*   **`@EnableWebSecurity`**: Enables Spring's web security controls.
*   **`.authorizeHttpRequests(...)`**:
    *   `.anyRequest().authenticated()`: Defines the **Zero Trust** policy (or "closed by default"). No route is public; all require a valid token.
*   **`.oauth2ResourceServer(...)`**:
    *   `.opaqueToken(...)`: Explicitly tells Spring: "Do not try to decode this as a JWT. Use the introspection data configured in `application.properties` to validate this token".

## Flow Summary

1.  The Client (e.g., Postman/Curl) sends a request with `Authorization: Bearer <TOKEN>`.
2.  The Spring Security filter intercepts the request.
3.  It takes the `<TOKEN>` and sends it to `http://localhost:8081/token/introspect`.
4.  If the Auth Server responds "Active: true", the request passes and reaches the Controller (`/api/now`).
5.  If it responds "Active: false" or errors, Spring returns **401 Unauthorized**.
