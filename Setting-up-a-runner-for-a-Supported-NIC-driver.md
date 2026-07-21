Starting with Linux v6.12 all NIC drivers will be required to run an instance of the netdev CI ([announcement](https://lore.kernel.org/all/20240425114200.3effe773@kernel.org/)). This page contains info about how to set up a runner, please open a discussion or reach out on the mailing list if anything is unclear.

## Netdev CI system primer

Netdev CI generates branches to test (and a JSON manifest of all branches) and expects the runner (i.e. the remote end) to output results in JSON format somewhere where the CI can fetch them from over HTTP. One of the simplest ways to publish the results is to upload them to GitHub Storage (this is what TDC runners do).

The HW runners should follow the HW branch stream (which contains only code which passed SW testing): https://netdev.bots.linux.dev/contest/branches-hw.json

See [How the CI system works](https://github.com/linux-netdev/nipa/wiki/Netdev-CI-system) for more details and JSON schemas.

## Driver tests

Drivers are expected to be tested with the `drivers/net` and `drivers/net/hw` selftest targets.

See [Running driver tests](https://github.com/linux-netdev/nipa/wiki/Running-driver-tests) for more details on how to compile, deploy and run the tests.

## Device info

It's very important that the results contain the ``device`` object. Otherwise our CI will not consider the results as reported for a real driver. See more info at the [CI system page](https://github.com/linux-netdev/nipa/wiki/Netdev-CI-system/#device-information).

## Test case breakdown

HW runners must provide sub-case breakdown. Executor should parse the TAP output of the test and generate a nested ``results`` array listing sub-cases. This is important because no device supports the full feature set, most tests will fail. The NIPA regression checking tracks sub-cases rather than full cases.

## Executors

NIPA contains some code we use to run tests on real HW under ``contest/hw/``. That said most external runners have their instrumentation, better suited to the local infrastructure.

## UI

The driver tests will feed into existing UIs but we will also create a special UI to highlight the supported drivers.
