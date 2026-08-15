<html><head></head><body><h1>Java Coding Interview Questions — Mid-Level, German Market (Non-FAANG)</h1>
<p>Compiled from Glassdoor Germany, LeetCode Discuss, Blind, Medium interview writeups, German forums (java-forum.org, fachinformatiker.de, gutefrage), and German recruiter blogs (Ratbacher, tech-careers.de).</p>
<p><strong>The single most important thing to understand:</strong> German non-FAANG companies do not test you on LeetCode Hard. They test whether you can write <em>clean, tested, production-shaped Java</em>. The two rounds that actually reject people are the <strong>take-home / case study</strong> and the <strong>live pair-programming session</strong>. Grinding trees and DP is the wrong prep. Writing a well-structured Spring Boot service with tests in 4 hours is the right prep.</p>
<hr>
<h2>Part 0 — The formats you will actually face</h2>

Format | Frequency in DE | Who does it
-- | -- | --
Take-home project (4h–7 days) | Very high | Check24, Trivago, N26, Zalando, startups, Mittelstand
Live coding / pair programming (45–90 min) | Very high | Check24, N26, adesso, Zalando, most Mittelstand
Fachgespräch (deep verbal technical Q&A, no code) | Very high | Consultancies (adesso, msg, Capgemini, Senacor), Mittelstand, DB Systel, insurance/banking
Codility / HackerRank online screen | Medium | Zalando, Delivery Hero, larger corporates
Whiteboard / paper coding | Low-medium | Older Mittelstand, some corporates
Code review / debug-this-code round | Medium | Quality-focused shops, consultancies
LLD / OO modelling | Medium-high | Check24, N26, SAP, automotive
Light system design | Medium | Zalando, N26, Delivery Hero, Trivago
Bewerber-Case / business case | Medium | msg, consultancies


