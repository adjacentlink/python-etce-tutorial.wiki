## Purpose

Demonstration 3 breaks from the first two mock demos. ETCE was written
to test EMANE. It's reason for being is to make writing and running
EMANE emulations easier. The list of project Wrappers in the last
demonstration makes clear that wireless network emulation is ETCE's
domain.

Demonstration 3 starts along this path. In this demonstration
we'll run [emane-tutorial demonstration
3](https://github.com/adjacentlink/emane-tutorial/wiki/Demonstration-3)
using ETCE. Most of the necessary background is
already covered. The main goal here is to reorient to what
an EMANE emulation looks like in ETCE. Still, we'll cover some new things:

1. Our demonstration **ETCE Plan File** adds a new section, `containertemplates`,
   that reduces duplication in building containers by allowing incremental
   definition through inheritence.

2. We'll introduce an execution graph to help visualize the connection
   between test steps, hosts and input files for understanding
   how an ETCE test executes.


## Activity 1 - LXC Plan Revisited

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


## Activity 2 - Execution Graph


## Activity 3 - Run The Demo


