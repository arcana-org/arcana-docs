# Kyua

A Console owner can enable **Developer Mode** on an Agent under
**Settings → Console**. Open **Developer → Kyua** and select a host.
**Host system** is the default target on Agents that support host tests.
The `base` profile runs FreeBSD's installed suite from `/usr/tests/Kyuafile`.
Host runs require administrator access to the host and start Kyua as root.
FreeBSD tests can then create their own jails or drop privileges according
to the test's requirements.

Choose a running jail to use that jail's installed suite. Each named
profile specifies a Kyuafile and a test selection. The Agent reads profiles
from `/usr/local/etc/arcana/test-profiles/<jail>/`, or `@host/` for host
profiles. Enter a **Test selection** such as `sys/netinet` and choose
**Browse suite** to list cases. Search the list and use **Run** or **Debug**
on a case to run it with the current options. A selection is limited to the
scope configured in the profile.

**Case results** shows counts and lets you filter by result and case name.
Open **View job output** to follow the run live and see diagnostics and
text or JUnit reports. The Agent records bounded output after completion.
For large suites, use a smaller subtree to get a complete case list and counts.

**Save host defaults** stores the form's Kyua options on the selected Agent.
These include parallelism, architecture, the unprivileged test user, and
FreeBSD options for network access, device nodes, sysctl, test disks and
FIBs. A host administrator can also read and replace the defaults through
the `arcana-agent:agent/kyua-settings` action. Host profiles can allow
per-run overrides. Jail profiles control their own configuration and run
with their restricted test identity.
