## Purpose

Demonstration 3 breaks from the first two mock demos and moves towards
ETCEs reason for being - to make writing and running EMANE emulations
easier. The list of project Wrappers in the last demonstration makes
clear that wireless network emulation is ETCE's domain. Demonstration
3 starts along this path. In this demo we'll run [emane-tutorial
demonstration
3](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-3)
using ETCE. We'll focus on these things:

1. The Demonstration 3 Test Directory, `03.emane`, is deliberately
   layed out in what might descriptively be called *published* form -
   all of the participant host subdirectories are present and each
   contains all of the configuration files used in the Test. This form
   emphasizes the interconnection between the Test steps, the input
   files and the host directories. Just viewing a Test Directory in
   this format gives a reasonable impression of what's happening in the
   test.  We'll look at something called an Execution Grid to help
   vizualize this.

2. The **ETCE Plan File** for this demonstration adds a new section,
   `containertemplates`, that can help to reduce duplication by
   building container configuration incrementally through inheritence.
   We'll compare this with the Plan File seen previously.


## Activity 1 - Test Directory and Execution Grid

Let's take a moment to examine the current demonstration Test
Directory, `03.emane`.  The top level directory contains eleven host
subdirectories, one for `helper` and another ten for `node-001`
through `node-010`:

```
[etceuser@host]$ tree -d 03.emane
03.emane
|__ doc
|__ helper
|__ node-001
|__ node-002
|__ node-003
|__ node-004
|__ node-005
|__ node-006
|__ node-007
|__ node-008
|__ node-009
|__ node-010
```

The `helper` has these files:

```
[etceuser@host]$ ls -1 03.emane/helper
eelgenerator.xml
eventservice.xml
otestpoint-broker.xml
scenario.eel
```

And drilling down into any two node directories shows that they
contain the same file names:

```
[etceuser@host]$ ls -1 03.emane/node-001
emaneshsnapshot.flag
eventdaemon.xml
gpsd.flag
gpsdlocationagent.xml
ieee80211abgmac.xml
ieee80211abgnem.xml
ieee80211pcr.xml
mgen.script
olsrd.conf
otestpointd.xml
otestpoint-recorder.xml
platform.xml
probe-emane-ieee80211abg.xml
probe-emane-physicallayer.xml
probe-emane-virtualtransport.xml
transvirtual.xml

[etceuser@host]$ ls -1 03.emane/node-002
emaneshsnapshot.flag
eventdaemon.xml
gpsd.flag
gpsdlocationagent.xml
ieee80211abgmac.xml
ieee80211abgnem.xml
ieee80211pcr.xml
mgen.script
olsrd.conf
otestpointd.xml
otestpoint-recorder.xml
platform.xml
probe-emane-ieee80211abg.xml
probe-emane-physicallayer.xml
probe-emane-virtualtransport.xml
transvirtual.xml
```

Also recall that the `steps.xml` file defines a sequence of Wrapper
calls, broken into user defined steps, that make up the test. Our
current Steps File is more intersting than in the previous demos:


```XML
<steps>
  <step name="emane.start">
    <run wrapper="emane.emane"/>
  </step>
  <step name="routing.start">
    <run wrapper="utils.olsrd"/>
  </step>
  <step name="otestpoint.start">
    <run wrapper="otestpoint.otestpointrecorder"/>
    <run wrapper="otestpoint.otestpointd"/>
    <run wrapper="otestpoint.otestpointbroker"/>
  </step>
  <step name="run">
    <run wrapper="emane.emaneeventd"/>
    <run wrapper="emane.emaneeventservice"/>
    <run wrapper="utils.gpsd"/>
    <run wrapper="utils.mgen"/>
  </step>
  <step name="emanesh.snapshot">
    <run wrapper="emane.emaneshsnapshot"/>
  </step>
</steps>
```

Finally, we've also covered that Wrappers define input file names
to use as triggers for running. Here is emane Wrapper listing:


```
[etceuser@host]$ etce-wrapper list -v emane.emane
-----------
emane.emane
-----------
path:
        /opt/etce/wrappers
description:
	
    Run emane with the provided configuration file.
    
input file name:
        platform.xml
output file name:
        emane.log
arguments:
        loglevel
                log level - [0,4]
                default: 2
        priority
                realtime priority level
                default: None
```

Putting this all together, we can get a sense of which applications
run at each step of the test and on which hosts by examining the file
contents of the host subdirectories. Laying this out in grid form with
steps on rows, hosts in columns, and an `x` mark at their intersection
when the appropriate Wrapper input file exists in the host
subdirectory gives a summary vizualization of the test - the Test
Execution Grid. Here it is for Demonstration 3:

