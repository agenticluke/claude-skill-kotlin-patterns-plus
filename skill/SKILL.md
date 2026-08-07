---
name: kotlin-patterns
description: Idiomatic Kotlin patterns, best practices, and conventions for building robust, efficient, and maintainable Kotlin applications with coroutines, null safety, and DSL builders.
origin: ECC
---

# Kotlin Development Patterns

> Original skill by ECC. Preserve prominent attribution when redistributing or adapting this skill.

Apply idiomatic Kotlin patterns when writing, reviewing, or refactoring Kotlin application code, libraries, tests, coroutines, and Gradle Kotlin DSL builds.

## Workflow

1. Inspect the module's Kotlin, JVM, Android, coroutine, and Gradle versions before recommending version-specific APIs.
2. Follow the repository's established architecture, formatting, and public API conventions.
3. Identify correctness risks first: nullable values, shared mutable state, blocking calls, leaked coroutine scopes, cancellation handling, and unchecked exceptions.
4. Apply the smallest clear improvement. Do not introduce abstractions solely to demonstrate a pattern.
5. Compile and run relevant tests when tools are available.
6. Report any behavior, API, threading, serialization, or binary-compatibility changes.

## Core Rules

- Use non-nullable types by default.
- Prefer `val`, immutable data, and read-only collection interfaces.
- Model finite states with sealed types and exhaustive `when`.
- Keep coroutine lifetimes owned by a caller, framework component, or explicit application scope.
- Preserve cancellation and avoid blocking coroutine threads.
- Use extension functions when they improve domain readability, not as a substitute for clear ownership.
- Use `@DslMarker` for nested receiver-based DSLs.
- Keep Gradle Kotlin DSL typed, reproducible, and free of secrets.
- Prefer readable code over clever chains of scope functions.
- Do not replace working Java interoperability patterns without checking nullability annotations, checked exceptions, SAM conversion, and platform types.

## Null Safety

Use the type system to express whether absence is valid.

```kotlin
fun requireUser(id: UserId): User =
    userRepository.findById(id)
        ?: throw UserNotFoundException("User ${id.value} not found")

fun userEmail(id: UserId): String? =
    userRepository.findById(id)?.email
```

Choose the result deliberately:

- Return `T?` when absence is ordinary and the caller can handle it.
- Return a domain result when failure needs structured details.
- Throw a specific exception when the contract requires a value.
- Use a documented default only when it is semantically correct.
- Avoid `!!`. If an invariant cannot be represented by types, validate it once at the boundary with `requireNotNull` or `checkNotNull`.

Do not hide invalid data behind misleading defaults:

```kotlin
// Avoid when a missing email is an error.
val email = user.email ?: "unknown@example.com"

// Prefer an explicit contract.
val email = requireNotNull(user.email) {
    "User ${user.id} has no email"
}
```

Treat Java platform types as untrusted at the boundary:

```kotlin
fun normalizeJavaName(raw: String?): String =
    requireNotNull(raw) { "Java API returned a null name" }.trim()
```

Use safe casts only when failure is expected:

```kotlin
val userId = payload["userId"] as? String
```

## Immutability and State

Prefer immutable values and pure transformations.

```kotlin
data class User(
    val id: UserId,
    val name: String,
    val email: Email,
)

fun User.withEmail(email: Email): User = copy(email = email)

val activeUsers: List<User> =
    users.filter(User::isActive)
```

Read-only Kotlin collection interfaces do not guarantee deep immutability. Copy mutable input at ownership boundaries when later mutation would be unsafe:

```kotlin
class Team(members: Collection<User>) {
    val members: List<User> = members.toList()
}
```

Use mutable state only when mutation is local, controlled, and simpler than repeated allocation. Do not expose mutable collections directly.

For concurrent state:

- Protect compound updates with `Mutex`, confinement, atomics, or an appropriate concurrent collection.
- Do not use `@Volatile` as a substitute for atomic compound operations.
- Expose `StateFlow`, not `MutableStateFlow`, from public APIs.

```kotlin
private val _state = MutableStateFlow(ScreenState())
val state: StateFlow<ScreenState> = _state.asStateFlow()

fun select(id: UserId) {
    _state.update { it.copy(selectedUserId = id) }
}
```

