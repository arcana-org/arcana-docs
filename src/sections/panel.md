# The panel

The panel is laid out as a side bar and tabs: what you pick in the side
bar on the left decides the page, a host's page has a tab for each part
of the host, and the activity bar along the foot shows every call the panel
makes. This chapter is about what stays the same wherever you are.

## The side bar

The side bar holds the fleet's own pages (**Dashboard**, **Devices**,
**Network**, **Utilization**, **Workflows**, **SD-WAN**) and
**Settings** at its foot. **Enrol a host** and **Add a server** are the
two icons at its top. **Devices** lists managed hosts, and **Dashboard**
shows those reached over the network. A host's jails are on its **Jails** tab.

The side bar, the activity bar, the list of tasks in it and the service
drawer are resized by dragging their edge; the browser keeps the sizes,
and a double click on the edge goes back to the usual one.

## The address

The address in the browser's bar names what is shown, so a link, a
bookmark, a reload or the browser's back and forward land there:

| Address | Shows |
|---|---|
| `#/` | Dashboard |
| `#/hosts/<id>` | a host's summary |
| `#/hosts/<id>/<tab>` | its tab: `jails`, `services`, `network`, `firewall`, `packages`, `storage`, `kernel`, `sysctl`, `processes`, `log`, `jobs` |
| `#/hosts/<id>/jails/<name>` | a jail |
| `#/network`, `#/usage`, `#/workflows`, `#/sdwan`, `#/api` | the fleet's own pages |
| `#/settings/<tab>` | a tab of Settings |

`<id>` is the host's id, its key in `arcana-console:hosts`. Opened at one before signing
in, the console goes there after. A link to a removed host opens the
Dashboard. Each change is a new entry in the browser's history.

## The console's own host

The first host is the machine the console runs on. Arcana installs the
agent beside the console, so nothing is enrolled: start the agent and
the console adds it by itself, under the host's name, over the agent's
local socket. Until then the empty page says what it waits for: no
agent answering, or one whose socket the console's user may not use.
Taken off the list, the host is not added again; `local_agent` in
`web.conf` names another socket, or none.

That host wears a **console's host** label on its page. It builds and
installs the console when **Settings**, **Update** asks.


## Devices

**Devices** is the hosts as a table: each its name and address, its
state, its agent's version, the release of FreeBSD it runs, its jails
running and known, and its CPU, memory and ZFS use now. It sorts by any
column and is narrowed by the filter, like every table; a row opens its
host, and **×** takes a host off the console's list.

