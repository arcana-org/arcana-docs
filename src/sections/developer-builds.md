# Benchmarks and FreeBSD builds

Enable Developer Mode for the host in **Settings → Console**. These tools
require host administrator access and compatible Agent and Console versions.

## Benchmarks

Open **Developer → Benchmarks** and select the client host. Use **Install
netperf** if the client needs the FreeBSD `netperf` package. Enter the
address and control port of a netserver listener set up on the test peer,
then choose TCP upload or download, UDP upload, or a TCP or UDP
request-and-response test. The default duration is 10 seconds and the
default netserver control port is 12865.

Arcana runs the netperf client as an unprivileged user. The result shows
throughput or transactions per second. The history compares captured runs
with the same client, peer, port, test, and duration. Open the job output
for the native netperf result. The tab uses an existing netserver listener.

## FreeBSD source builds

Open **Developer → FreeBSD Build** to build the existing `/usr/src`
checkout. Set the kernel configuration and the make job count. The form
starts with `GENERIC-NODEBUG` and 32 parallel jobs. Arcana runs
`buildworld`, `buildkernel`, and `packages` in order and stops if a
stage fails. Open the job trace for live stage output.

The Agent uses its dedicated build account to run make. The account needs
read access to the checked-out source and its metadata. Objects go in
`freebsd-obj` under the Agent build directory. The pkgbase repository
goes in `freebsd-packages` under the same directory. The job trace
shows the repository path. The default build directory is
`/var/cache/arcana-build`. The job produces local packages for you to
publish or install through your package workflow.

## RESTCONF

Submit these jobs through `arcana-jobs:submit` on the selected fleet host.
A build change is
`{"freebsd-build":{"kernconf":"GENERIC-NODEBUG","parallelism":32}}`.
A benchmark change is
`{"netperf":{"verb":"tcp-stream","address":"192.0.2.5","port":12865,"seconds":10}}`.
The existing job read and cancel actions expose progress and control.