## Functions and Control Flow

Use expression bodies for short, single-purpose functions.

```kotlin
fun isAdult(age: Int): Boolean = age >= 18

fun statusMessage(code: Int): String = when (code) {
    200 -> "OK"
    404 -> "Not Found"
    500 -> "Internal Server Error"
    else -> "Unknown status: $code"
}
```

Use block bodies when validation, resource management, logging, or multiple steps make the function clearer.

Prefer early returns over deeply nested branches:

```kotlin
fun displayName(user: User?): String {
    if (user == null) return "Guest"
    if (user.name.isNotBlank()) return user.name
    return user.email.value.substringBefore('@')
}
```

Use named arguments when several adjacent parameters share a type or their meaning is unclear.

## Value Types and Data Classes

Use data classes for values whose equality is based on their contents.

```kotlin
data class CreateUserRequest(
    val name: String,
    val email: Email,
    val role: Role = Role.USER,
)
```

Use value classes for lightweight domain distinctions, while checking framework and serialization support:

```kotlin
@JvmInline
value class UserId(val value: String) {
    init {
        require(value.isNotBlank()) { "UserId cannot be blank" }
    }
}

@JvmInline
value class Email(val value: String) {
    init {
        require(value.count { it == '@' } == 1) {
            "Email must contain one @ character"
        }
    }
}
```

Validation in a value class constructor is intentionally minimal unless the domain has a complete validation specification. Do not imply that a simple check fully validates formats such as email addresses or URLs.

Avoid data classes for entities whose identity, lifecycle, mutability, inheritance, or custom equality semantics conflict with generated `equals`, `hashCode`, `copy`, and `componentN` methods.

## Sealed Hierarchies

Use sealed classes or interfaces when the valid alternatives are closed and known.

```kotlin
sealed interface LoadResult<out T> {
    data class Success<T>(val value: T) : LoadResult<T>
    data class Failure(val error: AppError) : LoadResult<Nothing>
    data object Loading : LoadResult<Nothing>
}

fun <T> LoadResult<T>.valueOrNull(): T? = when (this) {
    is LoadResult.Success -> value
    is LoadResult.Failure,
    LoadResult.Loading -> null
}
```

Keep `when` exhaustive. Avoid an `else` branch for a sealed hierarchy when every subtype can be listed, because `else` hides newly added states.

Use `Result<T>` carefully in public APIs. It is suitable for operation outcomes but does not replace a domain-specific error hierarchy when callers need typed recovery behavior.

For serialized sealed types, define stable discriminator names and test backward compatibility before renaming or moving subclasses.

## Scope Functions

Select scope functions by intent:

- `let`: transform a value or handle a nullable value.
- `apply`: configure an object and return it.
- `also`: perform a small side effect and return the object.
- `run`: execute receiver-based operations and return a result.
- `with`: use a non-null receiver without an extension call.

```kotlin
val normalizedLength: Int? = name?.let { it.trim().length }

val request = RequestBuilder().apply {
    method = "GET"
    timeoutMillis = 2_000
}.build()

val user = createUser(command).also {
    logger.info("Created user {}", it.id)
}
```

Avoid nested scope functions and ambiguous `it` or `this` receivers:

```kotlin
val city = user?.address?.city
city?.let(::println)
```

A normal local variable is preferable when it makes ownership or control flow clearer.

## Extension Functions

Use extensions for cohesive, discoverable operations on a type.

```kotlin
fun String.toSlug(): String =
    lowercase()
        .replace(Regex("[^a-z0-9\\s-]"), "")
        .replace(Regex("\\s+"), "-")
        .trim('-')

fun <T> List<T>.secondOrNull(): T? = getOrNull(1)
```

Keep extensions close to their domain and use restrictive visibility where possible.

Remember:

- Extensions are resolved statically.
- They cannot access private members.
- A member function takes precedence over an extension with the same signature.
- Broad extensions on common types such as `String` can pollute autocomplete and create naming conflicts.
- Avoid extensions with surprising side effects.

## Coroutines

### Structured Concurrency

Use `coroutineScope` when child tasks must succeed or fail together:

