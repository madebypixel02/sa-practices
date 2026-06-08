# PR 3
Alejandro Pérez Bueno
Jun 08, 2026

- [Exercise 1](#exercise-1)
- [Exercise 2](#exercise-2)
  - [Section 1: Unit test for
    `createCourse()`](#section-1-unit-test-for-createcourse)
  - [Section 2: Allure report](#section-2-allure-report)
- [Exercise 3](#exercise-3)
- [Exercise 4](#exercise-4)



## Exercise 1

`CourseApplicationTests.java` only has a `contextLoads()` test that
checks the Spring context boots, which is clearly not enough for a
microservices app. So below I lay out a full testing strategy for the
Photo&Film4You platform, structured around the test pyramid that
Richardson describes in chapters 9 and 10. The idea is the well known
one: we want lots of cheap fast tests at the bottom and very few slow
brittle ones at the top, because as the scope of a test grows so does
its execution time and its chance of failing for the wrong reason. One
thing I keep in mind throughout is that the three services talk to each
other in two different ways, synchronous REST through `RestTemplate`
(Course calling User and Microcredential) and asynchronous Kafka events
(Microcredential publishes and Notification consumes), so the strategy
has to account for both styles and not just the happy in-process case.

At the base of the pyramid sit the **unit tests**, which exercise a
single class with no infrastructure at all. Following Richardson I split
them in two flavours depending on the responsibility of the class. The
*solitary* ones are for the service and controller classes such as
`CourseServiceImpl` and the REST controller: these depend on
repositories and ports, so I replace those collaborators with Mockito
mocks and test the business logic in isolation, which is exactly the
case Exercise 2 asks for. The *sociable* ones are for the domain classes
(`Course`, `Enrollment`, the `CourseValidator` from Exercise 4): they
carry no external dependency, so I test them together with their real
collaborators instead of mocking. Between the two they cover the
validation rules, the state transitions (a new course starting in
`DRAFT`) and the error handling, and the libraries are the ones already
bundled with the project, **JUnit 5** as the runner, **Mockito** for the
doubles, **AssertJ** for the assertions and **MockMvc** for the
controller.

One step up are the **integration tests**, which check that a service
talks correctly to the infrastructure and to the other services but
without actually launching them, by testing each adapter against a
*contract*, that is a concrete example of one interaction. There are
three sub-types here. The persistence tests verify the JPA adapters
(`CourseRepositoryImpl`, `EnrollmentRepositoryImpl`) with
**`@DataJpaTest`** and **Testcontainers** against a real PostgreSQL
rather than an in-memory database that behaves differently. The REST
contract tests verify that Course (consumer) and Microcredential
(provider) agree on `/microcredentials/{courseId}/create` using
**Pact**, which is precisely what Exercise 3 develops. And the messaging
tests verify the Kafka events flowing from Microcredential to
Notification with **Spring Kafka Test** and `@EmbeddedKafka`.

Higher up are the **component tests**, which treat a single service as a
black box and drive it only through its public API, with every
dependency replaced by a stub so the test stays fast and reliable. A
component test for Course would hit `POST /courses` over HTTP and stub
the User service response with **WireMock**, booting the service with
**`@SpringBootTest`** and writing the scenarios in **Cucumber/Gherkin**
so they read in business terms. Finally, at the very top, the
**end-to-end tests** run the whole application (the three services plus
Kafka and PostgreSQL) and verify a complete flow. These are slow and
brittle, so I keep them to a bare minimum and write *user-journey* tests
that cover a large slice of functionality in one go, using the
`docker-compose.yml` from the platform repository and driving the
requests from the PR2 Postman collection or RestAssured.

The diagram below summarises the whole thing. It is shaped as a pyramid
on purpose, the width hints at how many tests of each kind we write,
wide at the unit base and narrow at the top:

``` mermaid
flowchart TB
    E2E["**End-to-end** (fewest)<br/>Docker Compose, RestAssured"]
    COMP["**Component**<br/>SpringBootTest, WireMock, Cucumber"]
    INT["**Integration**<br/>@DataJpaTest + Testcontainers · Pact · Spring Kafka Test"]
    UNIT["**Unit** (most)<br/>JUnit 5, Mockito, AssertJ, MockMvc"]
    E2E --> COMP --> INT --> UNIT
```

On top of these levels I also add **mutation testing with PIT**, which
is not really a level of the pyramid but a cross cutting check: instead
of measuring how much code is run, it critiques the unit tests
themselves to see whether their assertions are strong enough to catch an
intentionally broken implementation. That is the subject of Exercise 4,
and it is the reason why line coverage on its own is not a trustworthy
quality metric.

As for why I settled on this shape, the pyramid avoids the anti-pattern
the book warns about, namely leaning on heavy end-to-end tests that are
slow and turn the whole suite red when a single service simply fails to
deploy. The library choices follow the real stack rather than generic
names: the project is Spring Boot 2.6.2 with JPA and `RestTemplate`, so
JUnit 5, Mockito and AssertJ already come inside
`spring-boot-starter-test`, and `@DataJpaTest` with Testcontainers fits
the persistence adapters; for the contracts I picked Pact instead of
Spring Cloud Contract becuase Pact is the tool the practice asks for and
it suits the consumer-driven flow where Course drives the contract
Microcredential must honour. The solitary vs sociable split is not
cosmetic either, it maps onto the hexagonal architecture, services and
controllers sit next to the ports and depend on adapters so they get
mocks, while domain classes are pure logic where mocking would only add
noise.

Narrowing all of this down to the Course microservice specifically, the
table below shows which tests I would write at each level and type:

| Level | Type | Tests for the Course microservice |
|----|----|----|
| Unit | Solitary | `CourseServiceImpl`: `createCourse` (instructor exists vs not), `openEnrollmentCourse` / `closeEnrollmentCourse` status guards, `enrollInCourse` rules. Controller: routing and status codes of `/courses` with a mocked `CourseService`. |
| Unit | Sociable | Domain `Course` and `Enrollment` builders and default status; `CourseValidator` price, duration and discount rules. |
| Integration | Persistence | `CourseRepositoryImpl` and `EnrollmentRepositoryImpl` against PostgreSQL via Testcontainers. |
| Integration | REST contract | Consumer contract for the call to `POST /microcredentials/{courseId}/create`, validated with Pact. |
| Integration | Messaging | Not needed for Course, it does not publish or consume Kafka events (synchronous only). |
| Component | Acceptance | Black-box test of `POST /courses` and `GET /courses` with the User service stubbed in WireMock. |
| End-to-end | User-journey | Create course, open enrollment, enroll a student and close the grade report, checking the microcredential is requested. |

The takeaway is that, since Course only communicates synchronously, its
testing weight falls on the unit level and on the REST contract with
Microcredential, while the messaging tests really belong to the
Microcredential and Notification services instead.



## Exercise 2

### Section 1: Unit test for `createCourse()`

`CourseServiceImpl.createCourse()` is short but has two paths, which
line up with the two scenarios the statement asks for:

``` java
@Override
public Long createCourse(Course course) {
    if (!userRepository.findInstructorByEmail(course.getInstructor())) {
        throw new UserNotFoundException(course.getInstructor());
    }
    course.setStatus(CourseStatus.DRAFT);
    return courseRepository.createCourse(course);
}
```

If the instructor is not found it throws `UserNotFoundException` and
stops, otherwise it forces the status to `DRAFT` and hands the course to
the repository. The test checks both.

I put it in
`src/test/java/edu/uoc/epcsd/course/domain/service/CourseServiceImplTest.java`,
mirroring the package of the class. It runs on JUnit 5 with the Mockito
extension and AssertJ, all of which already ship inside
`spring-boot-starter-test`, so no new dependency was needed.

``` java
@ExtendWith(MockitoExtension.class)
class CourseServiceImplTest {

    @Mock private CourseRepository courseRepository;
    @Mock private UserRepository userRepository;
    @Mock private EnrollmentRepository enrollmentRepository;
    @Mock private EnrollmentService enrollmentService;
    @Mock private RestTemplate restTemplate;

    @InjectMocks private CourseServiceImpl courseService;

    private Course course;
    private static final String INSTRUCTOR = "instructor1@uoc.edu";

    @BeforeEach
    void setUp() {
        course = Course.builder()
                .instructor(INSTRUCTOR)
                .title("Digital Editing")
                .build();
    }

    @Test
    @DisplayName("createCourse: instructor exists -> course is created with DRAFT status")
    void createCourse_whenInstructorExists_createsCourseAsDraft() {
        when(userRepository.findInstructorByEmail(INSTRUCTOR)).thenReturn(true);
        when(courseRepository.createCourse(course)).thenReturn(1L);

        Long createdId = courseService.createCourse(course);

        assertThat(createdId).isEqualTo(1L);
        assertThat(course.getStatus()).isEqualTo(CourseStatus.DRAFT);

        ArgumentCaptor<Course> captor = ArgumentCaptor.forClass(Course.class);
        verify(courseRepository).createCourse(captor.capture());
        assertThat(captor.getValue().getStatus()).isEqualTo(CourseStatus.DRAFT);
        verify(userRepository).findInstructorByEmail(INSTRUCTOR);
    }

    @Test
    @DisplayName("createCourse: instructor does not exist -> UserNotFoundException and repository is not invoked")
    void createCourse_whenInstructorDoesNotExist_throwsAndDoesNotCreate() {
        when(userRepository.findInstructorByEmail(INSTRUCTOR)).thenReturn(false);

        assertThatThrownBy(() -> courseService.createCourse(course))
                .isInstanceOf(UserNotFoundException.class)
                .hasMessage("User with id '" + INSTRUCTOR + "' not found");

        verify(courseRepository, never()).createCourse(course);
    }
}
```

In the happy path I stub `findInstructorByEmail` to return `true` and
`createCourse` to return `1L`, then I assert the returned id and, more
importantly, that the status is `DRAFT`. The `ArgumentCaptor` grabs the
exact `Course` handed to the repository to confirm the status was
already set when it got there. In the error path I stub
`findInstructorByEmail` to return `false`, assert the
`UserNotFoundException` with its exact message, and use
`verify(..., never())` to prove the repository is never touched, which
is the part the statement really cares about.

The reason these dependencies have to be mocked is twofold. On the
mechanical side, `CourseServiceImpl` uses `@RequiredArgsConstructor`, so
Lombok generates a constructor over its five `final` fields
(`CourseRepository`, `UserRepository`, `EnrollmentRepository`,
`EnrollmentService` and the `RestTemplate` I inject in Exercise 3) and
there is no no-arg constructor, so `new CourseServiceImpl()` does not
even compile and I have to supply all of them, which is what
`@InjectMocks` does. On the conceptual side, which matters more, this is
a unit test: the real `UserRepositoryImpl` fires an HTTP `GET` to the
User service through `RestTemplate` and the real `CourseRepositoryImpl`
hits PostgreSQL through JPA, so using them would mean opening sockets
and connecting to a database, exactly what the statement forbids.
Mocking lets me decide what `findInstructorByEmail` returns and just
watch how the service reacts. The only collaborators I do not mock are
the domain classes (`Course`, `CourseStatus`), which are plain state
plus the Lombok builder, so I build a real `Course` in `setUp()` and the
status transition can be asserted for real; `EnrollmentRepository`,
`EnrollmentService` and `RestTemplate` are not used by `createCourse`
but the constructor still needs them, so they go in as unused mocks.

To run it I target only the new class, because the original
`CourseApplicationTests.contextLoads()` boots the full context against
PostgreSQL and would drag the database into what is meant to be a pure
unit test:

``` bash
mvn -Dtest=CourseServiceImplTest test
```

Green on both scenarios:

    [INFO] Running edu.uoc.epcsd.course.domain.service.CourseServiceImplTest
    [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.33 s
    [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
    [INFO] BUILD SUCCESS

### Section 2: Allure report

This section turns the console output of the test into a visual HTML
report with the Allure adapter for JUnit 5. Following the official
guide, the integration needs three things: the Allure dependencies, the
AspectJ weaver (so Allure can hook into the annotations) and a folder
for the raw results. The test logic is untouched, only the build config
plus a few annotations.

**First**, I pinned the Allure and AspectJ versions and imported the
Allure BOM in `pom.xml`:

``` xml
<properties>
    <java.version>11</java.version>
    <allure.version>2.25.0</allure.version>
    <aspectj.version>1.9.21</aspectj.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.qameta.allure</groupId>
            <artifactId>allure-bom</artifactId>
            <version>${allure.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Second**, I added the `allure-junit5` adapter as a test dependency:

``` xml
<dependency>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-junit5</artifactId>
    <scope>test</scope>
</dependency>
```

**Third**, I wired the AspectJ weaver as a Java agent on Surefire and
added the `allure-maven` plugin:

``` xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <argLine>
            -javaagent:"${settings.localRepository}/org/aspectj/aspectjweaver/${aspectj.version}/aspectjweaver-${aspectj.version}.jar"
        </argLine>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjweaver</artifactId>
            <version>${aspectj.version}</version>
        </dependency>
    </dependencies>
</plugin>
<plugin>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-maven</artifactId>
    <version>2.12.0</version>
    <configuration>
        <reportVersion>${allure.version}</reportVersion>
    </configuration>
</plugin>
```

**Fourth**, an `src/test/resources/allure.properties` to drop the raw
results inside `target`:

``` properties
allure.results.directory=target/allure-results
```

The test from Section 1 works as is, but a flat list of two methods
makes for a dull report, so I also added the Allure behaviour
annotations to give it a hierarchy and severity. The assertions and the
logic are untouched, these are pure metadata:

``` java
@Epic("Course microservice")
@Feature("Course creation")
@ExtendWith(MockitoExtension.class)
class CourseServiceImplTest {

    @Test
    @DisplayName("createCourse: instructor exists -> course is created with DRAFT status")
    @Story("The instructor exists")
    @Severity(SeverityLevel.CRITICAL)
    @Description("When the instructor is found, the course is persited with DRAFT status and its id is returned.")
    void createCourse_whenInstructorExists_createsCourseAsDraft() { ... }

    @Test
    @DisplayName("createCourse: instructor does not exist -> UserNotFoundException and repository is not invoked")
    @Story("The instructor does not exist")
    @Severity(SeverityLevel.CRITICAL)
    @Description("When the instructor is not found, a UserNotFoundException is thrown and the course repository is never invokd.")
    void createCourse_whenInstructorDoesNotExist_throwsAndDoesNotCreate() { ... }
}
```

Generating the HTML report is then two steps. First I run the tests,
which now write the raw JSON under `target/allure-results`, and I also
drop an `environment.properties` into that folder so the Overview shows
the run context (Java version, Spring Boot version, stack):

``` bash
mvn -Dtest=CourseServiceImplTest test
```

Then I turn the raw results into a static HTML site with the Allure CLI,
which is the folder that goes into `Exercise2.zip` (locally I inspect it
with `allure open target/allure-report`):

``` bash
allure generate target/allure-results --clean -o target/allure-report
```

The two views the statement asks for are the Overview and the Timeline.
The **Overview** is the landing page, with the summary donut showing the
two tests passing (2 of 2) and the environment block I configured, which
confirms the run was real and on which stack it happened.

![Allure Overview](./img/ex2_allure_overview.png)

The **Timeline** shows each test as a timed bar along the execution
axis; both `createCourse` scenarios sit in the millisecond range, as you
would expect from pure unit tests with no infrastructure. The behaviour
annotations also make the Behaviors tab group the tests under
`Course microservice -> Course creation -> The instructor exists / does not exist`,
which reads much closer to the acceptance criteria than a bare method
list.

![Allure Timeline](./img/ex2_allure_timeline.png)



## Exercise 3

This exercise builds a consumer-driven contract between Course (the
consumer) and Microcredential (the provider) with Pact, for
`POST /microcredentials/{courseId}/create`. The idea, from Richardson
chapter 9, is that the consumer writes down what it expects as concrete
example interactions, and then each side is tested separately against
that contract, so we never have to boot both services together.

I used Pact JVM 4.2.21, the line that works with Java 11 and Spring Boot
2.6.2. The consumer side lives in the Course project and the provider
side in Microcredential. Before any of it I made one small refactor in
`CourseServiceImpl`: the original code had two hard-coded
`new RestTemplate()` instantiations, one in `getEnrolledStudents()` (a
`GET` to the User service) and one in the close path that posts to
`/microcredentials/{courseId}/create`, and I replaced both with the
`RestTemplate` bean that `ApplicationConfiguration` already wires. This
keeps the runtime behaviour the same (it is the same bean Spring builds
and injects everywhere else) and just makes the HTTP client injectable,
which is cleaner and the right way to make that production code testable
in the first place. It is the only production change in the whole
practice.

> [!NOTE]
>
> The statement asks for `402` on the not-found scenario. The unmodified
> PRAC2 provider actually returns `400 Bad Request` for a missing course
> (the controller catches the `IllegalArgumentException` and maps it to
> `BAD_REQUEST`), and since I cannot touch that logic I built the
> contract around the real `400`. I read the `402` as a typo,
> `402 Payment Required` makes no sense here.

On the consumer side the test defines the two interactions with
`PactDslWithProvider` and runs them against the Pact mock server. Each
`@Pact` method describes one request and the response the consumer
expects, and each `@Test` then fires that request with a `RestTemplate`
and checks the result:

``` java
@ExtendWith(PactConsumerTestExt.class)
@PactTestFor(providerName = "microcredential-provider")
class MicrocredentialConsumerPactTest {

    @Pact(consumer = "course-consumer", provider = "microcredential-provider")
    RequestResponsePact createMicrocredentialsSuccess(PactDslWithProvider builder) {
        return builder
                .given("course 1 is closed and has graded enrollments")
                .uponReceiving("a requst to create the microcredentials of course 1")
                    .path("/microcredentials/1/create")
                    .method("POST")
                .willRespondWith()
                    .status(201)
                    .headers(Map.of("Content-Type", "application/json"))
                    .body("true")
                .toPact();
    }

    @Pact(consumer = "course-consumer", provider = "microcredential-provider")
    RequestResponsePact createMicrocredentialsCourseNotFound(PactDslWithProvider builder) {
        return builder
                .given("course 999 does not exist")
                .uponReceiving("a request to create the microcredentials of a missing course 999")
                    .path("/microcredentials/999/create")
                    .method("POST")
                .willRespondWith()
                    .status(400)
                .toPact();
    }

    @Test
    @PactTestFor(pactMethod = "createMicrocredentialsSuccess")
    void shouldCreateMicrocredentialsForExistingCourse(MockServer mockServer) {
        String url = mockServer.getUrl() + "/microcredentials/{courseId}/create";
        ResponseEntity<Boolean> response =
                new RestTemplate().postForEntity(url, null, Boolean.class, 1L);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isTrue();
    }

    @Test
    @PactTestFor(pactMethod = "createMicrocredentialsCourseNotFound")
    void shouldFailWhenCourseDoesNotExist(MockServer mockServer) {
        String url = mockServer.getUrl() + "/microcredentials/{courseId}/create";
        assertThatThrownBy(() -> new RestTemplate().postForEntity(url, null, Boolean.class, 999L))
                .isInstanceOf(HttpClientErrorException.BadRequest.class);
    }
}
```

One detail worth noting is that in the success interaction I had to set
`Content-Type` to `application/json`, because without it Pact answers
with `application/octet-stream` and `RestTemplate` cannot turn the body
into a `Boolean`; the real controller produces JSON anyway when it does
`ResponseEntity.created(uri).body(result)`. Running the test passes both
scenarios and writes the contract out to `target/pacts`:

    [INFO] Writing pact course-consumer -> microcredential-provider to file target/pacts/course-consumer-microcredential-provider.json
    [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
    [INFO] BUILD SUCCESS

That generated Pact JSON is the actual artefact of the consumer side,
and it holds the two interactions, each with its provider state, request
and expected response:

``` json
{
  "consumer": { "name": "course-consumer" },
  "provider": { "name": "microcredential-provider" },
  "interactions": [
    {
      "description": "a requst to create the microcredentials of course 1",
      "providerStates": [ { "name": "course 1 is closed and has graded enrollments" } ],
      "request":  { "method": "POST", "path": "/microcredentials/1/create" },
      "response": { "status": 201, "headers": { "Content-Type": "application/json" }, "body": true }
    },
    {
      "description": "a request to create the microcredentials of a missing course 999",
      "providerStates": [ { "name": "course 999 does not exist" } ],
      "request":  { "method": "POST", "path": "/microcredentials/999/create" },
      "response": { "status": 400 }
    }
  ],
  "metadata": { "pact-jvm": { "version": "4.2.21" } }
}
```

On the provider side I copied that contract into
`src/test/resources/pacts` and wrote a verification test with
`junit5spring`, which boots Microcredential on a random port and replays
each interaction against the real controller. The key bit is the
`@State` methods, which set the world up so the controller can answer
deterministically: I mock the `MicrocredentialService` so the create
flow does not need to reach the Course service or Kafka, the success
state makes it return `true` (which the controller turns into a `201`)
and the not-found state makes it throw the same
`IllegalArgumentException` the real service would (which the controller
maps to `400`).

``` java
@Provider("microcredential-provider")
@PactFolder("pacts")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
        properties = { "spring.autoconfigure.exclude=...DataSourceAutoConfiguration,..." })
class MicrocredentialProviderPactTest {

    @LocalServerPort private int port;
    @MockBean private MicrocredentialService microcredentialService;
    @MockBean private SpringDataMicrocredentialRepository springDataMicrocredentialRepository;

    @BeforeEach
    void setUp(PactVerificationContext context) {
        context.setTarget(new HttpTestTarget("localhost", port, "/"));
    }

    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verifyPact(PactVerificationContext context) {
        context.verifyInteraction();
    }

    @State("course 1 is closed and has graded enrollments")
    void courseIsClosedWithGradedEnrollments() {
        when(microcredentialService.requestCourseMicrocredentials(eq(1L))).thenReturn(true);
    }

    @State("course 999 does not exist")
    void courseDoesNotExist() {
        when(microcredentialService.requestCourseMicrocredentials(eq(999L)))
                .thenThrow(new IllegalArgumentException("The 999th course does not exist!"));
    }
}
```

I excluded the datasource and Kafka auto-configuration so the context
starts without a real PostgreSQL or broker, since the mocked service
means none of that is used during the verification.

The verification passes, confirming the provider honours both
expectations:

    Verifying a pact between course-consumer and microcredential-provider
        returns a response which
          has status code 201 (OK)
          has a matching body (OK)
    Verifying a pact between course-consumer and microcredential-provider
        returns a response which
          has status code 400 (OK)
          has a matching body (OK)
    [INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
    [INFO] BUILD SUCCESS

So the consumer proves it sends what the contract says, and the provider
proves it answers what the contract says, without the two ever running
together. `Exercise3.zip` bundles both test classes, the generated
contract and an `evidence/` folder with the consumer and provider run
logs shown above.



## Exercise 4

Mutation testing measures the quality of the tests, not how much code
they touch, and this exercise is the clearest illustration of why those
two things are not the same. I copied `CourseValidator` and
`CourseValidatorTest` into the project and ran PIT against them. The
statement says to place the code “under the `src/test` directory”, but
PIT mutates compiled *production* bytecode and cannot target a class
that lives only in the test source set, so I put `CourseValidator` in
its natural production package `src/main/.../domain/validator` and kept
the test in the mirror package under `src/test`. That is the only
placement under which PIT can generate mutants for the class. The
starting point is that the three given tests, `testIsValidPrice`,
`testIsValidDuration` and `testCalculateDiscount`, already give **100%
line coverage (14/14 lines)** of `CourseValidator`. That looks perfect,
but line coverage only tells me that every line ran at least once, not
that the assertions actually pin down the right behaviour, and as the
mutation run shows below that is exactly the trap: full coverage sitting
on top of weak assertions.

To run PIT I added it to the Course `pom.xml` as a Maven plugin. It
needs the JUnit 5 companion (`pitest-junit5-plugin`) since the tests are
on Jupiter, and I scoped it to the validator package so the report stays
focused on the class in question:

``` xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.15.2</version>
    <dependencies>
        <dependency>
            <groupId>org.pitest</groupId>
            <artifactId>pitest-junit5-plugin</artifactId>
            <version>1.2.1</version>
        </dependency>
    </dependencies>
    <configuration>
        <targetClasses>
            <param>edu.uoc.epcsd.course.domain.validator.*</param>
        </targetClasses>
        <targetTests>
            <param>edu.uoc.epcsd.course.domain.validator.*</param>
        </targetTests>
        <outputFormats>
            <param>HTML</param>
        </outputFormats>
    </configuration>
</plugin>
```

The HTML report is generated with:

``` bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

PIT generates mutants (small deliberate changes to the bytecode), runs
the tests against each one and writes the report to
`target/pit-reports`. A mutant is “killed” if at least one test fails
while it is active, and it “survives” if every test still passes, which
means the suite did not notice the injected bug. The first run gives a
result that looks contradictory at first glance:

| Metric            | Value        |
|-------------------|--------------|
| Line coverage     | 100% (14/14) |
| Mutation coverage | 62% (15/24)  |
| Test strength     | 62%          |
| Mutants generated | 24           |
| Mutants killed    | 15           |
| Mutants survived  | 9            |

So the very same tests that reach 100% line coverage only catch 62% of
the mutants, and nine of them survive, spread fairly evenly across the
three methods. Looking at the report, PIT generated three families of
mutations and they fared very differently. The *negated conditional*
mutations, which flip a condition outright, were all killed, because the
tests already exercise a true and a false outcome for each `if`. The
*replaced boolean return with true* mutations, which force a method to
always return `true`, survived in `isValidPrice` and `isValidDuration`,
because the only `false` case the tests check is the `null` input, which
returns before the range check is even reached, so an out-of-range value
is never fed in and “always true” is never contradicted. And the
*changed conditional boundary* mutations, which turn `>=` into `>` (or
`<=` into `<`), are the biggest group of survivors: they only misbehave
exactly at the boundary value (0, 10000, 1, 500, 2000, 5000), and the
tests all use values comfortably inside the ranges (5000, 100, 7000,
3000, 1000), so the mutated boundary is never actually observed. Listing
the nine survivors out:

| Method | Surviving mutant | Why it survives |
|----|----|----|
| `isValidPrice` | replaced boolean return with true | no out-of-range price is tested, only `null` |
| `isValidPrice` | changed boundary on `price >= 0` | lower bound 0 is never tested |
| `isValidPrice` | changed boundary on `price <= 10000` | upper bound 10000 is never tested |
| `isValidDuration` | replaced boolean return with true | no out-of-range duration is tested, only `null` |
| `isValidDuration` | changed boundary on `duration >= 1` | lower bound 1 is never tested |
| `isValidDuration` | changed boundary on `duration <= 500` | upper bound 500 is never tested |
| `calculateDiscount` | changed boundary on `price < 0` | the value -1 is never tested |
| `calculateDiscount` | changed boundary on `price >= 2000` | the value 2000 is never tested |
| `calculateDiscount` | changed boundary on `price >= 5000` | the value 5000 is never tested for the 20% tier |

The common cause across all nine is the same, the original tests pick
values sitting safely in the middle of each range and never probe the
edges, so the boundary mutations slip straight through. To kill them I
need tests that pin down the exact boundaries and feed at least one
out-of-range value per method, so I added three more test methods to
`CourseValidatorTest` and left the original three exactly as they were:

``` java
@Test
void testIsValidPriceBoundaries() {
    assertThat(validator.isValidPrice(0L)).isTrue();
    assertThat(validator.isValidPrice(10000L)).isTrue();
    assertThat(validator.isValidPrice(-1L)).isFalse();
    assertThat(validator.isValidPrice(10001L)).isFalse();
}

@Test
void testIsValidDurationBoundaries() {
    assertThat(validator.isValidDuration(1L)).isTrue();
    assertThat(validator.isValidDuration(500L)).isTrue();
    assertThat(validator.isValidDuration(0L)).isFalse();
    assertThat(validator.isValidDuration(501L)).isFalse();
}

@Test
void testCalculateDiscountBoundaries() {
    assertThat(validator.calculateDiscount(-1L)).isEqualTo(0);
    assertThat(validator.calculateDiscount(0L)).isEqualTo(5);
    assertThat(validator.calculateDiscount(1999L)).isEqualTo(5);
    assertThat(validator.calculateDiscount(2000L)).isEqualTo(10);
    assertThat(validator.calculateDiscount(4999L)).isEqualTo(10);
    assertThat(validator.calculateDiscount(5000L)).isEqualTo(20);
}
```

The reasoning behind the values is direct: testing 0 and 10000 (and 1
and 500) as valid plus -1 and 10001 (and 0 and 501) as invalid forces
both the boundary mutants and the “always true” mutants to produce a
wrong answer, so they die, and for the discount, testing just below and
just at each threshold (1999 vs 2000, 4999 vs 5000, -1 vs 0) nails down
every boundary in the tiered logic. With these three added the validator
suite is six tests, they all pass, and re-running PIT now kills
everything:

| Metric            | Before       | After        |
|-------------------|--------------|--------------|
| Line coverage     | 100% (14/14) | 100% (14/14) |
| Mutation coverage | 62% (15/24)  | 100% (24/24) |
| Survived          | 9            | 0            |

    >> Line Coverage (for mutated classes only): 14/14 (100%)
    >> Generated 24 mutations Killed 24 (100%)
    [INFO] BUILD SUCCESS

Both HTML reports, the before one with the nine survivors and the after
one with everything killed, are in `Exercise4.zip` along with the
validator and the test class. The takeaway is the same as Exercise 1:
line coverage stayed at 100% the whole time, but only mutation testing
showed the original suite was really only 62% effective, and pointed at
exactly which assertions were missing.