<p><strong>Language note:</strong> Mittelstand, insurance, banking, public sector, automotive and consultancies often run the interview in German. Berlin startups, Zalando, N26, Delivery Hero, Trivago, SAP run in English. Prepare to explain <code>HashMap</code> internals in German if you're targeting the first group — practise the vocabulary: <em>Schnittstelle</em> (interface), <em>Vererbung</em> (inheritance), <em>Kapselung</em> (encapsulation), <em>Nebenläufigkeit</em> (concurrency), <em>Ausnahmebehandlung</em> (exception handling), <em>Entwurfsmuster</em> (design pattern), <em>Abhängigkeitsinjektion</em> (dependency injection), <em>Testabdeckung</em> (test coverage).</p>
<hr>
<h2>Part 1 — Live-coding warm-ups (Strings, arrays, collections)</h2>
<p>These are the 5–15 minute openers. Almost always screen-share in an IDE or a shared doc. Solve them <strong>twice</strong>: once with a classic loop, once with Streams. Interviewers frequently ask for the second version after you finish the first.</p>
<h3>Strings</h3>
<ol>
<li>Reverse a string without using <code>StringBuilder.reverse()</code>.</li>
<li>Reverse the words in a sentence, keeping the words themselves intact.</li>
<li>Check whether a string is a palindrome (ignore case and non-alphanumerics).</li>
<li>Check whether two strings are anagrams.</li>
<li>Find the first non-repeating character in a string.</li>
<li>Find the first repeated character in a string.</li>
<li>Print all duplicate characters in a string with their counts.</li>
<li>Count the occurrences of each character (<code>Map&lt;Character, Long&gt;</code>).</li>
<li>Count the vowels and consonants in a string.</li>
<li>Remove all duplicate characters, preserving original order.</li>
<li>Remove all whitespace from a string (3 different ways).</li>
<li>Capitalise the first letter of every word.</li>
<li>Print the first letter of every word in a string.</li>
<li>Check if a string contains any repeated characters (asked at CHECK24-style screens).</li>
<li>Find the longest word in a sentence.</li>
<li>Find the longest substring without repeating characters.</li>
<li>Compress a string: <code>aaabbc</code> → <code>a3b2c1</code>.</li>
<li>Check whether a string of brackets/parentheses is balanced.</li>
<li>Validate whether a given string expression is syntactically valid (asked at SAP).</li>
<li>Count the number of times a given word appears across a list of sentences.</li>
<li>Group a list of words by their first character.</li>
<li>Group a list of words by their length.</li>
<li>Sort a list of strings by length, then alphabetically.</li>
<li>Join a list of strings with a custom prefix, suffix and delimiter.</li>
<li>Find all strings in a list that start with a digit.</li>
<li>Convert a sentence to title case / camelCase / snake_case.</li>
<li>Check if one string is a rotation of another.</li>
<li>Implement your own <code>String.split()</code>.</li>
<li>Find the most frequent word in a paragraph.</li>
<li>Validate an email / German postcode / IBAN with a regex.</li>
</ol>
<h3>Arrays &amp; numbers</h3>
<ol start="31">
<li>FizzBuzz (still extremely common in Germany, do not be surprised).</li>
<li>Find the second-largest element in an array — without sorting.</li>
<li>Find the second-smallest element.</li>
<li>Find the missing number in an array of 1..n.</li>
<li>Find the duplicate number(s) in an array.</li>
<li>Find all pairs in an array that sum to a target.</li>
<li>Move all zeros to the end, preserving order.</li>
<li>Rotate an array by k positions in place.</li>
<li>Merge two sorted arrays into one sorted array.</li>
<li>Merge two <em>unsorted</em> arrays into a single sorted array using Streams.</li>
<li>Find the intersection / union of two arrays.</li>
<li>Find the maximum difference between two elements (buy low, sell high).</li>
<li>Find the max profit / best time to buy and sell a stock (asked at SAP).</li>
<li>Container with most water / max area (asked at SAP).</li>
<li>Find the maximum sum subarray (Kadane).</li>
<li>Reverse an array in place.</li>
<li>Find the frequency of each element in an array.</li>
<li>Separate even and odd numbers into two lists.</li>
<li>Find the sum / average of all even numbers in a list.</li>
<li>Find the max and min of a list in a single pass.</li>
<li>Check whether a number is an Armstrong number.</li>
<li>Check whether a number is prime; print primes up to n.</li>
<li>Print the Fibonacci series (iterative, recursive, and with <code>Stream.iterate</code>).</li>
<li>Factorial (iterative + recursive + <code>reduce</code>).</li>
<li>Reverse an integer's digits.</li>
<li>Sum the digits of a number until a single digit remains.</li>
<li>Check if a number is a perfect square <strong>without</strong> using <code>sqrt</code>, <code>*</code> or <code>/</code> (asked at SAP).</li>
<li>Swap two numbers without a temporary variable.</li>
<li>Convert an integer to a spreadsheet column name (A, B, ... Z, AA, AB).</li>
<li>Bitwise problems with XOR — find the single non-duplicated element.</li>
<li>Convert decimal to binary and back, without library methods.</li>
<li>Print a star/number pyramid pattern (still asked at German corporates and consultancies).</li>
<li>Given a list of ints, print those that are multiples of 5.</li>
<li>Sort a list of decimals in reverse order.</li>
<li>Get the last element of an array/stream.</li>
</ol>
<h3>Collections</h3>
<ol start="66">
<li>Sort a <code>Map</code> by value; then by key.</li>
<li>Sort a list of objects by multiple fields (<code>Comparator.comparing().thenComparing()</code>).</li>
<li>Remove duplicates from a <code>List</code> while preserving order.</li>
<li>Find the elements common to two lists.</li>
<li>Convert a <code>List</code> to a <code>Map</code> keyed by an object field, handling duplicate keys.</li>
<li>Convert a <code>Map</code> to a <code>List</code> of its entries sorted by value.</li>
<li>Given <code>List&lt;Employee&gt;</code>, group by department.</li>
<li>Given <code>List&lt;Employee&gt;</code>, find the highest-paid employee per department.</li>
<li>Given <code>List&lt;Employee&gt;</code>, compute the average salary per department.</li>
<li>Given <code>List&lt;Employee&gt;</code>, count employees per department and sort by count.</li>
<li>Given <code>List&lt;Employee&gt;</code>, find the second-highest salary.</li>
<li>Given <code>List&lt;Employee&gt;</code>, partition into two groups (e.g. salary above/below a threshold).</li>
<li>Flatten a <code>List&lt;List&lt;Integer&gt;&gt;</code> into a single list.</li>
<li>Flatten a nested object graph (orders → items) with <code>flatMap</code>.</li>
<li>Find the k most frequent elements.</li>
<li>Implement an LRU cache (asked at Trivago — <code>LinkedHashMap</code> or map + doubly-linked list).</li>
<li>Write a custom <code>Comparator</code> and explain the contract with <code>equals</code>.</li>
<li>Explain and demonstrate why a mutable key breaks a <code>HashMap</code>.</li>
<li>Implement <code>equals()</code> and <code>hashCode()</code> correctly for a value class, then show what happens in a <code>HashSet</code> if you get it wrong.</li>
</ol>
<hr>
<h2>Part 2 — Core Java "explain, then show me" questions</h2>
<p>These are the Fachgespräch bread and butter. Expect follow-ups until you hit the edge of your knowledge — that is deliberate, and it is normal to reach it.</p>
<h3>Collections internals</h3>
<ol start="85">
<li>How does <code>HashMap</code> work internally? (Asked at <strong>Trivago, N26, SAP</strong> — near-universal.)</li>
<li>What changed in <code>HashMap</code> in Java 8 (treeification at 8 nodes)?</li>
<li><code>HashMap</code> vs <code>Hashtable</code> vs <code>ConcurrentHashMap</code> vs <code>SynchronizedMap</code>.</li>
<li>How does <code>ConcurrentHashMap</code> achieve thread safety without locking the whole map?</li>
<li><code>ArrayList</code> vs <code>LinkedList</code> — and when would you actually pick <code>LinkedList</code>?</li>
<li>How does <code>ArrayList</code> grow? What is the resize cost?</li>
<li><code>HashSet</code> vs <code>TreeSet</code> vs <code>LinkedHashSet</code>.</li>
<li><code>Comparable</code> vs <code>Comparator</code>.</li>
<li>Fail-fast vs fail-safe iterators; what is <code>ConcurrentModificationException</code> and how do you avoid it?</li>
<li>What is a B-Tree and where is it used? (Asked at <strong>CHECK24</strong>.)</li>
<li>What happens if <code>hashCode()</code> always returns the same value?</li>
</ol>
<h3>OOP &amp; language</h3>
<ol start="96">
<li>Abstract class vs interface — and what changed with Java 8 default methods. (Asked at <strong>Siemens</strong>, and in nearly every German interview.)</li>
<li>Why does Java not support multiple inheritance of classes? How do default methods create a diamond problem, and how is it resolved?</li>
<li>Explain SOLID with an example from your own code.</li>
<li>Overloading vs overriding; can you override a static method?</li>
<li>What are generics, why type erasure, and what is a bounded wildcard? (<code>? extends</code> vs <code>? super</code>.)</li>
<li><code>final</code>, <code>finally</code>, <code>finalize</code>.</li>
<li><code>static</code> blocks — can code run before <code>main()</code>? (Classic German corporate question.)</li>
<li>How do you prevent a class from being subclassed? Three ways.</li>
<li>Checked vs unchecked exceptions — and your opinion on which to use in a service layer.</li>
<li>Custom exceptions: when and how.</li>
<li>Try-with-resources and <code>AutoCloseable</code>.</li>
<li><code>String</code> vs <code>StringBuilder</code> vs <code>StringBuffer</code>; why is <code>String</code> immutable; what is the string pool?</li>
<li><code>==</code> vs <code>.equals()</code>; the <code>equals</code>/<code>hashCode</code> contract.</li>
<li>Pass-by-value vs pass-by-reference in Java.</li>
<li>Shallow vs deep copy; how do you deep-copy an object?</li>
<li>Immutability: write an immutable class with a <code>List</code> field, correctly.</li>
<li>Records, sealed classes, <code>var</code>, pattern matching for <code>switch</code>, text blocks — what have you used?</li>
<li>What did you gain migrating from Java 8 → 11 → 17 → 21? (Asked in Munich as <em>"migrate a project from Java 11 to Java 17"</em>.)</li>
<li>Virtual threads (Java 21) — what problem do they solve?</li>
</ol>
<h3>Java 8+ functional</h3>
<ol start="115">
<li>What is a functional interface? Name the built-in ones and their signatures.</li>
<li><code>map</code> vs <code>flatMap</code>.</li>
<li>Intermediate vs terminal operations; what is lazy evaluation?</li>
<li><code>findFirst()</code> vs <code>findAny()</code>.</li>
<li><code>Optional</code> — correct use, and why <code>Optional.get()</code> is a smell.</li>
<li><code>Collectors.groupingBy</code> with a downstream collector — write one.</li>
<li><code>reduce</code> vs <code>collect</code>.</li>
<li>Parallel streams — when do they help, when do they hurt? (Asked at <strong>Trivago</strong>.)</li>
<li>Method references — the four kinds.</li>
<li>Can you use <code>this</code> inside a lambda? What does it refer to?</li>
<li>Write a lambda for a custom functional interface you define yourself.</li>
</ol>
<h3>JVM &amp; memory</h3>
<ol start="126">
<li>How does the JVM work? Class loading, bytecode, JIT. (Asked at <strong>Trivago</strong>.)</li>
<li>Heap vs stack; what lives where.</li>
<li>Garbage collection: generations, which collectors you know, what <code>System.gc()</code> actually does.</li>
<li>What causes a memory leak in Java? Give a concrete example.</li>
<li><code>OutOfMemoryError</code> vs <code>StackOverflowError</code>.</li>
<li>How would you diagnose high memory usage in production? (Tools: heap dump, VisualVM, JFR, <code>jcmd</code>.)</li>
<li>What is the <code>ClassLoader</code> hierarchy?</li>
</ol>
<hr>
<h2>Part 3 — Concurrency (heavily weighted in DE — fintech, automotive, banking)</h2>
<p>Trivago rejected a candidate specifically for weaker multithreading knowledge. Siemens and Bosch push hard here too.</p>
<ol start="133">
<li>Thread lifecycle; <code>Runnable</code> vs <code>Callable</code>.</li>
<li><code>synchronized</code> method vs block; what object is locked?</li>
<li>What does <code>volatile</code> guarantee — and what does it not?</li>
<li>Write a thread-safe singleton three ways (double-checked locking, enum, static holder).</li>
<li>Implement the producer-consumer problem with <code>wait()</code>/<code>notify()</code>.</li>
<li>Rewrite it with <code>BlockingQueue</code>.</li>
<li>Write code that deadlocks; then fix it. (Asked at <strong>SAP</strong>.)</li>
<li>Deadlock vs livelock vs starvation vs race condition.</li>
<li><code>ExecutorService</code>: fixed vs cached vs scheduled pool; how do you size a pool?</li>
<li><code>Future</code> vs <code>CompletableFuture</code>; chain two async calls and handle the failure of one.</li>
<li><code>ReentrantLock</code> vs <code>synchronized</code>; <code>tryLock</code> with timeout.</li>
<li><code>AtomicInteger</code> and CAS — implement a thread-safe counter without locks.</li>
<li>Implement a thread-safe cache with <code>ConcurrentHashMap.computeIfAbsent</code>.</li>
<li><code>CountDownLatch</code> vs <code>CyclicBarrier</code> vs <code>Semaphore</code> — implement a rate limiter with <code>Semaphore</code>.</li>
<li>Print numbers 1–100 with two threads alternating odd/even.</li>
<li>Print A1B2C3... with two threads.</li>
<li>Is <code>ArrayList</code> thread-safe? How do you make it safe, and what does that cost?</li>
<li>What is the Java Memory Model / happens-before?</li>
<li><code>ThreadLocal</code> — a use case and the leak risk in a thread pool.</li>
<li>Why is <code>@Transactional</code> + <code>@Async</code> on the same method a trap?</li>
</ol>
<hr>
<h2>Part 4 — Spring Boot (the practical core of every German backend interview)</h2>
<h3>Verbal</h3>
<ol start="153">
<li>What does Spring Boot auto-configuration actually do?</li>
<li>IoC and dependency injection — constructor vs field vs setter, and why constructor wins.</li>
<li>Bean scopes; what is the default; is a singleton bean thread-safe?</li>
<li>Bean lifecycle and <code>@PostConstruct</code> / <code>@PreDestroy</code>.</li>
<li><code>@Component</code> vs <code>@Service</code> vs <code>@Repository</code> vs <code>@Controller</code> — is there a functional difference?</li>
<li><code>@RestController</code> vs <code>@Controller</code>; what does <code>@ResponseBody</code> do?</li>
<li>How does a request actually flow through Spring MVC (DispatcherServlet → HandlerMapping → …)? (Asked at <strong>SAP</strong>: <em>"how does request mapping take place internally?"</em>)</li>
<li><code>@Transactional</code>: propagation levels, isolation levels, and why it silently fails on self-invocation and private methods.</li>
<li>How does Spring AOP work; proxies (JDK dynamic vs CGLIB).</li>
<li><code>@Qualifier</code>, <code>@Primary</code>, and resolving multiple bean candidates.</li>
<li>Profiles and externalised configuration; property precedence order.</li>
<li><code>@ConfigurationProperties</code> vs <code>@Value</code>.</li>
<li>Global exception handling with <code>@ControllerAdvice</code> / <code>@ExceptionHandler</code>.</li>
<li>Bean validation: <code>@Valid</code>, <code>@NotNull</code>, custom validators.</li>
<li>Actuator — which endpoints do you expose in production and which do you not?</li>
<li>Spring Security basics: filter chain, authentication vs authorisation, JWT flow, method-level security. (Explicitly asked in <strong>Munich</strong>.)</li>
<li>Spring Data JPA: derived queries, <code>@Query</code>, projections, <code>Pageable</code>.</li>
<li>Spring Boot 2 → 3 migration: what breaks? (<code>javax</code> → <code>jakarta</code>.)</li>
</ol>
<h3>Live-coding tasks</h3>
<ol start="171">
<li>Build a CRUD REST API for an entity from scratch, right now, in the IDE.</li>
<li>Add pagination and sorting to an existing list endpoint.</li>
<li>Add filtering/search by query parameter.</li>
<li>Design the REST endpoints for a given domain — get the verbs and status codes right. (Asked at <strong>SAP</strong>: <em>"what are the best ways to design a REST API?"</em>)</li>
<li>Which HTTP status code for: created, no content, validation failure, not authenticated, not authorised, conflict, rate-limited? (Asked at <strong>CHECK24</strong> as plain HTTP status questions.)</li>
<li>Implement idempotency for a POST endpoint (payments context — big at N26 and any fintech).</li>
<li>Add a global exception handler returning a consistent error body.</li>
<li>Consume a third-party REST API with <code>RestTemplate</code>/<code>WebClient</code>, map the JSON, handle timeouts and retries.</li>
<li>Add caching to an expensive method (<code>@Cacheable</code>) and discuss eviction.</li>
<li>Write a scheduled job that polls and persists data (<code>@Scheduled</code>).</li>
<li>Implement optimistic locking with <code>@Version</code> and explain the conflict path.</li>
<li>Add an outbox pattern / publish a domain event.</li>
<li>Wire up a Kafka consumer; handle a poison message. (Asked at <strong>Trivago, Delivery Hero</strong>.)</li>
<li>Explain and implement API versioning.</li>
<li>Write a filter/interceptor that logs a correlation ID across the request.</li>
</ol>
<hr>
<h2>Part 5 — SQL &amp; persistence (frequently the round people fail)</h2>
<p>Glassdoor Germany reports candidates passing the Java part and failing the SQL part. Do not skip this.</p>
<ol start="186">
<li>Second-highest salary — three ways (subquery, <code>LIMIT/OFFSET</code>, window function).</li>
<li>Nth-highest salary per department using <code>DENSE_RANK()</code>.</li>
<li>Find duplicate rows and delete all but one.</li>
<li>Customers who have <strong>not</strong> paid in the last 3 months (given <code>Customer</code> + <code>Payment</code> tables). — reported verbatim from a German interview.</li>
<li>Join 3+ tables and filter on conditions across them (asked at <strong>SAP</strong>).</li>
<li><code>INNER</code> vs <code>LEFT</code> vs <code>RIGHT</code> vs <code>FULL OUTER</code> — draw the result sets.</li>
<li><code>WHERE</code> vs <code>HAVING</code>; <code>GROUP BY</code> with aggregate + filter.</li>
<li><code>UNION</code> vs <code>UNION ALL</code>.</li>
<li>Self-join: find employees who earn more than their manager.</li>
<li>Running total / cumulative sum with a window function.</li>
<li>Top N per group.</li>
<li>Write a CTE and explain when it beats a subquery.</li>
<li>What is an index, when does it help, when does it hurt? What is a composite index and does column order matter?</li>
<li>Why is my query slow? Walk me through <code>EXPLAIN</code>.</li>
<li>ACID; isolation levels and the anomalies each prevents (dirty/non-repeatable/phantom).</li>
<li>Pessimistic vs optimistic locking.</li>
<li>SQL vs NoSQL — when would you choose which? (Asked at <strong>Trivago</strong>.)</li>
<li>Sharding and consistent hashing (asked at <strong>Trivago</strong>).</li>
<li>Normalisation to 3NF, and when you'd deliberately denormalise.</li>
<li>JPA: <code>LAZY</code> vs <code>EAGER</code>; the N+1 problem — demonstrate it and fix it three ways (<code>JOIN FETCH</code>, <code>@EntityGraph</code>, batch size).</li>
<li>Persistence context / first-level cache; <code>merge</code> vs <code>persist</code> vs <code>save</code>.</li>
<li>Entity lifecycle states: transient, managed, detached, removed.</li>
<li><code>@OneToMany</code> bidirectional mapping — who owns the relationship?</li>
<li>Why is <code>CascadeType.REMOVE</code> dangerous?</li>
<li>Flyway/Liquibase — how do you handle a schema migration with zero downtime?</li>
</ol>
<hr>
<h2>Part 6 — Testing (a genuine German differentiator)</h2>
<p>German teams take testing seriously and often score it explicitly in the take-home. Candidates who submit a working solution with no tests get rejected.</p>
<ol start="211">
<li>Write unit tests for the method you just implemented. (This follow-up is near-guaranteed in live coding — <strong>N26</strong> explicitly asks for it.)</li>
<li>Unit vs integration vs end-to-end — where do you draw the lines?</li>
<li>Mock vs stub vs spy vs fake.</li>
<li>Mockito: <code>@Mock</code> vs <code>@InjectMocks</code>; <code>when/thenReturn</code> vs <code>doReturn</code>.</li>
<li>How do you verify an interaction, and how do you capture arguments (<code>ArgumentCaptor</code>)?</li>
<li>Test an exception path.</li>
<li><code>@SpringBootTest</code> vs <code>@WebMvcTest</code> vs <code>@DataJpaTest</code> — and why the slice tests matter.</li>
<li><code>MockMvc</code>: write a test for a controller endpoint.</li>
<li>Testcontainers — spin up a real Postgres for an integration test.</li>
<li>Parameterised tests with JUnit 5.</li>
<li>How do you test time-dependent code? (Inject a <code>Clock</code>.)</li>
<li>How do you test concurrent code?</li>
<li>What is your view on code coverage as a metric?</li>
<li>Explain TDD; would you actually use it here? (Some German shops will ask you to do the take-home TDD-style.)</li>
<li>WireMock for stubbing an external API.</li>
</ol>
<hr>
<h2>Part 7 — Code review, debugging &amp; refactoring rounds</h2>
<p>A distinctly European format: they hand you 100–200 lines of bad code and watch you.</p>
<ol start="226">
<li>"Here is a pull request. Review it." — call out naming, nulls, mutability, missing tests, swallowed exceptions, N+1, resource leaks, thread safety.</li>
<li>"This code has a bug. Find it." — usually off-by-one, mutable shared state, or <code>equals</code>/<code>hashCode</code>.</li>
<li>"This endpoint is slow in production. How do you investigate?"</li>
<li>"Refactor this 200-line method." — extract method, replace conditional with polymorphism, introduce value objects.</li>
<li>"This class has 12 constructor parameters. Fix it."</li>
<li>"Remove the duplication between these two services."</li>
<li>"This code compiles but is not thread-safe. Where?"</li>
<li>"Convert this imperative loop to Streams" — and then: "was that actually an improvement?"</li>
<li>What is technical debt and how do you argue for paying it down with a product owner?</li>
<li>What does Clean Code mean to you? (adesso and consultancies list Clean Code explicitly in job ads — expect the question.)</li>
</ol>
<hr>
<h2>Part 8 — Low-level / object-oriented design (30–60 min, code or UML)</h2>
<p>You are graded on class boundaries, interfaces, enums, and whether you can extend the design when they add a requirement halfway through.</p>
<ol start="236">
<li>Design a parking lot (fees, spot types, entry/exit).</li>
<li>Design a vending machine (state pattern, coin return).</li>
<li>Design an ATM. — <em>Directly relevant to your Diebold Nixdorf background; lead with it if it comes up.</em></li>
<li>Design a coffee machine with configurable drinks.</li>
<li>Design an elevator system.</li>
<li>Design a library lending system.</li>
<li>Design a chess board / game (asked at <strong>SAP</strong>, ran 30 minutes).</li>
<li>Design a deck of cards and a shuffle.</li>
<li>Design a hotel booking domain model (Trivago-adjacent).</li>
<li>Design a shopping cart with discount rules.</li>
<li>Design a price-comparison result ranking model (CHECK24-adjacent).</li>
<li>Design a bank account with transfers — make it correct under concurrency (N26-adjacent).</li>
<li>Design a logging framework.</li>
<li>Design a rate limiter (token bucket) as classes, then as code.</li>
<li>Design a notification service supporting email/SMS/push (strategy + factory).</li>
<li>Design a file system tree (composite pattern).</li>
<li>Write the classes and methods that would let a user call <code>System.out.println()</code> — i.e. reconstruct the API surface. (Reported from a German interview; a genuinely good OO question.)</li>
</ol>
<h3>Design patterns you will be asked to <em>implement</em>, not just name</h3>
<ol start="253">
<li>Singleton (thread-safe) — asked at <strong>SAP, Trivago</strong>.</li>
<li>Factory and Abstract Factory — asked at <strong>SAP</strong>.</li>
<li>Builder — asked at <strong>Trivago</strong>.</li>
<li>Strategy — asked at <strong>SAP</strong> ("explain and implement it").</li>
<li>Observer.</li>
<li>Decorator.</li>
<li>Adapter.</li>
<li>Template method.</li>
<li>Flyweight — asked at <strong>Trivago</strong>.</li>
<li>Dependency injection: which pattern underpins it? (Asked at <strong>SAP</strong>.)</li>
<li>Which pattern have you <em>removed</em> from a codebase, and why?</li>
</ol>
<hr>
<h2>Part 9 — System design (light, 45 min, mid-level scope)</h2>
<p>Mid-level in Germany means: draw boxes, name the datastore, justify one trade-off. You are not expected to design Google-scale.</p>
<ol start="264">
<li>Design a URL shortener (asked at <strong>SAP</strong> — HLD + DB schema + "how do you handle many requests").</li>
<li>Design a system to ingest and process large CSV uploads (asked verbatim at <strong>N26</strong>: APIs, DB, file storage, rate limiter, cache, scaling).</li>
<li>Design a rate limiter for a large-scale system (asked at <strong>Delivery Hero</strong>).</li>
<li>Design pagination for a large, frequently-changing dataset — offset vs cursor. (An <strong>N26</strong> candidate reported failing on exactly this.)</li>
<li>Design a payment flow and prevent double-processing (idempotency keys, exactly-once semantics).</li>
<li>Design an inventory/stock service with reservations.</li>
<li>Design a notification/email delivery pipeline with retries and a DLQ.</li>
<li>Design a price-alert feature (poll vs push).</li>
<li>Monolith vs microservices — argue both sides for a 15-person company.</li>
<li>How do you make a microservice stateless and horizontally scalable? (Asked at <strong>Trivago</strong>.)</li>
<li>Sync vs async communication; when do you introduce Kafka/RabbitMQ?</li>
<li>How does Kafka handle multiple consumers in a group; what happens on rebalance? (Asked at <strong>Trivago, Delivery Hero</strong>.)</li>
<li>Caching strategies: cache-aside, write-through, write-behind; cache invalidation and stampede.</li>
<li>Circuit breaker, retry with backoff, bulkhead (Resilience4j).</li>
<li>CAP theorem in one concrete example from your own system.</li>
<li>Eventual consistency — how do you explain it to a product owner?</li>
<li>Blue/green vs canary deployment; how do you roll back?</li>
<li>Docker: what goes in a production Java Dockerfile? Multi-stage build, non-root user, JVM flags in containers.</li>
<li>Kubernetes: liveness vs readiness probes, why the difference matters for a Spring Boot app.</li>
<li>Your CI/CD pipeline: describe every stage from commit to prod.</li>
<li>How do you observe a distributed system? Logs, metrics, traces; correlation IDs.</li>
<li>How do you manage secrets?</li>
</ol>
<hr>
<h2>Part 10 — Take-home assignments (the round that decides it)</h2>
<p>Real examples reported from German processes:</p>
<ol start="286">
<li><strong>Trivago:</strong> build a hotel-domain service including some form of cache and several features. 7 days.</li>
<li><strong>Trivago (screen):</strong> basic programming task, then a <strong>CLI application</strong> as a case study, then a technical interview reviewing it.</li>
<li><strong>CHECK24:</strong> a component/feature to complete in a <strong>fixed 4–6 hour window</strong>, delivered and presented the same day; one reported variant was 30 min briefing + 4.5 h implementation + 1 h presentation.</li>
<li><strong>N26:</strong> backend API take-home emphasising thread safety, clean architecture and testability, then a 45–60 min deep dive where you defend every decision.</li>
<li><strong>Zalando:</strong> JVM-language coding challenge / take-home covering microservices and REST design.</li>
<li><strong>msg / consultancies:</strong> a <em>Bewerber-Case</em> — a business-flavoured case rather than pure code.</li>
</ol>
<p>Recurring take-home themes across German companies:
292. Expense tracker: submit expenses, compute and display VAT, persist, list. (VAT/<em>Mehrwertsteuer</em> logic is a very German touch.)
293. Import a CSV/JSON feed on a schedule, normalise it, expose it over REST.
294. Wrap a public API, cache the results, add resilience.
295. A CLI tool that parses input files and produces a report.
296. A small booking/reservation service with conflict detection.
297. A shopping basket with a pluggable discount/pricing engine.
298. A bank-account service: deposit, withdraw, transfer, statement — correct under concurrent access.
299. A REST blog API (posts + comments, CRUD, nested resources).
300. A URL shortener as a working service.</p>
<p><strong>How they grade it</strong> (this is what actually separates candidates):</p>
<ul>
<li>Does it build and run from a clean clone with one command? Include a working <code>README</code>.</li>
<li>Meaningful tests, including at least one integration test. Untested submissions get rejected even when correct.</li>
<li>Layering: controller → service → repository; DTOs separate from entities; no business logic in controllers.</li>
<li>Error handling and input validation, not just the happy path.</li>
<li>Sensible commit history (they read it).</li>
<li>Dockerfile / <code>docker-compose</code> is a strong signal.</li>
<li>Restraint: do not over-engineer a 4-hour task into a hexagonal-architecture cathedral. Note the trade-offs in the README instead.</li>
<li>Be ready to answer: <em>"Why this architecture? How would it handle 10× the load? What breaks first? What would you do with another week?"</em></li>
</ul>
<hr>
<h2>Part 11 — Classic katas German teams use for pair programming</h2>
<p>Practise these until you can do them TDD-style, talking aloud, in under 45 minutes.</p>
<ol start="301">
<li><strong>FizzBuzz</strong> — then extend it live with new rules.</li>
<li><strong>Bowling scoring kata.</strong></li>
<li><strong>Roman numerals</strong> — both directions.</li>
<li><strong>String calculator kata</strong> (Roy Osherove) — a favourite for TDD assessment.</li>
<li><strong>Gilded Rose</strong> — refactoring kata; you will be asked to add a requirement to legacy code.</li>
<li><strong>Mars Rover</strong> — commands, grid, obstacles.</li>
<li><strong>Conway's Game of Life.</strong></li>
<li><strong>Tennis scoring.</strong></li>
<li><strong>Vending machine / coin change.</strong></li>
<li><strong>Bank OCR kata.</strong></li>
<li><strong>Tic-tac-toe with a winner check.</strong></li>
<li><strong>Word frequency counter</strong> from a text file.</li>
<li><strong>Supermarket pricing</strong> with multi-buy offers.</li>
</ol>
<hr>
<h2>Part 12 — Company-specific notes</h2>
<p><strong>SAP / SAP Labs</strong> — Broader than pure DSA: they mix medium coding, design patterns (factory, singleton, strategy), <code>HashMap</code> internals, SQL multi-table joins, REST design, executor framework, and one HLD (Tiny URL is recurring). You are often allowed to pick your strong topic. <em>Given your BTP/CAP-Java track, expect CAP, OData, multitenancy and BTP services on top of core Java.</em></p>
<p><strong>Zalando</strong> — Recruiter → Codility/take-home → several 1-hour rounds. Practical over academic: REST, SQL, OO, complexity, Git, code-review process, collections, HTTP. All rounds may include coding, even the softer ones.</p>
<p><strong>N26</strong> — Recruiter → take-home (48h–1 week, backend API) → deep-dive defence → live pair programming on banking-flavoured problems → theory + system design → hiring manager. Thread safety, clean architecture, testability, <code>HashMap</code> internals, unit-test design, pagination at scale.</p>
<p><strong>CHECK24</strong> — Phone screen with a lead dev → timed take-home (often a strict same-day window) → live coding → team lead → managing director. Strong "fundamentals" emphasis: Java, Hibernate, B-trees, SQL, design patterns, HTTP status codes, String API. Fast, decisive, sometimes blunt.</p>
<p><strong>Trivago</strong> — Screening call with a basic task → 7-day case study (CLI app / hotel domain with caching) → technical review of your code → culture fit. Deep on JVM internals, <code>HashMap</code>/<code>ConcurrentHashMap</code>, streams and <strong>parallel</strong> streams, functional interfaces, threads, Kafka, AWS, SQL vs NoSQL, sharding, consistent hashing, design patterns. Multithreading and Kafka are where people get rejected.</p>
<p><strong>Delivery Hero</strong> — Online test (≈4 problems, 75 min, easy/medium) → technical with a senior → hiring manager → bar raiser rounds. Kafka consumer groups, rate limiter design, caching, CRUD API implementation.</p>
<p><strong>Siemens / Bosch / automotive</strong> — HR → technical (sometimes multiple interviewers at once) → team introduction. OOP fundamentals, abstract class vs interface, multithreading, collections, live coding, plus behavioural weight on working under pressure. Bosch may add a psychometric assignment.</p>
<p><strong>adesso / msg / Capgemini / Senacor / Ratbacher-placed roles</strong> — Often lighter on live coding, heavier on the Fachgespräch and fit. They advertise Java/Spring Boot/Quarkus, Clean Code, testing, CI/CD, and pair/mob programming — so expect questions on all five. Consultancies also probe travel willingness, client-facing communication and German level. Some (msg) send a business case instead of code.</p>
<p><strong>DB Systel / insurance / public sector</strong> — Process-heavy, German-language, conservative stack (Java EE, Spring, Oracle). Fachgespräch dominates; less live coding. Ask concrete questions about the actual project stack — vague answers there are a red flag about the role.</p>
<hr>
<h2>Part 13 — Non-coding questions that still decide the outcome</h2>
<ol start="313">
<li>Walk me through the architecture of your last project and one decision you'd now make differently.</li>
<li>Tell me about a bug that reached production. What did you change afterwards?</li>
<li>How do you estimate how long a task will take? (A recurring German interview question — Ratbacher flags it explicitly. A structured answer beats a number.)</li>
<li>How do you handle shifting priorities? (Asked in <strong>Munich</strong>.)</li>
<li>How do you handle several parallel projects without quality slipping?</li>
<li>Describe a disagreement with a colleague over a technical decision.</li>
<li>How do you keep up with new technology?</li>
<li>How would you explain OOP to a non-technical person?</li>
<li>Describe your Git workflow, branching strategy and code-review etiquette.</li>
<li>What does a good working day as a developer look like to you?</li>
<li>Why this company, and why Germany?</li>
<li>What is your German level, and are you continuing to learn? (Ask this of yourself before they ask you — for Mittelstand roles it is often decisive.)</li>
</ol>
<hr>
<h2>Part 14 — A 4-week prep plan for your situation</h2>
<p>You have a Java/Spring Boot background, three years of professional experience, and a graduation-timed application push. Prioritise accordingly.</p>
<p><strong>Week 1 — Reflex layer.</strong> Parts 1 and 2. Do 5–8 problems a day, each twice (loop + Stream), out loud, in an IDE with no autocomplete assistance. Target: any of these solved in under 10 minutes without hesitation.</p>
<p><strong>Week 2 — Spring + SQL + testing.</strong> Parts 4, 5, 6. Build one small service end to end and write real tests for it. SQL daily — 3 queries a day; this is the most commonly under-prepared area.</p>
<p><strong>Week 3 — The take-home rehearsal.</strong> Pick three tasks from Part 10 and actually build them under a timer (4h, 4h, 8h). Push each to GitHub with a README, tests and a Dockerfile. These double as portfolio pieces you can link from your CV. Then do the Gilded Rose and String Calculator katas TDD-style.</p>
<p><strong>Week 4 — Design + concurrency + the talk track.</strong> Parts 3, 8, 9. Draw 6 LLD problems on paper. Do the concurrency list until deadlock, <code>CompletableFuture</code> and <code>ConcurrentHashMap</code> are automatic. Then rehearse Part 13 answers aloud — and rehearse the top 20 of Part 2 <strong>in German</strong> if you are targeting Mittelstand or consultancies.</p>
<p><strong>Ongoing:</strong> Lead with your ATM/banking domain experience. Very few candidates in the German market can talk credibly about ATM software and banking back-ends, and it maps directly onto fintech (N26, Solaris, banking IT) and onto the ATM/retail-tech Mittelstand. That is a sharper differentiator than another 50 LeetCode problems.</p></body></html>