**Templates**, its second tab, are hosts' setups kept by the console
under a name (a host's Summary saves one, or a YAML or JSON file is
taken in). Each is the files of a bundle with `{{name}}` where every
host has a value of its own, `{{hostname}}` above all; `{{ }}` and not
`${ }`, which `rc.conf`, `jail.conf` and the shell use themselves. A
template opened shows each value it asks for, with what it is and a
default, and every file's text, all of them to change; **Save** keeps
it, **YAML** and **JSON** save it as a file. **Apply to a host** gives
the host picked its values, and **Check** shows what the host would
do, as a bundle is checked (the hardware the template needs, each
file's diff, the packages it lacks), before **Apply** writes anything.
A value without one given or a default refuses the whole.

The agents are updated here. A host whose agent is not the build the
console sends has its version marked and an **Update** beside it;
**Update N agents**, at the top, sends it to every such host at once.
**Reinstall Agent** uses the repository configured in **Settings → Update**.
Choose **Build only** to save the executable for the Console to distribute,
or **Install and restart** to install the Agent and its support files on
that host and restart its service.

![Devices, one agent behind](../img/devices-update.png)

<a id="all-hosts"></a>

## Dashboard

The Dashboard summarizes host reachability, available Agent updates and
running jails. Each network host has a card with its FreeBSD release,
Agent version, last response, and CPU, memory and ZFS use when sampled.
Filter the cards and topology by host name or address. Select a host or
jail in the topology to open it. The topology shows running jails, and a
host's **Summary** shows all its jails.

Use **Devices** to manage Unix-socket Agents, including the Console's own
Agent. **Update N agents** on the Dashboard updates network hosts only.

**Configure widgets** lets you choose the summary, host cards and topology,
and add **Link quality** or **BGP and OSPF neighbors**. The browser remembers
your selection. Link quality lists the latest delay, jitter and loss samples
from configured probes.

**Routing neighbors** shows established BGP sessions over configured
peer sessions, including down peers. On fleets with dynamic BGP listeners,
the total counts loaded single-peer sessions, including instantiated
dynamic peers. A listener range has no fixed peer count.

Use **Set OSPF target** to enter the expected neighbor count for the fleet.
OSPF normally discovers its neighbors through Hellos. The widget compares
neighbors in Full or 2-Way state with the target you entered and shows
the total seen. Leave the target blank to clear it. The browser remembers
it for your account and organization.

The widget shows how many network hosts reported BIRD data. Counts are
per host, so include both ends in your OSPF target if both hosts report
the same adjacency.

## The top bar

The status lights show whether the network and Console answer, and whether
a selected host answers on host views. The console's light opens the console's own **API**, as
`docs/openapi.yaml` documents it: the deprecated `/api`, every route
with what it is for, by group and searched. The console's API is
RESTCONF now ([The API: RESTCONF](../automation/restconf.md)), its
description the YANG modules its library lists. **Notify** has this
device told of what ends (below), and **Log out** ends the session.
**?** opens the page shown in this book, at its part: the tab of a
host, the kind of its network, a section of the side bar.

## The activity bar

Every call to a host is a task in the bar at the foot, with its
workflow as a graph: from the API call through the session check and
the cblink request to each call the agent made on the host. A box
picked in the graph shows its details in a pane beside it, which stays
in view while the graph scrolls.

![A task's graph, its CBOR schema beside it](../img/tour-jails-activity.png)

- **{ } Schema** shows the operation's **CBOR schema**: its request and
  reply as maps keyed by attribute number, in CDDL, with the attribute
  sets they nest, taken from the family's own description
  (`share/arcana/arcana.yaml`).
  An operation already converted to YANG has a second tab, **YANG**:
  the module it is now, drawn as an RFC 8340 tree: `rw` configuration,
  `ro` state, `x` an action, `*` a list. So far the jails
  (`arcana-jails`, FreeBSD's jails as jail(8) and jail_get(2) see them,
  start, stop, restart and kill its actions), the services, the
  packages, the jobs, the storage, sysctl and the kernel, the
  processes, the logs (`arcana-log`, with syslog.conf as RFC 9742's
  `ietf-syslog`), the firewall (`arcana-firewall`: the kept rules
  and aliases as configuration, ipfw's rules with counters, dynamic
  rules, tables, NAT and dummynet as state, the kernel's trace as an
  action), the troubleshooting actions (`arcana-troubleshoot`:
  path-check with the firewall's walks typed, traceroute, capture),
  the history (`arcana-history`: how the agent samples and its limits
  as configuration, the samples as state) and the events
  (`arcana-events`: each kind an identity, its data typed, and the
  notification), BIRD (`arcana-bird`: bird.conf as configuration, what
  birdc tells as state), WireGuard (`arcana-wireguard`), netgraph
  (`arcana-netgraph`), the host itself (`arcana-host`: its facts,
  plugins, stats and trust store), the agent (`arcana-agent`: its
  listeners, TLS files, update, build, the sources and the
  configuration bundle as actions), the jails' files
  (`arcana-jail-files`), sshd (`arcana-sshd`), the probes
  (`arcana-probe`) and the SD-WAN edge (`arcana-sdwan`: what the
  console writes as configuration, what the edge does as state); the
  network's operations show the standard modules they are
  (`ietf-ip`, `ietf-routing`, `arcana-interfaces`,
  `arcana-network-instance`). Every operation has its model now;
  the modules are in `share/yang` of the source, each leaf naming the
  FreeBSD facility it is read from.

  ![A task's YANG tab: the jails as arcana-jails](../img/tour-jails-yang.png)
- **Raw output**, when a program ran, shows its argv, exit status and
  output verbatim.
- **Follow output**, on a job's program that still runs (its step
  picked in the graph): what the program has written so far, standard
  output and standard error, then each piece as it comes, until it
  exits. The agent keeps a live copy of a job's program's output while
  it runs and sends it on its own stream (arcana-stream's
  `exec-follow`, read from the program's pipes as poll(2) says they
  have data); `arcanactl job-follow` *id* *step* is the same at a
  shell. A program run with keys in its words keeps no output, and has
  none to follow.
- Changes are jobs the host runs on its own: the graph fills in stage
  by stage, and a change that cuts the console off still completes.
- A task still waiting says what it asked and where it is. The graph
  starts with the request (its method and address, such as `POST
  …/host=<id>/arcana-jobs:submit`, and what the job asks: its kind, and the
  jail or name), then **the console asks** the host (waiting for the
  answer, or the job's number once the host accepted it), then, for a
  job, the host's stage: waiting to begin, the state the host last
  reported, or that the host does not answer. The stage it waits at is
  drawn dashed, and each says how long it has waited.

  ![A job sent, waiting to begin on its host](../img/tasks-waiting.png)
- A reading you ask for, the jails of a host you open or its
  services, goes over the console's WebSocket and is **live**: its task
  blinks in teal and says live, not running, and its graph draws each
  step as the host takes it. A program's box, such as `service sshd
  status`, appears the moment it runs and fills in its exit status and
  output when it ends. The agent tells the steps on the console's own
  connection, which subscribed to its steps group for this, and only
  there; the whole trace comes with the answer as ever. Without the
  socket the reading is an ordinary GET.

  ![The services read live, a step of the host's under way](../img/tasks-live.png)
- An entry still under way has a cross. For a job, it takes the job out
  of the host's queue if it has not started; one that runs is left to
  finish, since stopping a change half way is what would not be safe.
  For a reading, it stops waiting for it.
- A reading that takes long, such as the packages, is asked for once:
  leaving its tab and coming back waits for the same answer.
- A task that **failed** has **Retry**: the same job, sent again to the
  same host.
- A workflow's run is a task too, begun by hand, by the clock or by an
  event, and ended as the run ends, with why when it failed.

Only what was asked becomes a task: opening or reloading the page reads
the hosts in the background, and adds none.

**Recent tasks**, along the bottom while the bar is closed, are the
last few, each with its host, how it ended and how long it took; one
picked opens the list at it. Ended tasks are kept in the browser (its
local storage; no database is needed), the last 24, and are still
there when the page is opened again, with their errors. A job's trace
is read again from its host as the task is opened: the host keeps its
jobs (until the agent restarts, or the job is old enough to be let go),
and says when it no longer has it. Another task's trace is kept with
it when it is small (under 16 KB).

### The queue

**Queue** is on unless you turn it off in that browser. A change then
waits in the activity bar until you press **Run**, and what waits is
sent to each host as one batch, run in order, whichever host is
selected then; a change is taken out of the queue with its cross, and
**As a workflow** makes the queue a workflow. With the queue off, a
change is sent at once.

## What the page follows

The page is told rather than asking: it follows the console's streams
of events over Server-Sent Events (RFC 8040's streams, RFC 8639's
subscriptions and RFC 8641's YANG-Push), at most three at once, each a
stream of the same HTTP/2 connection:

- **The fleet's stream**, while the console is shown: every host's
  events. A host's jails are read again when its events say (a jail
  started or stopped, a job ended, `jail.conf` changed), a second on,
  one read for a burst; the open host's tabs, the Log tab's events and
  the kernel's messages are added as they are told; the nexthop groups
  and the addresses beside them when the host's routes or interfaces
  change.
- **The hosts' stats**, a periodic subscription of the operational
  datastore: every host's on the fleet and **Devices**, the host's own
  on its page, pushed rather than read.
- **The jobs**, an on-change subscription of `arcana-jobs`, while a job
  of the page's runs or a **Jobs** tab is shown: a running job is read
  again at each of its steps.

When a stream is cut, the fleet's comes back by itself and asks for
what it missed (`Last-Event-ID`); a subscription is established again.
A host lost or heard again, events the console had to leave out, the
stream back after a cut, or the page shown again after it was hidden:
what is shown of that host, or of every host, is read again. What a
stream tells is still read every few minutes besides, and on its old
timer while its stream is down.

Some things are still read on a timer, because no event tells them or
what is shown is a rate or a sample: the jails' processes, memory and
CPU on the host's tiles; the map's and the Interfaces tab's counters;
processes; the firewall's states and counters, connections, sockets
and neighbours; monitors and the FEC relay's samples; usage and
monitoring charts; traceroute rounds; the tunnels' quality; the
services, storage, kernel, SSH and certificates tabs now and then; and
the console's own pages (CA, cluster, plugins, feeds, workflows,
SD-WAN, Security, Builder), which no host's stream tells.

For the same streams from a client of your own, see [Events: streams
and subscriptions](../automation/restconf.md#events-streams-and-subscriptions).

## Notifications on other devices

A change asked for in one browser is told, when it ends, to every other
browser where **Notify** was allowed, whether or not the console is
open there: the phone hears of what was done at the desk.

It is Web Push. The browser subscribes with its vendor's push service
(Google's for Chrome, Mozilla's for Firefox, Apple's for Safari, where
the console must be installed to the home screen first), and the
console posts the message there, encrypted for that browser alone
(RFC 8291) and signed with the console's own key (VAPID; `vapid.pem` in
the data directory). The push service sees who sends and to whom, not
what. The console must reach those services over HTTPS, and the page
must be served over HTTPS for a browser to subscribe.
**Settings → Notifications** lists the devices, up to 16, and removes
one; a device whose browser dropped the subscription is forgotten by
itself.

## Tables

Every table sorts by the column picked (numbers as numbers, whether
they came as numbers or as text) and is narrowed by the filter above
it. A column is as wide as its border is dragged in the head; a double
click on a border fits it to what is in it again. **⤓** at the right of
a table's head saves its rows as CSV, as they are shown (filtered and
in their order), without the buttons, the file named after the heading
it is under. A box with a mark
before its name (a bridge, how a host is reached) folds when its head
is pressed, and stays as it was left.

## On a phone

The tree of hosts is a drawer that slides in from the left (☰), the top
bar is one row with the rest behind **⋮**, a dialog is a sheet from the
bottom, and a row of choices (the views of a tab, a family, a range of
time) is one line that scrolls sideways; a page's tabs too.

A table on a phone is a card for each row. Its title is the column that
names the row (a process's command, an interface's or a jail's name,
a firewall's part), each other value has its column's name beside it,
and what is done to the row is along the card's foot, behind one **⋯**
when there are more than two. The table's head stays above the cards as
a row of buttons to sort by.

The firewall's parts, a side bar elsewhere, are a strip above its
rules. On the network map the tools are one line along the top and the
legend one along the foot, and **Arrange** puts the hosts on a tall
ellipse the screen holds.

<div class="phones">

![The fleet on a phone](../img/tour-phone-fleet.png)
![The tree, a drawer from the left](../img/phone-tree.png)
![A table on a phone: a card for each row](../img/phone-identities.png)

</div>
