# testing

## pyramid

many unit tests (fast), fewer integration tests, few e2e tests (slow, flaky). If the pyramid is upside down (mostly e2e) the suite gets slow and nobody trusts it.

## testing concurrency in spring

to reproduce [[01 Backend/01.01 Concurrency/01.01.001 Race conditions|race conditions]]: start N threads with an `ExecutorService`, make them wait on a `CountDownLatch`, release all at once, then assert the final balance.
run against a real Postgres (Testcontainers), H2 does not lock the same way.
