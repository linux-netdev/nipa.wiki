This document mostly applies to Python tests but some of the guidance may be more broadly applicable.

### Ensure necessary kernel config knobs are set

Each test directory has a `config` file listing which kernel
configuration options the tests depend on. This file must be kept
up to date, our CIs build minimal kernels for each test group. 

Adding checks inside the tests to validate that the necessary kernel
configs are enabled is discouraged. The test author may include such
checks, but standalone patches to make tests compatible e.g. with 
distro kernel configs are unlikely to be accepted.

### Avoid libraries and frameworks
Test files should be relatively self contained. The libraries should only include very core or non-trivial code.
It may be tempting to "factor out" the common code, but fight that urge. Library code increases the barrier of entry, and complexity in general.

### Avoid mixing test code and boilerplate
Similarly to the previous point, in Python, try to avoid adding code in the `main()` function which instantiates `NetDrvEnv()` and calls `ksft_run()`. It's okay to set up global resources (e.g. open an RtNetlink socket used by multiple tests), but any complex logic, test-specific environment configuration and validation should be done in the tests (even if it means it has to be repeated).

### Local host is the DUT
Dual-host tests (tests with an endpoint) should be written from the DUT perspective. IOW the local machine should be the one tested, remote is just for traffic generation and may be shared.

### Avoid modifying remote
Try not to make configuration changes to the remote system.

### defer
The env must be clean after test exits. Register a defer() for any action that needs an "undo" as soon as possible. If you need to run the cancel action as part of the test - defer returns an object you can execute.

### Namespaces
Similarly, the selftests should avoid changing the host behaviour, and thus run tests within (net) namespaces if possible.

### TAP format
Use the (K)TAP format. For example, use `ksft_pr()` instead of `print()` to avoid breaking this TAP format.

### ksft_disruptive
By default the tests are expected to be able to run on a single-interface systems. All tests which may disconnect `NETIF` must be annotated with `@ksft_disruptive`.

### Dependencies
Add dependencies in the Makefile when extra files are required. The goal is to be able to execute `./run_kselftest.sh` from another host, e.g.
```console
# make -C tools/testing/selftests TARGETS=net/mptcp install INSTALL_PATH=/tmp/kself
# cd /tmp/kself/
# ./run_kselftest.sh -c net/mptcp
```

### Frameworks
Instead of starting everything from scratch, it is recommended to use existing frameworks from `tools/testing/selftests/`, e.g.
- `kselftest_harness` for tests written in C
- `ktap_helpers.sh` for tests written in Bash
- the Python lib from `net/lib/py`
- the Bash helpers from `net/lib.sh` and `net/lib/sh`, plus the specific ones from `net/*/*lib.sh`
