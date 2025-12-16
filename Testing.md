# Testing

# Overview

There are currently three major categories of tests:

- Unit tests
- Integration tests
- Performance tests

## Unit tests

Unit tests are intended to test individual class interfaces and functionality.  They should be narrow in scope and not involve complex integrations between components.

The unit tests are written using the [Google Test framework](https://github.com/google/googletest).  They should be run from the build directory via:

```bash
make check
```

This will build and run all of the unit tests.  To run individual tests, you can run `ctest` with the appropriate filters.  If the tests are already built, you can also run `make test` both at the top level to run the entire test suite or within individual subdirectories in order to run a portion of the tests.

## Integration tests

The integration tests run a full Springtail instance and perform end-to-end testing of the ingest and query components by executing SQL and then verify correctness.  The integration tests should be run from the `python/testing` directory via:

```bash
python3 test_runner.py
```

This will run all of the integration tests.  For details on more fine-grained test execution and how to write integration tests see this documentation:

# TODO
Integration tests
* [[Integration test framework](https://www.notion.so/Integration-test-framework-12e3ea3f343c804282e5e61d33cf7d6f?pvs=21)](https://www.notion.so/Integration-test-framework-12e3ea3f343c804282e5e61d33cf7d6f?pvs=21)
Performance tests
* [[Ingestion performance suite](https://www.notion.so/Ingestion-performance-suite-1d53ea3f343c80189b79e0a75af34085?pvs=21)](https://www.notion.so/Ingestion-performance-suite-1d53ea3f343c80189b79e0a75af34085?pvs=21)
* [[Ingestion benchmarks](https://www.notion.so/Ingestion-benchmarks-2733ea3f343c80679971f6dd813df537?pvs=21)](https://www.notion.so/Ingestion-benchmarks-2733ea3f343c80679971f6dd813df537?pvs=21)
* [[Query performance testing](https://www.notion.so/Query-performance-testing-1f23ea3f343c80aab576da5d5ad72f9e?pvs=21)](https://www.notion.so/Query-performance-testing-1f23ea3f343c80aab576da5d5ad72f9e?pvs=21)
Load generator
* [[Load generator framework](https://www.notion.so/Load-generator-framework-1f33ea3f343c8063a4ead9d1444c447d?pvs=21)](https://www.notion.so/Load-generator-framework-1f33ea3f343c8063a4ead9d1444c447d?pvs=21)