```kotlin
suspend fun fetchUserProfile(userId: UserId): UserProfile =
    coroutineScope {
        val user = async { userService.getUser(userId) }
        val posts = async { postService.getPosts(userId) }

        UserProfile(
            user = user.await(),
            posts = posts.await(),
        )
    }
```

Use `supervisorScope` only when one child failure should not automatically cancel its siblings. Handle each failure explicitly.

Do not create unowned scopes or use `GlobalScope`. Accept a scope only when the caller truly owns the lifetime, or create one in a lifecycle-owning component and cancel it during shutdown.

### Dispatchers and Blocking Work

- Do not hard-code dispatchers deep inside reusable business logic unless the function owns the blocking operation.
- Inject dispatchers when deterministic tests or platform-specific execution matters.
- Use `Dispatchers.IO` for blocking I/O.
- Do not wrap naturally suspending APIs in `withContext(Dispatchers.IO)`.
- Use `runBlocking` only at synchronous boundaries such as `main`, command-line entry points, or tests. Never use it inside suspend functions or request handlers.

```kotlin
suspend fun readDocument(path: Path): String =
    withContext(Dispatchers.IO) {
        Files.readString(path)
    }
```

### Cancellation and Cleanup

Cancellation is cooperative. Do not swallow `CancellationException`.

```kotlin
suspend fun loadUser(id: UserId): User =
    try {
        client.fetchUser(id)
    } catch (cancelled: CancellationException) {
        throw cancelled
    } catch (error: IOException) {
        throw UserLoadException(id, error)
    }
```

Use `finally` for cleanup. If cleanup must suspend after cancellation, use a narrowly scoped `withContext(NonCancellable)`.

Add timeouts only when the contract defines what timing out means:

```kotlin
val response = withTimeout(2.seconds) {
    client.fetch()
}
```

Prefer `withTimeoutOrNull` when timeout is an ordinary absence rather than an exception.

## Flow

Use `Flow` for asynchronous streams, not for a single suspend result.

```kotlin
fun observeActiveUsers(): Flow<List<User>> =
    userRepository.observeUsers()
        .map { users -> users.filter(User::isActive) }
        .distinctUntilChanged()
```

Key rules:

- Flows are cold unless converted with `shareIn` or `stateIn`.
- Collect flows from a lifecycle-owned coroutine.
- Use `flowOn` to change upstream execution context, not collector context.
- Use `catch` for upstream failures. It does not catch exceptions thrown by downstream collectors.
- Prefer `collectLatest`, `mapLatest`, or `flatMapLatest` only when cancelling stale work is correct.
- Use buffering and conflation deliberately because they change backpressure behavior.
- Do not emit from arbitrary contexts inside `flow`; use `callbackFlow` for callback APIs.
- Always unregister callbacks in `awaitClose`.

```kotlin
fun observeConnection(): Flow<ConnectionState> = callbackFlow {
    val listener = ConnectionListener { state ->
        trySend(state)
    }

    client.addListener(listener)
    awaitClose { client.removeListener(listener) }
}
```

## Resource Management

Use `use` for `Closeable` resources:

```kotlin
fun readFirstLine(path: Path): String? =
    Files.newBufferedReader(path).use { reader ->
        reader.readLine()
    }
```

Do not return lazy sequences, streams, or iterators backed by a resource that has already been closed. Consume them inside `use` or transfer ownership explicitly.

## DSL Builders

Use receiver lambdas for focused, type-safe configuration. Add `@DslMarker` when receivers can nest.

```kotlin
@DslMarker
annotation class HtmlDsl

@HtmlDsl
class HtmlBuilder {
    private val children = mutableListOf<String>()

    fun body(block: BodyBuilder.() -> Unit) {
        children += BodyBuilder().apply(block).render()
    }

    fun render(): String = children.joinToString(
        prefix = "<html>",
        postfix = "</html>",
    )
}

@HtmlDsl
class BodyBuilder {
    private val children = mutableListOf<String>()

    fun text(value: String) {
        children += escapeHtml(value)
    }

    fun render(): String = children.joinToString(
        prefix = "<body>",
        postfix = "</body>",
    )
}

fun html(block: HtmlBuilder.() -> Unit): String =
    HtmlBuilder().apply(block).render()

val page = html {
    body {
        text("Hello")
    }
}
```