![demo3-executiongrid](https://github.com/adjacentlink/python-etce-tutorial/wiki/img/demo3-executiongrid.png)


```
[etceuser@host]$ etce-test list -v 03.emane
--------
03.emane
--------
location:
  03.emane/
description:

    emane-tutorial demonstration 3 in ETCE Test Directory format.

overlays:
  etce_log_path
```


## Activity 2 - LXC Plan Revisited

`03.emane/doc/lxcplan.xml` is the LXC Plan File for this demo:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<lxcplan>
  <containertemplates>
    <containertemplate name="node">
      <parameters>
        <parameter name="lxc.tty" value="1"/>
        <parameter name="lxc.pts" value="128"/>
        <parameter name="lxc.console" value="none"/>
        <parameter name="lxc.mount.auto" value="proc sys cgroup"/>
      </parameters>
      <interfaces>
        <interface bridge="br.ctl" hosts_entry_ipv4="${lxc_name}">
          <parameter name="lxc.network.type" value="veth"/>
          <parameter name="lxc.network.name" value="backchan0"/>
          <parameter name="lxc.network.flags" value="up"/>
          <parameter name="lxc.network.hwaddr" value="02:00:${'%02x' % lxc_index}:01:00:${'%02x' % lxc_index}"/>
          <parameter name="lxc.network.ipv4" value="10.76.0.${lxc_index}/16"/>
          <parameter name="lxc.network.veth.pair" value="veth.ctl.${lxc_index}"/>
        </interface>
        <interface bridge="br.ota">
          <parameter name="lxc.network.type" value="veth"/>
          <parameter name="lxc.network.name" value="ota0"/>
          <parameter name="lxc.network.flags" value="up"/>
          <parameter name="lxc.network.hwaddr" value="02:00:${'%02x' % lxc_index}:02:00:${'%02x' % lxc_index}"/>
          <parameter name="lxc.network.ipv4" value="10.77.0.${lxc_index}/16"/>
          <parameter name="lxc.network.veth.pair" value="veth.ota.${lxc_index}"/>
        </interface>
      </interfaces>
      <initscript>#!/bin/bash

# make node for tun device
mkdir /dev/net
mknod /dev/net/tun c 10 200

pidfile="${lxc_directory}/var/run/sshd.pid"
/usr/sbin/sshd -o "PidFile=$pidfile" -o "PermitRootLogin=yes" -o "PasswordAuthentication=no"
      </initscript>
    </containertemplate>
  </containertemplates>

  <hosts>
    <host hostname="localhost">
      <bridges>
        <bridge name="br.ctl">
          <ipaddress>
            <ipv4>10.76.0.200/16</ipv4>
          </ipaddress>
        </bridge>
        <bridge name="br.ota">
          <ipaddress>
            <ipv4>10.77.0.200/16</ipv4>
          </ipaddress>
        </bridge>
      </bridges>

      <containers>
        <container lxc_name="helper" lxc_indices="201" template="node"/>
        <container lxc_name="node-${'%03d' % lxc_index}" lxc_indices="1-10" template="node"/>
      </containers>
    </host>
  </hosts>
</lxcplan>
```

It describes this network:

![demo3-network](https://github.com/adjacentlink/python-etce-tutorial/wiki/img/demo3-network.png)

The Plan File content is largely the same as in the previous demo
except that the container configuration is moved into a new
`containertemplates` section above the `hosts` section examined
previously. The container elements reference their configuration via
a `template` attribute:

```XML
  <containers>
    <container lxc_name="helper" lxc_indices="201" template="node"/>
    <container lxc_name="node-${'%03d' % lxc_index}" lxc_indices="1-10" template="node"/>
  </containers>
```

Our new Plan File is not clearer or more concise than the previous one.
However, for networks more complex than 11 replicated containers,
templates can be chained by inheritance to build up configuration
with minimal duplication. In general, Plan Files like this one,
with configuration placed in the `containertemplates` section are
more typical. We will use this format for the remaining demos.

Beyond the format change, the new Plan File contains a few network
changes:

* A new bridge, `br.ota` is added to each container. This will carry
  the EMANE OTA channel in the emulation.
* The number of node containers is increased from 2 to 10 based on the
  new range of indices (`lxc_indices="1-10"`).
* A `helper` container is added that references the same
  template. `helper` runs network wide emulation applications. Common
  examples include applications that send EMANE Events, that generate
  OTA interference or that send TDMA schedules. Placing these on a
  dedicated container, as opposed to running them directly on the
  host, confines them to the virtual LXC network; tearing down the
  network cleanly terminates all test processes.






## Activity 3 - Run The Demo


