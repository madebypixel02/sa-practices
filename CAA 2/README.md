# CAA 2
Alejandro Pérez Bueno
Jun 22, 2026

- [Self-responsibility commitment](#self-responsibility-commitment)
- [Exercise 1](#exercise-1)
- [Exercise 2](#exercise-2)
  - [Question 1: Optimal CI/CD
    strategy](#question-1-optimal-cicd-strategy)
  - [Question 2: Was this strategy
    followed?](#question-2-was-this-strategy-followed)
- [Exercise 3](#exercise-3)
  - [Question 1: Drawbacks of language-specific
    packaging](#question-1-drawbacks-of-language-specific-packaging)
  - [Question 2: Optimal deployment pattern for massive
    scaling](#question-2-optimal-deployment-pattern-for-massive-scaling)
- [Exercise 4](#exercise-4)
  - [Question 1: Test placement in pipeline
    phases](#question-1-test-placement-in-pipeline-phases)
  - [Question 2: Where to generate
    executables](#question-2-where-to-generate-executables)
  - [Question 3: Continuous Delivery vs Continuous
    Deployment](#question-3-continuous-delivery-vs-continuous-deployment)



## Self-responsibility commitment

> I certify that I have completed CAA2 entirely individually and solely
> with the help deemed appropriate by the teaching staff of this course,
> in accordance with the guidelines explained in the document
> ‘Originality in assessment’ available in the course classroom. I
> understand that non-original work and/or the use of generative AI will
> result in the submitted activity not being graded and will
> automatically receive a grade of D.



## Exercise 1

In my post in the Debate of Activity 5 I argued that the objective of
DevOps is not just fast feedback but fast *and reliable* feedback. A
green build only tells you something useful if the tests would actually
catch a real bug, and high line coverage can hide weak assertions where
every line executes but nothing is really verified. So the goal is not
speed alone, it is making sure that when the pipeline says “everything
is fine” you can trust it. Humble and Farley say something similar in
*Continuous Delivery*, that the deployment pipeline should give
developers feedback within minutes but that the feedback must be
deterministic and meaningful. *The DevOps Handbook* frames this as
“building quality in” rather than inspecting quality after the fact,
which is the same idea from a different angle.

I applied this thinking in PR 3 to Photo&Film4You. I wrote unit tests
for `CourseServiceImpl` with JUnit 5, Mockito and AssertJ, covering both
the happy path and the error path of `createCourse()`. Those tests run
in milliseconds and catch regressions in the core business logic
immediately, but raw line coverage does not tell you whether the tests
are actually good. The PIT mutation testing I ran on `CourseValidator`
is the clearest example: the original tests had 100% line coverage yet
only killed 62% of the mutants, nine survived becuase the assertions
never checked boundary values. I had to add boundary-specific tests to
kill all 24 mutants and bring mutation coverage to 100%, which proved
that coverage numbers on their own can be completely misleading. That is
exactly the point I made in the debate, fast feedback is worthless if
the tests behind it are not catching real defects.

Cross-service communication is where reliable feedback matters even
more. In Photo&Film4You, Course calls Microcredential synchronously via
REST and Microcredential publishes Kafka events that Notification
consumes, so a breaking change in one service can silently break
another. I built consumer-driven contract tests with Pact between Course
and Microcredential for `POST /microcredentials/{courseId}/create`,
which run against the real Microcredential controller with mocked
dependencies so they stay fast while still testing actual serialization
and status codes. A contract test catches a breaking API change in the
provider’s own build before any deployment happens, you do not need to
spin up the full platform to discover that a response format changed.
One gap I did not cover is the Kafka channel between Microcredential and
Notification, which could use Pact’s message support or Spring Cloud
Contract to verify that the events Microcredential publishes are what
Notification expects. That would close the last piece of cross-service
communication that is not tested yet.

A CI/CD pipelune should run all of this automatically on every push and
block a merge if anything fails. Allure reporting, which I also set up
in PR 3, shows which tests failed and why so developers can fix things
quickly instead of guessing. PIT could run on a nightly schedule or on
pull requests targeting the main branch, as a periodic check that the
test assertions have not degraded over time. The whole point is that
speed without reliability produces a pipeline developers stop trusting,
and once they stop trusting the pipeline they stop caring about the
results. For Photo&Film4You with its three services and two
communication patterns, reliable feedback at every level of the test
pyramid is what makes the system safe to change.



## Exercise 2

### Question 1: Optimal CI/CD strategy

The most suitable strategy for Photo&Film4You is trunk-based development
combined with an independent deployment pipeline per microservice.
Humble and Farley are pretty clear in *Continuous Delivery* that
long-lived feature branches are a bad idea because they delay
integration, the longer a branch lives the more painful the merge
becomes and the later you discover that two changes conflict. With
trunk-based development, or at least very short-lived branches that
merge back into main at least once a day, every developer integrates
continuously and the build tells you within minutes whether something
broke.

Each microservice, Course, Microcredential and Notification, should have
its own pipeline since they are independently deployable. A change to
Course should not force a redeploy of Microcredential. The pipeline
itself should be staged. A commit stage compiles and runs unit tests and
static analysis, then an acceptance stage runs the integration tests and
the Pact contracts, and before production there should be a manual
promotion gate. The Pact contracts are especially important here because
they are the safety net between pipelines, they guarantee that Course
and Microcredential still agree on API shapes even though they deploy on
different schedules. Richardson describes this exact pattern in chapters
9 and 10 of *Microservices Patterns* when discussing testing strategies
for independently deployed services. Infrastructure as code with Docker
and docker-compose ensures that the environments across development,
staging and production are consistent, and feature flags can decouple
deployment from release if needed.

### Question 2: Was this strategy followed?

No, I did not follow this strategy during the course. There was no CI
pipeline at all, I compiled and tested manually with `mvn test` and
`mvn package`, then ran the services locally with `java -jar` against a
docker-compose infrastructure. There was no trunk-based development
either, the practices were submitted as ZIP files and JARs rather than
through a version control workflow with branches, pull requests and
automated checks. The Pact contracts I wrote in PR 3 were verified by
runnig both sides separately on my machine, not through a Pact Broker
integrated with a CI server.

That said, the individual pieces are there. The unit tests, the contract
tests, the mutation tests and the Allure reports would all slot into a
pipeline naturally. What is missing is the automation that would trigger
them on every commit and block a merge if somthing fails. The course
focused on teaching each practice in isolation rather than wiring them
together into a full deployment pipeline, which is fair for a course but
means the workflow I described in Question 1 was never actually in
place.



## Exercise 3

### Question 1: Drawbacks of language-specific packaging

One drawback is that the environment is not consistent across machines.
In PR 2 the three microservices were deployed as Spring Boot fat JARs
that require Java 11 installed on the host machine, while the supporting
infrastructure like PostgreSQL and Kafka ran inside Docker containers
that carry their own runtime. The problem is that nothing guarantees
every developer or every server has the exact same JVM version and
vendor. If one developer runs Java 11 from Adoptium and another runs
Java 17 from Oracle, or if the production machine has a slighty
different configuration, the service may behave differently or fail to
start entirely. Richardson describes this in chapter 12 of
*Microservices Patterns* as the fundamental limitation of the
language-specific packaging format, the JAR just runs on whatever Java
the host has installed. The Docker containers used for Kafka and
PostgreSQL do not have this issue at all, so the difference in how they
are deployed is pretty obvious.

Another problem is that there is no resource isolation or built-in
scaling. Each JAR runs as a bare process on the operating system with no
limits on CPU or memory consumption. In PR 2 all three services, Course
on port 18084, Microcredential on port 18085 and Notification on port
18083, ran on the same machine sharing the same resources. If the
Notification service starts consuming too much memory because of a spike
in Kafka events, it can starve Course and Microcredential and nothing
prevents it. Scaling is also entirely manual, if you want a second
instance of Notification you have to change the port in
application.properties, start another `java -jar` process, and configure
a load balancer yourself. There is no built-in health checking or
automatic restart either, so a crashed service just stays down until
someeone notices.

### Question 2: Optimal deployment pattern for massive scaling

I think it is pretty clear that the right pattern here is containerized
deployment with Kubernetes as the orchestrator. The idea is to package
each microservice as a Docker image where the Dockerfile bundles the fat
JAR together with the exact Java 11 runtime, making the artifact fully
self-contained and which fixes the environment problem from Question 1.
Then Kubernetes handles the scheduling, scaling and lifecycle of those
containers across a cluster of machines.

For the Notification service specifically this fits pretty well. The
service is stateless and event-driven, it reads from Kafka topics like
`microcredential.microcredential_pending` and
`microcredential.microcredential_approved`, calls the User service via
REST to resolve email addresses, and simulates sending the notification.
Because it is stateless, you can run as many replicas as you need and
Kafka will redistribute the topic partitions across the consumer group
automatically. Kubernetes horizontal pod autoscaling can monitor
consumer lag or CPU usage and spin up additional Notification pods when
the load spikes due to a sudden wave of microcredential approvals, then
scale back down when the surge passes. Richardson covers both the
“Deploy a service as a container” and “Deploy on Kubernetes” patterns in
chapter 12, and this is exactly the kind of elastic scaling he talks
about. Furthermore, each pod gets its own resource limits so one
overloaed service cannot starve the others, and liveness probes mean a
crashed instance gets replaced without manual intervention. This would
also unify the deployment model with the infrastructure side, since
PostgreSQL and Kafka were already running in Docker containers in PR 2,
containerizing the microservices too would make the entire system
consistent.



## Exercise 4

### Question 1: Test placement in pipeline phases

The five test levels from PR 3 map onto the pipeline phases following
the principle that cheap fast tests should gate the earliest stages so
broken commits are discarded in seconds, while expensive slow tests only
run on candidates that have already passed everything before them. The
table below shows where each test type belongs:

| Test type | Pipeline phase | Justification |
|----|----|----|
| Unit tests | Build | Fastest tests, run in milliseconds with no infrastructure. Catch logic errors immediately on every commit. |
| Contract tests | Verification | Verify API agreements between services. Need the code compiled but not deployed. Catch cross-service breaking changes before creating the release candidate. |
| Integration tests | Verification | Test adapters against real infrastructure like Testcontainers for PostgreSQL and EmbeddedKafka. Slower than unit tests but still run without deploying the full system. |
| Component tests | Acceptance | Boot a single service with stubs for its dependencies. Validate functional requirements from the business perspective using Cucumber and Gherkin scenarios. |
| E2E tests | Manual testing / UAT | Full platform with all services running. Slowest and most brittle. Run in the production-like environment and kept to a minimum. |

This ordering is basically the test pyramid turned on its side. Humble
and Farley are very explicit in *Continuous Delivery* that the
deployment pipeline should give fast feedback first, the commit stage
should take minutes at most, and the heavier validations come later. If
unit tests already fail there is no point spinning up Testcontainers or
booting the full docker-compose stack. Each phase acts as a filter, only
artifacts that pass the cheaper checks get promoted to the more
expensive ones, which saves time and infrastructure costs. In
Photo&Film4You terms, the Pact contract tests between Course and
Microcredential belong in the verification phase because they need the
provider compiled but do not require a running deployment, while the
component tests that boot a full Spring context with WireMock stubs
belong in acceptance where funtional requirements are validated.

### Question 2: Where to generate executables

The executables should be generated once, in the build phase. The fat
JARs or Docker images that come out of `mvn package` in phase 1 are the
exact artifacts that flow through verification, acceptance, UAT and
production. They should never be recompiled or recreated in a later
phase.

Recompiling in a later stage is an anti-pattern because you lose the
guarantee that what you tested is what you deploy. Humble and Farley
describe this as “build your binaries once” and it is one of the core
principles of *Continuous Delivery*. If you recompile
`course-0.0.1-SNAPSHOT.jar` in phase 4, a transitive dependency might
have been updated in Maven Central between the original build and the
rebuild, or the build environment might resolve a different snapshot
version, producing a subtly different binary. You would then be
deploying somethign you never actually tested. The whole point of the
pipeline is that a single artifact is promoted through stages, each
phase adds confidence that this specific binary is safe to release, and
rebuilding it throws that confidence away.

### Question 3: Continuous Delivery vs Continuous Deployment

The difference between Continuous Delivery and Continuous Deployment is
the manual gate. In the current setup with Continuous Delivery, phase 5
requires a human to approve the deployment to production. In Continuous
Deployment that approval disappears and every change that passes all
automated phases goes to production automatically.

The most visible effect is on phases 4 and 5. Phase 4, manual testing
and UAT, can no longer be a blocking gate in the pipeline because there
is no manual step allowed. Exploratory testing and business validation
would still happen, but they would move to a post-deployment activity.
The team would rely on techniques like canary releases, feature flags or
blue-green deployments to limit the blast radius of a bad release, and
manual testers would validate in production rather than before it. Phase
5 becomes fully automated, the artifact that passes the acceptance phase
goes straight to production without waiting for anyone to click a
button.

This requires much higher confidence in the automated test suite. If the
unit tests, contract tests, integration tests and component tests from
phases 1 through 3 are not reliable enough to catch real defects,
removing the human gate is dangerous. That ties back to Exercise 1,
where I argued that fast feedback is only useful if it is also reliable
feedback. Humble and Farley make this distinction clear: Continuous
Delivery means every commit is deployable but a human decides when,
Continuous Deployment means every commit that passes the pipeline is
deployed, period.