Validate required fields in `build()`. Keep mutable builder state private and return immutable results. Do not build a DSL when a constructor or named arguments are clearer.

## Gradle Kotlin DSL

Use typed APIs and version catalogs where the project already supports them.

```kotlin
plugins {
    kotlin("jvm") version "2.1.20"
}

kotlin {
    jvmToolchain(21)
}

dependencies {
    implementation(libs.kotlinx.coroutines.core)
    testImplementation(kotlin("test"))
}

tasks.test {
    useJUnitPlatform()
}
```

Guidelines:

- Match Kotlin, Java, Android, and Gradle versions supported by the repository.
- Prefer `implementation` unless a dependency is part of the module's public ABI.
- Keep repositories centralized when the build uses dependency management.
- Avoid dynamic versions such as `1.+`.
- Do not place credentials in build scripts or committed properties.
- Use providers for environment-dependent or lazily evaluated configuration.
- Avoid eager task lookup and configuration. Prefer `tasks.named`.
- Do not copy version numbers into multiple modules when a version catalog or convention plugin already owns them.

## API and Interoperability Edge Cases

When changing public Kotlin APIs:

- Check Java call sites, generated overloads, nullability annotations, and JVM names.
- Use `@JvmOverloads` only when Java callers need overloads.
- Use `@JvmStatic` only when static-style Java access is required.
- Consider `@Throws` for checked exceptions consumed from Java or Objective-C.
- Avoid changing default parameters, inline functions, value classes, or sealed subclasses without checking source, binary, and serialization compatibility.
- Do not expose coroutine implementation details such as `MutableStateFlow`, `Deferred`, or internal scopes.
- For multiplatform code, keep platform APIs out of `commonMain` and use `expect` and `actual` only when necessary.

## Testing

Test behavior, cancellation, and boundaries rather than implementation details.

```kotlin
@Test
fun `fetches user and posts`() = runTest {
    val profile = service.fetchUserProfile(UserId("42"))

    assertEquals(UserId("42"), profile.user.id)
    assertEquals(2, profile.posts.size)
}
```

For coroutine tests:

- Use `runTest`.
- Inject test dispatchers or schedulers when code controls dispatchers.
- Advance virtual time explicitly when testing delays, debounce, retries, or timeouts.
- Verify cancellation and cleanup for long-lived jobs and callback flows.
- Avoid real sleeps and timing-sensitive assertions.

## Concrete Usage Example

User request:

> Refactor this repository method to idiomatic Kotlin. It currently returns null, mutates a shared list, and launches a `GlobalScope` coroutine.

Apply this sequence:

1. Inspect callers to determine whether absence is normal or an error.
2. Replace the shared mutable list with an immutable snapshot or protected state.
3. Move asynchronous work into a suspend function or caller-owned scope.
4. Preserve cancellation and isolate blocking I/O.
5. Update affected tests and call sites.
6. Explain any behavior or API changes.

Example result:

```kotlin
class UserRepository(
    private val client: UserClient,
    private val ioDispatcher: CoroutineDispatcher,
) {
    private val _users = MutableStateFlow<List<User>>(emptyList())
    val users: StateFlow<List<User>> = _users.asStateFlow()

    suspend fun refreshUser(id: UserId): User =
        withContext(ioDispatcher) {
            client.fetchUser(id)
        }.also { refreshed ->
            _users.update { current ->
                current.filterNot { it.id == refreshed.id } + refreshed
            }
        }
}
```

This result makes absence explicit in `fetchUser`, removes the unowned coroutine, preserves structured cancellation, protects compound state updates, and exposes read-only observable state.

## Review Checklist

Before finalizing Kotlin changes, verify:

- Nullable values have intentional contracts.
- No new `!!`, unowned coroutine scopes, or swallowed cancellation.
- Shared state is immutable, confined, atomic, or synchronized.
- Blocking operations run on an appropriate dispatcher.
- Sealed hierarchies use exhaustive `when`.
- Scope functions and extensions improve clarity.
- DSL receivers cannot accidentally escape into outer scopes.
- Resources are closed and callback listeners are unregistered.
- Public API, Java interoperability, serialization, and binary compatibility were considered.
- Gradle configuration matches the repository's supported toolchain.
- Relevant compilation, formatting, static analysis, and tests pass.